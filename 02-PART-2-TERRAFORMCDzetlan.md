# Part 2 – Terraform, AWS Infrastructure, Jenkins CI/CD, ECR, EKS and GitOps

**Part 2 outcome:** Provision a small AWS EKS lab with Terraform, publish immutable images to ECR through Jenkins, and let Argo CD deploy the Helm chart from a separate GitOps repository.

**Laptop remains the workstation.** Run VS Code, Terraform, AWS CLI, kubectl, Helm and Jenkins on the Ubuntu laptop. AWS is the remote deployment target; do not move normal source development to EC2.

> **Date/version assumptions (17 December 2026):** AWS currently lists EKS Kubernetes 1.35, 1.36 and 1.37 in standard support. The examples default to `1.37` but make it a variable; verify the version and compatible add-on versions immediately before creating a cluster. Node.js images and service names must remain compatible with Part 1. Terraform configuration uses AWS provider major version 6 and Terraform 1.10+ for S3-native lock files. Run `terraform init`, `validate` and `plan` before any `apply`.

## 0. Architecture, accounts and naming

### Resources created

- One VPC with two public and two private subnets across two availability zones.
- Internet Gateway, public routing, optional one-NAT route for private subnets.
- EKS control plane, one managed node group (small lab sizing), IAM roles and EKS add-ons.
- Six immutable ECR repositories, one for each Part 1 service.
- S3 backend bucket for Terraform state (created separately before Terraform init).
- Jenkins installed on the local Ubuntu laptop; no always-on Jenkins EC2 instance.
- GitOps repository containing a Helm chart and Argo CD `Application` manifest.
- Argo CD inside EKS.

### Required placeholders

| Placeholder | Meaning | How to obtain it |
|---|---|---|
| `YOUR_AWS_REGION` | Region for all lab resources | Choose one region in AWS Console and use it consistently. |
| `YOUR_AWS_ACCOUNT_ID` | 12-digit account identifier | `aws sts get-caller-identity --query Account --output text` |
| `YOUR_CLUSTER_NAME` | EKS cluster name | Choose e.g. `enterprise-devops-lab`. |
| `YOUR_GITHUB_USERNAME` | GitHub account/owner | GitHub profile page. |
| `YOUR_PUBLIC_IP_CIDR` | Laptop public IP in CIDR notation | `curl -s https://checkip.amazonaws.com` then append `/32`. |
| `YOUR_STATE_BUCKET` | Globally unique S3 bucket name | Choose a unique lowercase name with account suffix; check availability. |
| `YOUR_GITOPS_REPO_SSH_URL` | Git clone URL for GitOps repository | GitHub repository → Code → SSH. |

Never paste AWS secret access keys, private SSH keys, passwords or real credentials into a `.tf`, `.tfvars`, YAML, Jenkinsfile or Git commit.

## 1. AWS account, billing and credit guardrails

**Objective:** Protect the approximately USD 200 AWS credits before provisioning.  
**Where:** AWS Console – Billing and Cost Management.

1. Sign in to the correct AWS account and confirm the account ID.
2. Open **Billing and Cost Management → Credits** and record the credit balance and expiry date. Credit eligibility and expiry are account-specific.
3. Open **Billing → Bills** and verify there are no existing unexpected resources.
4. Open **Billing → Budgets** and create a monthly cost budget and alerts at 25%, 50%, 75% and 90% of your chosen limit. A budget alert is a notification; it does **not** automatically stop AWS spending.
5. Enable Cost Anomaly Detection if available for your account.
6. Choose one region only. Avoid leaving lab resources in multiple regions.
7. Use the AWS Pricing Calculator for the exact region, node type, EKS support tier, NAT, EBS, load balancer and data-transfer assumptions: <https://calculator.aws/>.

### Resources that can create charges

| Resource | Cost driver | Lab protection |
|---|---|---|
| EKS cluster | Cluster-hour charge; extended support can cost more | Create only for a planned exercise; delete when finished. |
| EC2 managed nodes | Instance-hours and EBS volumes | Start with one small node, scale only when needed. |
| NAT Gateway | Gateway-hours and processed data | Default is disabled in this lab; enabling it adds recurring cost. |
| Application Load Balancer | Load-balancer-hours, capacity units and data | Create only when testing ingress; delete promptly. |
| EBS volumes | Provisioned GB-month and IOPS/performance choice | Use small gp3 PVCs and delete PVCs/cluster after backup. |
| ECR | Stored image GB-month and transfer | Apply lifecycle retention; delete unused images. |
| S3 state bucket | Storage, requests and versions | State files are small; retain versions until infrastructure is destroyed. |
| CloudWatch logs | Ingested and stored bytes | Set retention (e.g. 7 days for a lab) and avoid debug floods. |

**Checkpoint:** You know the current credit balance, budget threshold, chosen region and expected cost sources. Do not continue until comfortable with the cost exposure.

## 2. IAM and secure AWS authentication

**Objective:** Use short-lived credentials and least privilege.  
**Where:** AWS Console – IAM Identity Center and Ubuntu terminal.

Preferred approach: IAM Identity Center (AWS SSO) with a named permission set for the lab. Avoid root access keys and long-lived IAM user access keys. For Terraform, the operator needs permissions for the resources in this guide; in an organization, have an administrator create a narrowly scoped role/policy and use approval processes.

**AWS Console steps:**

1. Open **IAM Identity Center** (or ask the account administrator to enable it if not available).
2. Create/assign a user and a permission set intended for infrastructure administration in the lab account.
3. Use a permission set with only required EC2/VPC/EKS/IAM/ECR/S3/CloudFormation/STS permissions; IAM role creation should be constrained by `iam:PassRole` to the specific EKS roles. Avoid permanently attaching `AdministratorAccess` in shared or production accounts.
4. Ensure CloudTrail is enabled for the account/region.

**Command 1 – Install AWS CLI prerequisites**
```bash
sudo apt update
```
```bash
sudo apt install -y curl unzip less groff
```

**Command 2 – Install AWS CLI v2 (official installer)**
```bash
curl -fsSL https://awscli.amazonaws.com/v2/install.sh -o /tmp/awscli-install.sh
```
```bash
less /tmp/awscli-install.sh
```
Review the script before execution. Then run:
```bash
bash /tmp/awscli-install.sh
```

**Command 3 – Verify CLI**
```bash
aws --version
```
Expected: `aws-cli/2...`.

**Command 4 – Configure an SSO profile**
```bash
aws configure sso --profile devops-lab
```
Follow the prompts for SSO start URL, SSO region, account, role/permission set, default AWS region and output format. Do not invent values; obtain the start URL and SSO region from your administrator/account setup.

**Command 5 – Log in using the profile**
```bash
aws sso login --profile devops-lab
```

**Command 6 – Select profile in the current terminal**
```bash
export AWS_PROFILE=devops-lab
```
```bash
export AWS_REGION=YOUR_AWS_REGION
```
Replace the region placeholder with the selected region.

**Command 7 – Verify account and identity**
```bash
aws sts get-caller-identity
```
Expected: JSON containing the correct `Account` and an assumed-role ARN. Confirm the account ID before running infrastructure commands.

**Troubleshooting:** `ExpiredToken` or SSO errors → `aws sso login --profile devops-lab` again. `AccessDenied` → request the exact missing permission; do not switch to root credentials as a workaround.

**Checkpoint:** CLI v2 is installed; SSO login works and the caller identity is the expected AWS account.

## 3. Install Terraform on Ubuntu

**Objective:** Install Terraform from HashiCorp’s official APT repository.  
**Where:** Ubuntu terminal.

Use the current official instructions at <https://developer.hashicorp.com/terraform/install>. The following is the Debian/Ubuntu APT flow; verify the distribution codename and official signing-key URL if HashiCorp updates the procedure.

**Command 1 – Install repository prerequisites**
```bash
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common
```

**Command 2 – Add HashiCorp signing key and repository**
```bash
wget -O- https://apt.releases.hashicorp.com/gpg | gpg --dearmor | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```
```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo \"$VERSION_CODENAME\") main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```
```bash
sudo apt update
```

**Command 3 – Install Terraform**
```bash
sudo apt install -y terraform
```

**Command 4 – Verify**
```bash
terraform version
```
Expected: Terraform 1.10 or later. Use a current supported release and commit `.terraform.lock.hcl` to lock provider selections.

## 4. Create the Terraform project and remote state bucket

**Objective:** Keep state remotely, encrypted, versioned and locked. The state may contain sensitive infrastructure metadata; do not commit it.  
**Where:** Ubuntu terminal and VS Code editor.

**Command 1 – Create infrastructure directories**
```bash
mkdir -p ~/enterprise-devops-platform/infra/terraform
```

**Command 2 – Open project in VS Code**
```bash
code ~/enterprise-devops-platform
```

### 4.1 Create the S3 state bucket before Terraform initialization

Choose a globally unique bucket name and use the same region as the lab. Use a unique suffix you control (for example account ID); do not use another organization’s name. Run the following in your AWS-profile-enabled terminal.

**Command 1 – Set the state bucket placeholder**
```bash
export STATE_BUCKET=YOUR_STATE_BUCKET
```

**Command 2 – Create the bucket**
For `us-east-1`:
```bash
aws s3api create-bucket --bucket "$STATE_BUCKET" --region "$AWS_REGION"
```
For any other region, include its location constraint:
```bash
aws s3api create-bucket --bucket "$STATE_BUCKET" --region "$AWS_REGION" --create-bucket-configuration LocationConstraint="$AWS_REGION"
```
Use only the command matching your chosen region.

**Command 3 – Enable versioning**
```bash
aws s3api put-bucket-versioning --bucket "$STATE_BUCKET" --versioning-configuration Status=Enabled
```

**Command 4 – Block public access**
```bash
aws s3api put-public-access-block --bucket "$STATE_BUCKET" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

**Command 5 – Enable default encryption**
```bash
aws s3api put-bucket-encryption --bucket "$STATE_BUCKET" --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
```

**Command 6 – Verify bucket controls**
```bash
aws s3api get-bucket-versioning --bucket "$STATE_BUCKET"
```
```bash
aws s3api get-public-access-block --bucket "$STATE_BUCKET"
```
```bash
aws s3api get-bucket-encryption --bucket "$STATE_BUCKET"
```

### 4.2 Create backend files

**File:** `infra/terraform/backend.tf` – VS Code Explorer.
```hcl
terraform {
  backend "s3" {
    key          = "enterprise-devops/dev/terraform.tfstate"
    encrypt      = true
    use_lockfile = true
  }
}
```

**File:** `infra/terraform/backend.hcl.example` – VS Code Explorer.
```hcl
bucket = "YOUR_STATE_BUCKET"
region = "YOUR_AWS_REGION"
```

Copy this as `backend.hcl` locally and insert your real bucket/region. Add `backend.hcl` to `.gitignore`; it is configuration, not a secret, but avoids environment-specific accidental commits.

**File:** `infra/terraform/.gitignore`.
```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
backend.hcl
terraform.tfvars
terraform.tfvars.json
crash.log
```

**Checkpoint:** S3 bucket has versioning, encryption and public access blocked; backend files exist locally.

## 5. Terraform provider and variables

**Objective:** Define supported provider and configurable EKS/network sizing.  
**Where:** VS Code editor.  
**Directory:** `infra/terraform`.

### 5.1 `versions.tf`
```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
  default_tags {
    tags = {
      Project     = "enterprise-devops-platform"
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }
}
```

### 5.2 `variables.tf`
```hcl
variable "aws_region" {
  description = "AWS region for this lab"
  type        = string
}

variable "environment" {
  description = "Short environment label"
  type        = string
  default     = "dev"
}

variable "cluster_name" {
  description = "Unique EKS cluster name"
  type        = string
  default     = "enterprise-devops-lab"
}

variable "kubernetes_version" {
  description = "EKS Kubernetes minor version currently offered in this region"
  type        = string
  default     = "1.37"
}

variable "allowed_admin_cidrs" {
  description = "Public IPv4 CIDR ranges allowed to reach the EKS public API endpoint; use your IP/32"
  type        = list(string)
  validation {
    condition     = length(var.allowed_admin_cidrs) > 0 && alltrue([for c in var.allowed_admin_cidrs : can(cidrhost(c, 0))])
    error_message = "Supply at least one valid CIDR, preferably your public IP/32."
  }
}

variable "enable_nat_gateway" {
  description = "Creates one NAT Gateway and places EKS nodes in private subnets; chargeable"
  type        = bool
  default     = false
}

variable "node_instance_types" {
  description = "EC2 instance types for EKS managed nodes"
  type        = list(string)
  default     = ["t3.medium"]
}

variable "node_desired_size" {
  type    = number
  default = 1
}

variable "node_min_size" {
  type    = number
  default = 1
}

variable "node_max_size" {
  type    = number
  default = 2
}
```

### 5.3 `terraform.tfvars.example`
```hcl
aws_region          = "YOUR_AWS_REGION"
cluster_name        = "enterprise-devops-lab"
kubernetes_version  = "1.37"
environment         = "dev"
allowed_admin_cidrs = ["YOUR_PUBLIC_IP_CIDR"]
enable_nat_gateway  = false
node_instance_types = ["t3.medium"]
node_desired_size   = 1
node_min_size       = 1
node_max_size       = 2
```

Copy it to `terraform.tfvars` and replace the placeholders. `YOUR_PUBLIC_IP_CIDR` should look like `203.0.113.10/32`; `203.0.113.10` is only an example and must not be used as your IP. Get your own public IP using `curl -s https://checkip.amazonaws.com` and append `/32`.

**Version checkpoint:** Before proceeding, open AWS’s EKS Kubernetes versions page and confirm the selected minor version is available in your region and within standard support. The default `1.37` reflects the checked date of this guide; change it if AWS availability differs.

## 6. Create VPC, subnets, routing and EKS IAM roles

**Objective:** Create a two-AZ network and IAM roles for the EKS control plane and worker nodes.  
**Where:** VS Code editor.  
**File:** `infra/terraform/network-eks.tf`.

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs             = slice(data.aws_availability_zones.available.names, 0, 2)
  public_cidrs    = ["10.40.0.0/20", "10.40.16.0/20"]
  private_cidrs   = ["10.40.32.0/20", "10.40.48.0/20"]
  node_subnet_ids = var.enable_nat_gateway ? aws_subnet.private[*].id : aws_subnet.public[*].id
}

resource "aws_vpc" "main" {
  cidr_block           = "10.40.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = "${var.cluster_name}-vpc" }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "${var.cluster_name}-igw" }
}

resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = local.public_cidrs[count.index]
  availability_zone       = local.azs[count.index]
  map_public_ip_on_launch = true
  tags = {
    Name                                   = "${var.cluster_name}-public-${count.index + 1}"
    "kubernetes.io/role/elb"               = "1"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  }
}

resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = local.private_cidrs[count.index]
  availability_zone = local.azs[count.index]
  tags = {
    Name                                        = "${var.cluster_name}-private-${count.index + 1}"
    "kubernetes.io/role/internal-elb"           = "1"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  tags = { Name = "${var.cluster_name}-public-rt" }
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_eip" "nat" {
  count  = var.enable_nat_gateway ? 1 : 0
  domain = "vpc"
  tags   = { Name = "${var.cluster_name}-nat-eip" }
}

resource "aws_nat_gateway" "main" {
  count         = var.enable_nat_gateway ? 1 : 0
  allocation_id = aws_eip.nat[0].id
  subnet_id     = aws_subnet.public[0].id
  depends_on    = [aws_internet_gateway.main]
  tags          = { Name = "${var.cluster_name}-nat" }
}

resource "aws_route_table" "private" {
  count  = 2
  vpc_id = aws_vpc.main.id
  dynamic "route" {
    for_each = var.enable_nat_gateway ? [1] : []
    content {
      cidr_block     = "0.0.0.0/0"
      nat_gateway_id = aws_nat_gateway.main[0].id
    }
  }
  tags = { Name = "${var.cluster_name}-private-rt-${count.index + 1}" }
}

resource "aws_route_table_association" "private" {
  count          = 2
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}

resource "aws_iam_role" "eks_cluster" {
  name = "${var.cluster_name}-cluster-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Principal = { Service = "eks.amazonaws.com" }, Action = "sts:AssumeRole" }]
  })
}

resource "aws_iam_role_policy_attachment" "cluster_policy" {
  role       = aws_iam_role.eks_cluster.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

resource "aws_iam_role" "eks_nodes" {
  name = "${var.cluster_name}-node-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Principal = { Service = "ec2.amazonaws.com" }, Action = "sts:AssumeRole" }]
  })
}

resource "aws_iam_role_policy_attachment" "node_worker" {
  role       = aws_iam_role.eks_nodes.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}
resource "aws_iam_role_policy_attachment" "node_cni" {
  role       = aws_iam_role.eks_nodes.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}
resource "aws_iam_role_policy_attachment" "node_ecr" {
  role       = aws_iam_role.eks_nodes.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}

resource "aws_eks_cluster" "main" {
  name     = var.cluster_name
  role_arn = aws_iam_role.eks_cluster.arn
  version  = var.kubernetes_version
  access_config {
    authentication_mode                         = "API_AND_CONFIG_MAP"
    bootstrap_cluster_creator_admin_permissions = true
  }
  vpc_config {
    subnet_ids              = concat(aws_subnet.public[*].id, aws_subnet.private[*].id)
    endpoint_private_access = true
    endpoint_public_access  = true
    public_access_cidrs     = var.allowed_admin_cidrs
  }
  depends_on = [aws_iam_role_policy_attachment.cluster_policy]
  tags = { Name = var.cluster_name }
}

resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-workers"
  node_role_arn   = aws_iam_role.eks_nodes.arn
  subnet_ids      = local.node_subnet_ids
  instance_types  = var.node_instance_types
  capacity_type   = "ON_DEMAND"
  scaling_config {
    desired_size = var.node_desired_size
    min_size     = var.node_min_size
    max_size     = var.node_max_size
  }
  update_config { max_unavailable = 1 }
  depends_on = [
    aws_iam_role_policy_attachment.node_worker,
    aws_iam_role_policy_attachment.node_cni,
    aws_iam_role_policy_attachment.node_ecr
  ]
  tags = { Name = "${var.cluster_name}-nodegroup" }
}

resource "aws_ecr_repository" "services" {
  for_each             = toset(["api-gateway", "user-service", "product-service", "order-service", "payment-worker", "notification-worker"])
  name                 = "enterprise-devops/${each.key}"
  image_tag_mutability = "IMMUTABLE"
  image_scanning_configuration { scan_on_push = true }
  encryption_configuration { encryption_type = "AES256" }
  tags = { Service = each.key }
}

resource "aws_ecr_lifecycle_policy" "services" {
  for_each   = aws_ecr_repository.services
  repository = each.value.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep the latest 20 tagged lab builds"
      selection = {
        tagStatus = "tagged"
        tagPrefixList = ["git-"]
        countType = "imageCountMoreThan"
        countNumber = 20
      }
      action = { type = "expire" }
    }]
  })
}

output "cluster_name" { value = aws_eks_cluster.main.name }
output "cluster_endpoint" { value = aws_eks_cluster.main.endpoint }
output "cluster_certificate_authority_data" {
  value     = aws_eks_cluster.main.certificate_authority[0].data
  sensitive = true
}
output "vpc_id" { value = aws_vpc.main.id }
output "ecr_repository_urls" { value = { for name, repo in aws_ecr_repository.services : name => repo.repository_url } }
output "node_subnet_mode" { value = var.enable_nat_gateway ? "private nodes via one NAT Gateway" : "public subnets for short-lived lab only" }
```

**Network explanation and safety:** With `enable_nat_gateway=false` (default), the node group uses public subnets with public IP auto-assignment. This is a deliberately cheaper, temporary lab mode; the EKS API is restricted to the laptop CIDR, and worker security groups should not allow inbound SSH. For a stronger environment, set `enable_nat_gateway=true`; nodes then use private subnets, but NAT Gateway and data processing are billable. For private subnet production design, add required VPC endpoints and/or NAT egress, hardened node security groups, private cluster endpoint access and centralized egress controls.

**Potential provider syntax issue:** HashiCorp providers evolve. Let `terraform fmt`, `terraform validate` and `terraform plan` surface schema differences before applying; consult the AWS provider docs if a field changed. Do not work around a validation error by removing security controls without understanding it.

## 7. Initialize Terraform and inspect the plan

**Objective:** Configure backend and inspect every planned resource before provisioning.  
**Where:** Ubuntu terminal – `infra/terraform`.

**Command 1 – Create local backend config and tfvars from examples**
```bash
cp backend.hcl.example backend.hcl
```
```bash
cp terraform.tfvars.example terraform.tfvars
```
Edit both in VS Code and replace placeholders. Confirm `allowed_admin_cidrs` contains your laptop public IP with `/32`.

**Command 2 – Initialize providers and remote state**
```bash
terraform init -backend-config=backend.hcl
```
Expected: backend initializes and provider packages are downloaded; `.terraform.lock.hcl` is generated. Commit `.terraform.lock.hcl`.

**Command 3 – Format Terraform**
```bash
terraform fmt -recursive
```

**Command 4 – Validate configuration**
```bash
terraform validate
```
Expected: `Success! The configuration is valid.` If not, fix the reported line/schema error first.

**Command 5 – Generate a plan file**
```bash
terraform plan -out=lab.tfplan
```

**Command 6 – Read the plan in human-readable form**
```bash
terraform show lab.tfplan
```
Review: VPC/subnets, NAT count, EKS version, node size/count, ECR repositories, IAM roles/policies, and public endpoint CIDRs. If the plan contains unexpected resources or the wrong account/region, stop.

**Command 7 – Optional machine-readable review**
```bash
terraform show -json lab.tfplan | jq '.resource_changes[] | {address, actions: .change.actions}'
```
Expected: resource addresses and actions (create/update/delete). This command does not apply the plan.

**Cost gate:** Do not continue if your calculated budget is unclear. An EKS cluster + EC2 node(s) + NAT + ALB may consume credits quickly if left running. The default plan creates no NAT Gateway, no ALB and no RDS instance.

## 8. Apply Terraform only after review

**Objective:** Create VPC, EKS, node group, IAM and ECR.  
**Where:** Ubuntu terminal – `infra/terraform`.

**Command 1 – Apply the reviewed saved plan**
```bash
terraform apply lab.tfplan
```
This applies exactly the reviewed saved plan. Do not skip the saved-plan review or use `-auto-approve` for this learning project.

**Command 2 – Confirm Terraform outputs**
```bash
terraform output
```
Expected: cluster name, endpoint, VPC, repository URLs and node subnet mode. Certificate data is marked sensitive.

**Command 3 – Verify AWS cluster state**
```bash
aws eks describe-cluster --name "$(terraform output -raw cluster_name)" --region "$AWS_REGION" --query 'cluster.status' --output text
```
Expected: `ACTIVE` after cluster creation completes.

**Command 4 – Verify node group**
```bash
aws eks list-nodegroups --cluster-name "$(terraform output -raw cluster_name)" --region "$AWS_REGION"
```

**Troubleshooting:** `UnsupportedAvailabilityZoneException` → re-run the plan after checking available AZs. `AccessDenied` → correct the SSO permission set. EKS version unsupported → change `kubernetes_version` to one offered in the chosen region and re-plan. Node group not ready → inspect EKS console → cluster → Compute and EC2 Auto Scaling/instance launch errors.

## 9. Install kubectl and Helm

**Objective:** Manage the cluster from the Ubuntu laptop.  
**Where:** Ubuntu terminal.

### kubectl

Use the Kubernetes official Linux install procedure. Client minor version should be within one minor version of the cluster.

**Command 1 – Install stable kubectl (x86-64)**
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
```
```bash
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```
Expected: `kubectl: OK`. For ARM64, change `amd64` to `arm64` in both download URLs.

**Command 2 – Install binary**
```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

**Command 3 – Verify**
```bash
kubectl version --client
```

### Helm

Install Helm from the official binary release instructions at <https://helm.sh/docs/intro/install/> and verify the archive checksum/signature.

**Command 4 – Verify Helm**
```bash
helm version
```

## 10. Configure Kubernetes access

**Objective:** Add the EKS context to kubeconfig using the same SSO identity.  
**Where:** Ubuntu terminal.

**Command 1 – Update kubeconfig**
```bash
aws eks update-kubeconfig --region "$AWS_REGION" --name "$(terraform -chdir=infra/terraform output -raw cluster_name)" --alias enterprise-devops-lab
```

**Command 2 – Verify context**
```bash
kubectl config get-contexts
```

**Command 3 – Select context**
```bash
kubectl config use-context enterprise-devops-lab
```

**Command 4 – Inspect nodes and system pods**
```bash
kubectl get nodes -o wide
```
```bash
kubectl get pods -n kube-system
```
Expected: one Ready node for the default configuration and CoreDNS/networking system pods. If access is denied, confirm your SSO role is the cluster creator or has an EKS access entry/policy association. Do not open the cluster endpoint to `0.0.0.0/0` as a workaround.

## 11. Configure persistent storage driver for PostgreSQL

**Objective:** Let PostgreSQL use an EBS-backed PersistentVolumeClaim in EKS. EBS is billable.  
**Where:** AWS Console / Ubuntu terminal / Kubernetes.

The EBS CSI add-on needs IAM permissions via a scoped service-account role (IRSA) or EKS Pod Identity. Follow AWS’s current EBS CSI driver instructions: <https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html> and <https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html>.

**Command 1 – Ensure cluster OIDC issuer exists**
```bash
aws eks describe-cluster --name "$(terraform -chdir=infra/terraform output -raw cluster_name)" --region "$AWS_REGION" --query 'cluster.identity.oidc.issuer' --output text
```

**Command 2 – Install eksctl using the official release/install guide**
```bash
# Choose the correct architecture and current release using https://eksctl.io/installation/
```
Do not treat the comment as an executable command; follow the current official installation steps for your Ubuntu architecture and verify `eksctl version`.

**Command 3 – Create the driver service-account role**
```bash
eksctl create iamserviceaccount --cluster "$(terraform -chdir=infra/terraform output -raw cluster_name)" --region "$AWS_REGION" --namespace kube-system --name ebs-csi-controller-sa --role-name "${CLUSTER_NAME:-enterprise-devops-lab}-ebs-csi-role" --role-only --attach-policy-arn arn:aws:iam::aws:policy/AmazonEBSCSIDriverPolicyV2 --approve
```
This creates an IAM role and Kubernetes service account; it requires IAM permissions to create the role and OIDC trust. If your cluster/region supports a different current EBS policy, use AWS’s documented policy option for your cluster.

**Command 4 – Install EKS add-on**
```bash
aws eks create-addon --cluster-name "$(terraform -chdir=infra/terraform output -raw cluster_name)" --addon-name aws-ebs-csi-driver --service-account-role-arn "$(aws iam get-role --role-name "${CLUSTER_NAME:-enterprise-devops-lab}-ebs-csi-role" --query 'Role.Arn' --output text)" --region "$AWS_REGION"
```
If add-on already exists, inspect it with `aws eks describe-addon` and use `aws eks update-addon` instead of trying to create a duplicate.

**Command 5 – Verify the CSI controller**
```bash
kubectl get pods -n kube-system | grep ebs-csi
```
Expected: controller and node plugin pods become Ready. Check `kubectl describe addon` in AWS Console/CLI if the add-on remains degraded.

## 12. Build and publish images to Amazon ECR

**Objective:** Build the six Part 1 services on the laptop and push immutable Git-SHA/build tags.  
**Where:** Ubuntu terminal – repository root.

**Command 1 – Get account ID**
```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

**Command 2 – Compose the registry host**
```bash
export ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

**Command 3 – Set a unique image tag**
```bash
export IMAGE_TAG="git-$(git rev-parse --short=12 HEAD)-$(date +%Y%m%d%H%M%S)"
```
The time suffix makes a unique ECR tag when rebuilding the same commit. ECR repositories are immutable, so never reuse a tag.

**Command 4 – Authenticate Docker to ECR**
```bash
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR_REGISTRY"
```
Expected: `Login Succeeded`.

**Command 5 – Build and push all services**
```bash
for service in api-gateway user-service product-service order-service payment-worker notification-worker; do
  docker build -f docker/Dockerfile.node-service --build-arg SERVICE="$service" -t "$ECR_REGISTRY/enterprise-devops/$service:$IMAGE_TAG" .
  docker push "$ECR_REGISTRY/enterprise-devops/$service:$IMAGE_TAG"
done
```
Expected: six images pushed. This is intentionally a laptop build to preserve the primary development workflow. A production CI system should build in an isolated ephemeral agent.

**Command 6 – Verify images**
```bash
aws ecr describe-images --repository-name enterprise-devops/api-gateway --region "$AWS_REGION" --query 'imageDetails[].{tags:imageTags,digest:imageDigest}'
```
Repeat for each repository or query the ECR console.

**Checkpoint:** Six repositories contain a tag beginning `git-`; the tag is immutable and its digest is recorded.

## 13. Jenkins installation and safe configuration

**Objective:** Run Jenkins locally on the Ubuntu laptop and let it orchestrate test/build/push steps. No EC2 Jenkins instance is required.  
**Where:** Ubuntu terminal and browser at `http://localhost:8081`.

**Security design note:** A Jenkins process that controls the Docker socket can effectively obtain root-level control of the host. For a personal learning laptop, use a dedicated OS account or disposable Ubuntu VM, bind Jenkins to loopback only, keep it patched and never expose it directly to the public internet. Production Jenkins should use isolated build agents and managed IAM roles/credentials.

Install Java 21 and Jenkins LTS from the official Jenkins Linux repository instructions: <https://www.jenkins.io/doc/book/installing/linux/>. Follow the current signing-key and repository procedure exactly; do not use a copied third-party key.

**Command 1 – Install Java runtime**
```bash
sudo apt update
```
```bash
sudo apt install -y fontconfig openjdk-21-jre
```

**Command 2 – Add official Jenkins LTS repository**
Follow the official Jenkins Debian/Ubuntu installation page for the current `jenkins.io-2023.key` key and `debian-stable` repository entries. The repository key/release configuration may change; do not bypass signature validation.

**Command 3 – Install and enable Jenkins**
```bash
sudo apt update
```
```bash
sudo apt install -y jenkins
```
```bash
sudo systemctl enable --now jenkins
```

**Command 4 – Confirm Jenkins service**
```bash
sudo systemctl status jenkins --no-pager
```

**Command 5 – Retrieve initial setup password**
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

**Browser step:** Open `http://localhost:8081` only if you changed Jenkins’s port to 8081, otherwise use the configured local port (default 8080). Complete setup, install suggested plugins plus Pipeline, Git, Credentials Binding, SSH Agent and Docker Pipeline only if your chosen pipeline uses them. Create an administrator account. Set the Jenkins URL to a local-only URL.

If the Jenkins package uses port 8080 and it conflicts with the Part 1 gateway, either stop the local Compose stack while configuring Jenkins or change Jenkins HTTP port to 8081 and restart the service:
```bash
sudo systemctl edit jenkins
```
Add:
```ini
[Service]
Environment="JENKINS_PORT=8081"
```
Then:
```bash
sudo systemctl daemon-reload
sudo systemctl restart jenkins
```
Verify the listener with `sudo ss -ltnp | grep 8081`.

**Docker access for Jenkins agent:** Configure a dedicated build agent or a separate VM with Docker Engine and Docker CLI. For a deliberately isolated local lab only, adding the Jenkins service user to the Docker group is a major privilege escalation:
```bash
sudo usermod -aG docker jenkins
```
Restart Jenkins and verify Docker from a Jenkins pipeline. Revert this access after the lab if Jenkins no longer needs it. Never run an internet-exposed production controller with unrestricted host Docker access.

**AWS credentials in Jenkins:** Do not put long-lived AWS keys in a Jenkinsfile. For local learning, use the AWS CLI SSO profile from a controlled build agent and refresh SSO before the build. A Jenkins service account does not automatically inherit your interactive terminal’s environment or SSO cache. In a production Jenkins deployment on AWS, attach a narrowly scoped instance/agent role or use OIDC federation and short-lived STS credentials.

## 14. Jenkinsfile – test, build, publish and update GitOps

**Objective:** Automate CI and change the desired image tag in a separate GitOps repository. Argo CD performs deployment; Jenkins does not run `kubectl apply` in this model.

### 14.1 Create a GitOps repository

**Where:** GitHub website.

Create a second repository named `enterprise-devops-gitops`. Keep it private initially. Clone it locally:
```bash
cd ~
```
```bash
git clone YOUR_GITOPS_REPO_SSH_URL enterprise-devops-gitops
```
Add repository deploy credentials in Jenkins Credentials with the minimum permission needed to push to this repository. Do not put tokens in the Jenkinsfile.

### 14.2 Create Jenkins credentials

In Jenkins → Manage Jenkins → Credentials:

- `gitops-repo-ssh`: SSH private key for the GitOps repository write deploy key (private key in Jenkins credential store, public key registered in GitHub).
- AWS authentication: use the approved short-lived identity mechanism for the build agent. Do not save a permanent administrator key.
- Do not store `.env` or PostgreSQL local development passwords as Jenkins credentials; cloud database password will be created later as a Kubernetes Secret for this lab.

### 14.3 Create `Jenkinsfile` in application repository

**File:** `Jenkinsfile` at `~/enterprise-devops-platform/Jenkinsfile`.

```groovy
pipeline {
  agent any
  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 40, unit: 'MINUTES')
  }
  triggers { pollSCM('H/5 * * * *') }
  environment {
    AWS_REGION = 'YOUR_AWS_REGION'
    GITOPS_REPO = 'YOUR_GITOPS_REPO_SSH_URL'
    GITOPS_BRANCH = 'main'
    GITOPS_CREDENTIALS = 'gitops-repo-ssh'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Unit tests and lint') {
      steps {
        sh 'npm ci'
        sh 'npm run lint'
        sh 'npm test'
        sh 'for d in services/*; do npm ci --prefix "$d"; npm test --prefix "$d"; done'
      }
    }
    stage('Build images') {
      steps {
        script {
          env.AWS_ACCOUNT_ID = sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()
          env.ECR_REGISTRY = "${env.AWS_ACCOUNT_ID}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"
          env.IMAGE_TAG = "git-${env.GIT_COMMIT.take(12)}-${env.BUILD_NUMBER}"
          sh "aws ecr get-login-password --region ${env.AWS_REGION} | docker login --username AWS --password-stdin ${env.ECR_REGISTRY}"
          sh '''
            set -euo pipefail
            for service in api-gateway user-service product-service order-service payment-worker notification-worker; do
              docker build -f docker/Dockerfile.node-service --build-arg SERVICE="$service" \
                -t "$ECR_REGISTRY/enterprise-devops/$service:$IMAGE_TAG" .
            done
          '''
        }
      }
    }
    stage('Publish immutable images') {
      steps {
        sh '''
          set -euo pipefail
          for service in api-gateway user-service product-service order-service payment-worker notification-worker; do
            docker push "$ECR_REGISTRY/enterprise-devops/$service:$IMAGE_TAG"
          done
        '''
      }
    }
    stage('Update GitOps desired state') {
      steps {
        sshagent(credentials: [env.GITOPS_CREDENTIALS]) {
          sh '''
            set -euo pipefail
            rm -rf ../gitops-work
            git clone --branch "$GITOPS_BRANCH" "$GITOPS_REPO" ../gitops-work
            cd ../gitops-work
            for service in api-gateway user-service product-service order-service payment-worker notification-worker; do
              sed -i "s|tag: .*|tag: $IMAGE_TAG|" "helm/enterprise-platform/values-$service.yaml"
            done
            git config user.name "jenkins-ci"
            git config user.email "jenkins-ci@example.invalid"
            git add helm/enterprise-platform/values-*.yaml
            git commit -m "chore: deploy $IMAGE_TAG [skip ci]" || echo "No changes to commit"
            git push origin "$GITOPS_BRANCH"
          '''
        }
      }
    }
  }
  post {
    always { sh 'docker image prune -f || true' }
    success { echo 'CI succeeded; Argo CD will reconcile the GitOps repository.' }
    failure { echo 'Pipeline failed. Inspect the failing stage logs before retrying.' }
  }
}
```

**Important pipeline integration checks:**

1. Replace `YOUR_AWS_REGION` and `YOUR_GITOPS_REPO_SSH_URL`; these are configuration values, not AWS resource IDs.
2. Jenkins job must use the `enterprise-devops-platform` repository and execute this `Jenkinsfile`.
3. Configure the Jenkins agent with Git, Docker CLI/daemon access, AWS CLI v2, Node.js 24, npm, and permissions to push to the six ECR repositories and write the GitOps repository.
4. `npm test` root script and per-service installs are intentionally both shown: adjust the root script only after verifying the actual project structure. A cleaner production pipeline runs `npm ci` in each service directory, then that service’s test command, and caches npm safely.
5. This example updates one values file per service; the GitOps chart files must exist as specified in Section 16.
6. For internet-hosted GitHub webhooks, configure a protected webhook endpoint through a secure ingress/tunnel; do not expose a laptop Jenkins port directly. The sample uses `pollSCM` to avoid requiring an inbound public connection.

**Where:** Jenkins website – create **New Item → Pipeline → Pipeline script from SCM**; repository is application repository; branch `main`; script path `Jenkinsfile`.

**Verification:** Build once, inspect all stages, confirm six new ECR image tags, and verify one commit in `enterprise-devops-gitops`. If AWS SSO has expired, renew SSO on the agent and rerun.

## 15. Create the Helm chart in the GitOps repository

**Objective:** Version Kubernetes desired state separately from source code and let Argo CD reconcile it.  
**Where:** VS Code editor.  
**Root:** `~/enterprise-devops-gitops`.

Create this structure:
```text
enterprise-devops-gitops/
├── apps/enterprise-platform.yaml
└── helm/enterprise-platform/
    ├── Chart.yaml
    ├── values.yaml
    ├── values-api-gateway.yaml
    ├── values-user-service.yaml
    ├── values-product-service.yaml
    ├── values-order-service.yaml
    ├── values-payment-worker.yaml
    ├── values-notification-worker.yaml
    └── templates/
        ├── app-config.yaml
        ├── app-deployments.yaml
        ├── app-services.yaml
        └── postgres.yaml
```

### 15.1 `helm/enterprise-platform/Chart.yaml`
```yaml
apiVersion: v2
name: enterprise-platform
description: Enterprise DevOps microservices learning platform
type: application
version: 0.1.0
appVersion: "1.0.0"
```

### 15.2 `helm/enterprise-platform/values.yaml`
```yaml
namespace: enterprise
replicaCount: 1
imagePullPolicy: IfNotPresent
imageRegistry: YOUR_AWS_ACCOUNT_ID.dkr.ecr.YOUR_AWS_REGION.amazonaws.com/enterprise-devops
imageTag: set-by-jenkins

services:
  api-gateway: { port: 8080, kind: http }
  user-service: { port: 3001, kind: http }
  product-service: { port: 3002, kind: http }
  order-service: { port: 3003, kind: http }
  payment-worker: { kind: worker }
  notification-worker: { kind: worker }

postgres:
  image: postgres:16-alpine
  storage: 8Gi
  storageClassName: gp3
```

Replace the account and region placeholders. The image tags are overridden by service-specific values files after Jenkins pushes images.

### 15.3 Per-service values files

Each file has the same `tag` key which the Jenkins pipeline updates. Create all six exactly:

**`values-api-gateway.yaml`**
```yaml
services:
  api-gateway:
    tag: set-by-jenkins
```

**`values-user-service.yaml`**
```yaml
services:
  user-service:
    tag: set-by-jenkins
```

**`values-product-service.yaml`**
```yaml
services:
  product-service:
    tag: set-by-jenkins
```

**`values-order-service.yaml`**
```yaml
services:
  order-service:
    tag: set-by-jenkins
```

**`values-payment-worker.yaml`**
```yaml
services:
  payment-worker:
    tag: set-by-jenkins
```

**`values-notification-worker.yaml`**
```yaml
services:
  notification-worker:
    tag: set-by-jenkins
```

### 15.4 `templates/app-config.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: enterprise-app-config
  namespace: {{ .Values.namespace }}
data:
  PGHOST: postgres
  PGPORT: "5432"
  PGDATABASE: enterprise_devops
  USER_SERVICE_URL: http://user-service:3001
  PRODUCT_SERVICE_URL: http://product-service:3002
  ORDER_SERVICE_URL: http://order-service:3003
```

### 15.5 `templates/app-deployments.yaml`
```yaml
{{- range $name, $cfg := .Values.services }}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ $name }}
  namespace: {{ $.Values.namespace }}
  labels: { app.kubernetes.io/name: {{ $name }} }
spec:
  replicas: {{ $.Values.replicaCount }}
  selector:
    matchLabels: { app.kubernetes.io/name: {{ $name }} }
  template:
    metadata:
      labels: { app.kubernetes.io/name: {{ $name }} }
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: {{ $name }}
          image: "{{ $.Values.imageRegistry }}/{{ $name }}:{{ default $.Values.imageTag $cfg.tag }}"
          imagePullPolicy: {{ $.Values.imagePullPolicy }}
          envFrom:
            - configMapRef: { name: enterprise-app-config }
            {{- if ne $name "api-gateway" }}
            - secretRef: { name: enterprise-db }
            {{- end }}
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          resources:
            requests: { cpu: 50m, memory: 96Mi }
            limits: { cpu: 500m, memory: 256Mi }
          {{- if eq $cfg.kind "http" }}
          ports:
            - name: http
              containerPort: {{ $cfg.port }}
          startupProbe:
            httpGet: { path: /healthz, port: http }
            failureThreshold: 20
            periodSeconds: 3
          readinessProbe:
            httpGet: { path: /readyz, port: http }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            initialDelaySeconds: 15
            periodSeconds: 20
          {{- end }}
{{- end }}
```

**Note about secrets, container user and filesystem:** The API Gateway receives only the non-secret ConfigMap; the database Secret is injected into database-backed services and workers, not the gateway. The Node base image’s `node` user is typically UID/GID 1000, which matches this manifest. `readOnlyRootFilesystem` is a stronger restriction; if a library requires temporary writes, add a bounded `emptyDir` mounted at the exact needed path rather than turning the restriction off globally. PostgreSQL uses a different user and its own manifest.

### 15.6 `templates/app-services.yaml`
```yaml
{{- range $name, $cfg := .Values.services }}
{{- if eq $cfg.kind "http" }}
---
apiVersion: v1
kind: Service
metadata:
  name: {{ $name }}
  namespace: {{ $.Values.namespace }}
spec:
  type: ClusterIP
  selector: { app.kubernetes.io/name: {{ $name }} }
  ports:
    - name: http
      port: {{ $cfg.port }}
      targetPort: http
{{- end }}
{{- end }}
```

### 15.7 `templates/postgres.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: {{ .Values.namespace }}
spec:
  type: ClusterIP
  selector: { app: postgres }
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: {{ .Values.namespace }}
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels: { app: postgres }
  template:
    metadata:
      labels: { app: postgres }
    spec:
      containers:
        - name: postgres
          image: {{ .Values.postgres.image }}
          ports:
            - name: postgres
              containerPort: 5432
          env:
            - name: POSTGRES_DB
              valueFrom: { secretKeyRef: { name: enterprise-db, key: POSTGRES_DB } }
            - name: POSTGRES_USER
              valueFrom: { secretKeyRef: { name: enterprise-db, key: POSTGRES_USER } }
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: enterprise-db, key: POSTGRES_PASSWORD } }
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { cpu: 500m, memory: 768Mi }
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]
            initialDelaySeconds: 10
            periodSeconds: 10
  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: {{ .Values.postgres.storageClassName }}
        resources:
          requests:
            storage: {{ .Values.postgres.storage }}
```

**Important database initialization difference:** Part 1’s Docker initialization SQL is mounted to `/docker-entrypoint-initdb.d`. This chart does not yet mount those SQL files. Apply the same schema to the EKS PostgreSQL instance once using a Kubernetes Job or `kubectl exec` before creating API traffic. The exact one-time procedure is given in Section 18. Do not repeatedly apply a destructive schema reset.

### 15.8 `templates/storageclass.yaml`
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

The StorageClass `Delete` reclaim policy means deleting the PVC can delete its backing volume. Take backups and confirm the PVC lifecycle before deleting a namespace. Production stateful systems should use an explicit retention/backup strategy.

### 15.9 Validate chart before pushing

**Where:** Ubuntu terminal – GitOps repository root.

**Command 1 – Add Helm repo only if needed (not required for this local chart)**
```bash
helm version
```

**Command 2 – Lint chart**
```bash
helm lint helm/enterprise-platform
```

**Command 3 – Render YAML locally**
```bash
helm template enterprise-platform helm/enterprise-platform --namespace enterprise > /tmp/enterprise-platform-rendered.yaml
```
```bash
kubectl apply --dry-run=client -f /tmp/enterprise-platform-rendered.yaml
```
For server-side schema validation, use `kubectl apply --dry-run=server` only after a cluster exists and your context is correct.

**Command 4 – Commit and push GitOps repository**
```bash
git add helm/enterprise-platform
```
```bash
git commit -m "feat: add enterprise platform Helm chart"
```
```bash
git push -u origin main
```

## 16. Install Argo CD and connect the GitOps repository

**Objective:** Install Argo CD and have it reconcile the GitOps chart into the `enterprise` namespace.  
**Where:** Kubernetes command – Ubuntu terminal.

**Command 1 – Create namespaces**
```bash
kubectl create namespace argocd
```
```bash
kubectl create namespace enterprise
```

**Command 2 – Install the standard Argo CD manifest**
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
This standard install is suitable for a demonstration, not high availability or a production multi-team environment. In production, pin a tested Argo CD release and use the HA installation guidance.

**Command 3 – Wait for Argo CD pods**
```bash
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
```

**Command 4 – Read initial admin password (temporary bootstrap only)**
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```
Change/disable the initial admin account after bootstrap; do not put the password in Git or screenshots.

**Command 5 – Port-forward UI locally**
```bash
kubectl port-forward svc/argocd-server -n argocd 8082:443
```
Keep this terminal open. Browse to `https://localhost:8082` and accept the local self-signed certificate warning for this lab only. Do not publish the admin service publicly.

### 16.1 Add GitOps Application manifest

**File:** `apps/enterprise-platform.yaml` in GitOps repository.
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: enterprise-platform
  namespace: argocd
spec:
  project: default
  source:
    repoURL: YOUR_GITOPS_REPO_HTTPS_URL
    targetRevision: main
    path: helm/enterprise-platform
    helm:
      valueFiles:
        - values-api-gateway.yaml
        - values-user-service.yaml
        - values-product-service.yaml
        - values-order-service.yaml
        - values-payment-worker.yaml
        - values-notification-worker.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: enterprise
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Replace `YOUR_GITOPS_REPO_HTTPS_URL` with the actual HTTPS clone URL. For a private GitOps repository, add repository credentials to Argo CD securely (`argocd repo add` or UI) using a scoped GitHub deploy token/SSH deploy key stored as a Kubernetes Secret. Do not commit repository credentials.

**Command 1 – Push application manifest**
```bash
git add apps/enterprise-platform.yaml
```
```bash
git commit -m "feat: add Argo CD application"
```
```bash
git push origin main
```

**Command 2 – Apply Application object**
```bash
kubectl apply -f apps/enterprise-platform.yaml
```

**Command 3 – Watch Argo CD state**
```bash
kubectl get applications -n argocd
```
Expected after sync: `Synced` and `Healthy` (application may be degraded until DB secret/schema exist). If chart values do not yet point to pushed image tags, wait for first Jenkins run before expecting app deployments to become ready.

## 17. Create database Secret and deploy the PostgreSQL schema

**Objective:** Keep passwords out of Git and initialize the EKS PostgreSQL database.  
**Where:** Ubuntu terminal – Kubernetes context `enterprise-devops-lab`.

**Command 1 – Confirm active context and namespace**
```bash
kubectl config current-context
```
```bash
kubectl get namespace enterprise
```

**Command 2 – Generate a temporary strong lab password**
```bash
export DB_PASSWORD="$(openssl rand -hex 24)"
```
Store this value in an approved password manager for the duration of the lab. It is a demonstration database credential; do not reuse a real or personal password.

**Command 3 – Create namespace Secret (not committed to Git)**
```bash
kubectl create secret generic enterprise-db -n enterprise \
  --from-literal=POSTGRES_DB=enterprise_devops \
  --from-literal=POSTGRES_USER=app_user \
  --from-literal=POSTGRES_PASSWORD="$DB_PASSWORD" \
  --from-literal=PGDATABASE=enterprise_devops \
  --from-literal=PGUSER=app_user \
  --from-literal=PGPASSWORD="$DB_PASSWORD"
```
Expected: `secret/enterprise-db created`. For production use AWS Secrets Manager/External Secrets or Secrets Store CSI with appropriate IAM access, rotation and encryption; Kubernetes Secrets are base64-encoded and are not encrypted by base64 alone.

**Command 4 – Wait for PostgreSQL StatefulSet**
```bash
kubectl rollout status statefulset/postgres -n enterprise --timeout=300s
```
```bash
kubectl get pvc -n enterprise
```
Expected: a Bound PVC. If Pending, EBS CSI add-on, IAM service role and StorageClass must be checked.

### Initialize schema in the EKS database

Copy the Part 1 `database/init/001-schema.sql` file to the laptop and apply it using `kubectl exec` with `psql`. The database must be running and the PVC must be Bound.

**Command 5 – Apply schema from the local project root**
```bash
kubectl exec -i -n enterprise postgres-0 -- sh -c 'export PGPASSWORD="$POSTGRES_PASSWORD"; psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < ~/enterprise-devops-platform/database/init/001-schema.sql
```
Expected: tables and seed products are created. Reapplying this `CREATE TABLE IF NOT EXISTS` script does not delete rows; seed inserts are guarded by product names.

**Command 6 – Confirm tables**
```bash
kubectl exec -n enterprise postgres-0 -- sh -c 'export PGPASSWORD="$POSTGRES_PASSWORD"; psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "\\dt"'
```

## 18. Install AWS Load Balancer Controller and expose the gateway

**Objective:** Create an AWS ALB only for a planned ingress exercise. ALB hours and capacity units are chargeable. Do not create it for routine local tests.  
**Where:** AWS Console, Ubuntu terminal and Kubernetes.

The AWS Load Balancer Controller requires an IAM policy and a scoped IAM role/service account. Follow the current official AWS guide: <https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html>. Its IAM policy JSON changes with controller releases; download the policy corresponding to the controller version from the official Kubernetes SIG AWS controller release documentation, inspect it, then create a dedicated IAM policy. Do not use an unreviewed arbitrary policy from a blog.

**Command 1 – Confirm OIDC issuer**
```bash
aws eks describe-cluster --name "$(terraform -chdir=infra/terraform output -raw cluster_name)" --region "$AWS_REGION" --query 'cluster.identity.oidc.issuer' --output text
```

**Command 2 – Create LBC IAM service account**
After creating the dedicated IAM policy and role according to AWS’s official guide, create/associate a service account with `eksctl create iamserviceaccount`. Use service account name `aws-load-balancer-controller` in namespace `kube-system`, and attach only the controller policy. Do not attach full administrator permissions.

**Command 3 – Add Helm repository**
```bash
helm repo add eks https://aws.github.io/eks-charts
```
```bash
helm repo update
```

**Command 4 – Install controller**
```bash
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName="$(terraform -chdir=infra/terraform output -raw cluster_name)" \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region="$AWS_REGION" \
  --set vpcId="$(terraform -chdir=infra/terraform output -raw vpc_id)"
```
Before execution, select a controller/chart release compatible with the EKS version and pin the chart version with `--version X.Y.Z` after checking the official release matrix. This command intentionally does not invent a chart version.

**Command 5 – Verify controller**
```bash
kubectl get deployment aws-load-balancer-controller -n kube-system
```

### Ingress resource

**File:** `helm/enterprise-platform/templates/ingress.yaml` in GitOps repo. This uses the ALB controller and exposes only the gateway.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: enterprise-gateway
  namespace: {{ .Values.namespace }}
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /healthz
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-gateway
                port:
                  number: 8080
```

Commit and push the file. Argo CD will reconcile and the controller will provision an ALB. The public endpoint is HTTP for the learning step. For HTTPS, create/import an ACM certificate in the same region and add the certificate ARN annotation (`alb.ingress.kubernetes.io/certificate-arn`) and `alb.ingress.kubernetes.io/listen-ports` with HTTPS; redirect HTTP to HTTPS. Do not use an invented certificate ARN. DNS requires a domain you control and a Route 53 record or your DNS provider.

**Command 6 – Find ingress and ALB hostname**
```bash
kubectl get ingress -n enterprise -w
```
Expected: an ADDRESS hostname appears after controller reconciliation. Open AWS EC2 → Load Balancers to verify and record the ALB. Delete the Ingress when finished to trigger ALB cleanup.

## 19. Jenkins-to-Argo CD workflow and deployment verification

**Objective:** Prove the GitOps handoff end-to-end.  
**Where:** Jenkins website, GitHub website, Kubernetes CLI.

1. Confirm the GitOps chart was pushed and Argo CD `Application` exists.
2. Run Jenkins with an application change/commit.
3. Confirm tests pass and images are pushed to six ECR repos with immutable `git-...` tags.
4. Confirm Jenkins creates a Git commit updating all six `values-<service>.yaml` files.
5. Open Argo CD UI → Applications → `enterprise-platform`; observe OutOfSync → Syncing → Synced and Healthy.
6. Confirm Pods and Services:

**Command 1 – List deployments and pods**
```bash
kubectl get deployments,pods,services -n enterprise -o wide
```

**Command 2 – Wait for app deployments**
```bash
kubectl rollout status deployment/api-gateway -n enterprise --timeout=300s
```
```bash
kubectl rollout status deployment/user-service -n enterprise --timeout=300s
```
Repeat for product and order service; confirm both workers are Ready.

**Command 3 – Local port-forward to gateway**
```bash
kubectl port-forward -n enterprise service/api-gateway 8083:8080
```
Then in another Ubuntu terminal:
```bash
curl -fsS http://localhost:8083/readyz | jq .
```
Expected: ready status.

**Command 4 – Run the Part 1 smoke test against EKS**
```bash
BASE_URL=http://localhost:8083 ~/enterprise-devops-platform/scripts/smoke-test.sh
```
Expected: order reaches paid and notification worker logs `order_paid`.

**Evidence:** Save a sanitized Argo CD health screenshot, EKS pod status, an image digest from ECR, and a Jenkins stage summary. Do not expose Secrets or initial admin passwords.

## 20. Rollback procedures

**Objective:** Restore a known-good application version through GitOps.  
**Where:** GitHub website or Ubuntu terminal.

Preferred rollback is a revert of the GitOps values commit, not an untracked manual `kubectl set image` change (Argo CD would reconcile it away).

**Command 1 – Inspect recent GitOps history**
```bash
cd ~/enterprise-devops-gitops
```
```bash
git log --oneline -10
```

**Command 2 – Revert the bad image update commit**
```bash
git revert YOUR_BAD_GITOPS_COMMIT_SHA
```
Replace with the real commit SHA from `git log`.

**Command 3 – Push rollback commit**
```bash
git push origin main
```

**Command 4 – Watch Argo CD and rollout**
```bash
kubectl get applications -n argocd
```
```bash
kubectl rollout status deployment/api-gateway -n enterprise --timeout=300s
```
Repeat for affected deployments and run the smoke test. Preserve the failed image digest and logs for RCA.

## 21. Terraform destroy and AWS cleanup

**Objective:** Stop AWS spending after the planned lab.  
**Where:** Ubuntu terminal, AWS Console and Kubernetes.

**Do not destroy before backing up required evidence and confirming no shared resources depend on this lab.** The Terraform backend S3 bucket is created outside Terraform and remains until explicitly deleted. The GitHub GitOps repository also remains.

**Command 1 – Remove ALB Ingress first**
```bash
kubectl delete ingress enterprise-gateway -n enterprise --ignore-not-found
```
Wait until the ALB disappears from EC2 → Load Balancers. This can take several minutes.

**Command 2 – Delete Argo CD Application**
```bash
kubectl delete application enterprise-platform -n argocd --ignore-not-found
```

**Command 3 – Remove workload namespace and PVCs**
```bash
kubectl delete namespace enterprise
```
This removes workloads and PVCs. EBS volumes may be retained depending on StorageClass reclaim policy; verify in EC2 → Volumes before deleting leftover volumes. Take any required DB backup first.

**Command 4 – Destroy the Terraform resources (inspect plan first)**
```bash
cd ~/enterprise-devops-platform/infra/terraform
```
```bash
terraform plan -destroy -out=destroy.tfplan
```
```bash
terraform show destroy.tfplan
```
Review that it targets only this project’s resources and no shared infrastructure.

**Command 5 – Apply destroy plan**
```bash
terraform apply destroy.tfplan
```
Expected: VPC, EKS, node group, IAM and ECR repositories managed by Terraform are removed. If ECR repositories contain images, Terraform may fail deleting them; inspect the exact repository then delete only after ensuring images are no longer required.

**Command 6 – Verify no EKS cluster remains**
```bash
aws eks list-clusters --region "$AWS_REGION"
```

**Command 7 – Verify EC2 load balancers, NAT gateways and volumes**
Use AWS Console → EC2 → Load Balancers / NAT Gateways / Volumes, or filter by `Project=enterprise-devops-platform`. Remove only leftover lab resources. Check Elastic IPs; unattached EIPs can still incur charges.

**Command 8 – Delete S3 backend bucket only after state is no longer needed**
Retain Terraform state versions for audit/recovery. If you decide to delete the backend, empty all object versions and delete markers using a carefully reviewed command or console workflow, then delete the bucket. Do not delete it before `terraform destroy` completes.

**Command 9 – Sign out of SSO**
```bash
aws sso logout --profile devops-lab
```

## 22. Part 2 verification checklist

- [ ] Billing/credits and cost budget reviewed; NAT/ALB/EKS costs understood.
- [ ] AWS CLI v2 uses SSO and correct account/region.
- [ ] Terraform state is in encrypted/versioned private S3 with S3 lockfile.
- [ ] `terraform fmt`, `validate`, `plan` and `show` were reviewed before apply.
- [ ] VPC has two public and two private subnets across AZs.
- [ ] EKS cluster is Active; nodes are Ready.
- [ ] EKS API endpoint is restricted to a trusted CIDR.
- [ ] Six immutable ECR repositories exist and have images.
- [ ] Jenkins tests, builds, publishes and updates GitOps values.
- [ ] Helm chart renders and includes all six app deployments.
- [ ] DB Secret is created outside Git; PostgreSQL PVC is Bound; schema is loaded.
- [ ] Argo CD reports Synced and Healthy.
- [ ] Gateway smoke test passes through EKS.
- [ ] Rollback procedure is understood and rehearsed.
- [ ] AWS resources are destroyed after the exercise.

## Official references checked for this guide

- AWS CLI v2 installation: <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>
- EKS Kubernetes versions/support: <https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html>
- AWS EKS add-ons: <https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html>
- EBS CSI driver: <https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html>
- EKS IAM Roles for Service Accounts: <https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html>
- EKS AWS Load Balancer Controller: <https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html>
- Terraform S3 backend and lock file: <https://developer.hashicorp.com/terraform/language/backend/s3>
- Terraform installation: <https://developer.hashicorp.com/terraform/install>
- kubectl installation and version skew: <https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/>
- Helm installation: <https://helm.sh/docs/intro/install/>
- Argo CD installation: <https://argo-cd.readthedocs.io/en/stable/operator-manual/installation/>
- Jenkins on Linux: <https://www.jenkins.io/doc/book/installing/linux/>
- AWS Pricing Calculator: <https://calculator.aws/>

---

**Handoff to Part 3:** The GitOps repository is the source of deployment truth. Keep ECR image tags immutable, use Kubernetes Secret references for database credentials, and use the EKS cluster context `enterprise-devops-lab` only while the lab exists. Part 3 adds security scanning, image signing, telemetry, SLOs and troubleshooting.
