# Project 1 --- Enterprise-Grade Node.js Microservices CI/CD Platform on AWS EKS

**Implementation guide \| Three parts \| Docker-first \| Cost-controlled
\| Expert learning path**

> **Goal:** Build and operate a production-style software delivery
> platform for Node.js microservices using GitHub, Jenkins, Docker,
> Amazon ECR, Terraform, Amazon EKS, Kubernetes, Helm, Argo CD,
> DevSecOps controls, and observability.
>
> **Working principle:** Every step must be repeatable, testable,
> documented, and reversible. Do not copy commands blindly. Understand
> the expected result before moving to the next step.

------------------------------------------------------------------------

## Project facts and important constraints

  -----------------------------------------------------------------------
  Item                                Decision
  ----------------------------------- -----------------------------------
  Cloud                               AWS

  Kubernetes                          Amazon EKS

  Application                         Node.js / Express microservices

  Source control                      GitHub

  CI                                  Jenkins

  Containers                          Docker

  Registry                            Amazon ECR

  Infrastructure as Code              Terraform

  CD                                  Argo CD + Helm (GitOps)

  Monitoring                          Prometheus + Grafana

  Logs                                Loki

  Alerting                            Alertmanager

  Security                            SonarQube, Trivy, Checkov, Syft,
                                      Cosign

  Database                            PostgreSQL

  Async messaging                     Amazon SQS (later phase)

  Development approach                Tools run in Docker containers on a
                                      remote AWS development host; do not
                                      install the toolchain on the laptop

  Budget                              Up to USD 200 AWS credits; usage
                                      must be checked continuously
  -----------------------------------------------------------------------

### Important AWS credit and billing warning

-   AWS promotional credits are not the same thing as a hard spending
    limit.
-   Confirm whether the account is on the **Free plan** or **Paid plan
    with credits**. Some paid-only services and features may not be
    available on the Free plan. EKS access may require an account-plan
    upgrade.
-   AWS states that an EKS cluster with a Kubernetes version under
    standard support costs **USD 0.10 per cluster-hour**, before worker
    compute, EBS, public IPv4, load balancers, data transfer, logs, NAT
    gateways, and other resources. A continuously running cluster can
    therefore consume a material part of the credit balance.
-   A budget alert does not automatically stop resources.
-   Credits may expire. Check the credit balance and expiry date in
    Billing before starting.
-   Do not create NAT Gateways, load balancers, RDS, EKS clusters, or
    large EC2 instances until the relevant stage tells you to.
-   Use local-in-the-cloud Docker Compose and `kind` for frequent
    development. Create EKS only for planned AWS integration exercises,
    then destroy it.
-   Never assume a resource is free because the account is called Free
    Tier.

Official references: - AWS Free Tier FAQ:
https://aws.amazon.com/free/free-tier-faqs/ - AWS EKS pricing:
https://aws.amazon.com/eks/pricing/ - AWS Billing / Free Tier tracking:
https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html -
AWS Pricing Calculator: https://calculator.aws/

### Laptop software policy

The laptop is only a browser/terminal client. The development toolchain
runs on a remote Linux EC2 development host in Docker containers.

**A remote host still needs Docker Engine installed on that host.** This
satisfies the requirement not to install Docker, Node.js, Terraform,
Jenkins, kubectl, Helm, or other DevOps tools on the laptop.

Recommended access pattern: 1. Use AWS Console and browser-based EC2
Instance Connect or a secured browser IDE hosted on the remote
development host. 2. Keep SSH/browser access restricted to your current
public IP. 3. Prefer AWS Systems Manager Session Manager where
practical. 4. Do not expose Jenkins, Docker API, code-server, Grafana,
or SonarQube publicly without authentication and network restrictions.
5. Do not expose the Docker daemon TCP port (2375/2376) to the internet.

------------------------------------------------------------------------

# Architecture overview

## End-to-end delivery flow

``` text
Developer browser / remote workspace
              |
              v
         Git + GitHub
              |
       Pull Request / review
              |
              v
        Jenkins CI pipeline
              |
       +------+-----------------------------+
       |                                    |
       v                                    v
  Node.js tests                       Security checks
  lint / coverage                     SonarQube / Trivy
       |                                    |
       +----------------+-------------------+
                        |
                        v
                Docker image build
                        |
                  image scan / SBOM
                        |
                        v
                 Amazon ECR
                        |
                        v
             Update GitOps repository
                        |
                        v
                    Argo CD
                        |
                        v
                 Amazon EKS
                        |
              Kubernetes Services
                        |
                 Node.js Pods
                        |
             PostgreSQL / SQS later
                        |
                        v
      Prometheus / Grafana / Loki / Alertmanager
```

## Logical AWS network target

Production target: - One VPC, example CIDR `10.0.0.0/16`. - Two
Availability Zones. - Two public subnets for internet-facing load
balancer placement. - Two private subnets for worker nodes. - EKS
control plane managed by AWS. - Worker nodes in private subnets. -
Ingress via AWS Load Balancer Controller and ALB. - Private egress
through NAT Gateway or selected VPC endpoints. - ECR for container
images. - S3 for Terraform state, encrypted and versioned.

Budget lab: - Use a local `kind` cluster on the remote development host
for day-to-day Kubernetes work. - Use EKS only for integration
exercises. - Start with one small worker node and understand that this
is **not highly available**. - Avoid NAT Gateway initially. If
public-subnet workers are used for a temporary lab, restrict all inbound
access and do not mistake this for the production security design. - Do
not create an ALB until the ingress milestone. - Destroy the EKS
environment after the exercise.

## Application architecture

Build these independently deployable Node.js services:

1.  `api-gateway` --- external API entry point and routing.
2.  `user-service` --- registration, authentication, user profiles.
3.  `product-service` --- product catalogue and inventory.
4.  `order-service` --- order creation and order status.
5.  `payment-worker` --- simulated payment processing.
6.  `notification-worker` --- asynchronous notifications.

Use Express, structured JSON logging, request IDs, health endpoints,
environment-based configuration, automated tests, and graceful shutdown.

For the first cost-controlled version, use PostgreSQL in Docker Compose.
Later, evaluate RDS and SQS as managed AWS integrations. Use separate
logical databases or schemas and separate service credentials; do not
let every service freely access every other service's tables.

------------------------------------------------------------------------

# PART 1 --- Build the application and Docker-based engineering environment

**Outcome:** A working microservices application, repeatable Docker
images, local integration tests, and a browser-accessible remote
development environment. No DevOps toolchain needs to be installed on
the laptop.

## 1.1 Confirm AWS account and billing status

Before provisioning any compute:

1.  Sign in to the AWS Console.
2.  Open **Billing and Cost Management**.
3.  Check the account plan: Free or Paid.
4.  Open the Credits page and record:
    -   Total credits.
    -   Remaining credits.
    -   Expiration date.
5.  Open Cost Explorer and inspect current usage.
6.  Open AWS Budgets and create a monthly budget.
7.  Configure alerts at 25%, 50%, 75%, and 90% of the planned project
    spend.
8.  Enable billing and Free Tier usage notifications.
9.  Record the AWS account ID and selected region in a private project
    notes file. Never commit account secrets or credentials.

**Acceptance criteria** - You know whether EKS is available under the
current account plan. - You know the credit balance and expiry. -
Billing notifications are active. - You understand that alerts do not
stop spending.

## 1.2 Select a region

Compare `ap-south-1` (Mumbai) and `ap-southeast-1` (Singapore) using: -
EKS availability. - EC2 instance availability. - ECR and required
add-ons availability. - Service pricing. - Latency from your location.

Use one region consistently for the lab. Do not create resources in
multiple regions accidentally.

Set a project variable in your notes:

``` text
AWS_REGION=<chosen-region>
PROJECT_NAME=enterprise-devops
```

## 1.3 Create the remote Docker development host

Use a small, cost-appropriate Linux EC2 instance only after checking its
current price and eligibility. The host will run Docker Engine and the
project tool containers.

Security requirements: - Use a dedicated non-root Linux user for daily
work. - Restrict inbound access to your current IP. - Prefer Systems
Manager Session Manager or browser-based Instance Connect. - Do not
expose the Docker socket over TCP. - Do not store AWS root credentials
on the host. - Use an IAM role with only the permissions needed for the
current exercise. - Stop the host when not in use; stopping may not
remove EBS or public IPv4 charges. - Terminate it when the project stage
is complete and data has been backed up.

Install Docker Engine **on the EC2 host only**, using the official
Docker Engine installation instructions for the selected Linux
distribution. Do not install Docker Desktop on the laptop.

Official Docker installation docs:
https://docs.docker.com/engine/install/

Verify on the remote host:

``` bash
docker --version
docker compose version
docker info
```

Expected: - Docker client and server versions are displayed. - Docker
daemon is running. - The daily user can run Docker commands according to
the chosen permissions model.

**Security note:** Membership in the `docker` group is effectively
root-level access on the host. Use it only on a dedicated disposable
learning host, and understand the risk.

## 1.4 Use containers for the toolchain

Create a workspace on the remote host:

``` bash
mkdir -p ~/enterprise-devops/{app,infra,gitops,observability,docs}
cd ~/enterprise-devops
```

Run tools in containers rather than installing them on the laptop: -
Node.js container for application development and tests. - Docker Engine
on the remote host for image builds. - Terraform CLI container for
infrastructure work. - AWS CLI container for AWS commands. - kubectl and
Helm containers for Kubernetes administration. - Jenkins container for
CI. - SonarQube container only when needed. - Trivy and Checkov
containers for scans.

For commands that need the Docker daemon, use a controlled build-agent
design. Mounting `/var/run/docker.sock` into Jenkins gives Jenkins
effectively privileged access to the host. It is acceptable only as a
clearly documented lab shortcut on a disposable host. For a stronger
design, use isolated ephemeral agents and a remote BuildKit builder.

Do not run a privileged Docker daemon exposed to the public internet.

## 1.5 Create the GitHub repositories

Create separate repositories:

``` text
ecommerce-api-gateway
ecommerce-user-service
ecommerce-product-service
ecommerce-order-service
ecommerce-workers
devops-infrastructure
devops-gitops
devops-observability
```

Configure each repository: 1. Add a README. 2. Add `.gitignore`. 3. Add
a license if appropriate. 4. Protect the `main` branch. 5. Require pull
requests. 6. Require CI checks before merge. 7. Prevent force pushes to
`main`. 8. Do not commit `.env`, private keys, Terraform state,
kubeconfig, AWS credentials, or secrets.

Use feature branches:

``` text
feature/user-registration
feature/product-catalog
feature/order-api
bugfix/order-validation
```

## 1.6 Define the Node.js service standard

Each service should follow a consistent structure:

``` text
service-name/
├── src/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── middleware/
│   ├── config/
│   └── app.js
├── tests/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── README.md
└── .env.example
```

Use: - A supported Node.js LTS release. - Express. - `npm ci` for
reproducible installs. - ESLint. - Jest or Node's test runner. - A
structured JSON logger. - Request/correlation IDs. - Graceful SIGTERM
handling. - Environment variables for configuration.

Each service must implement: - `GET /health/live` -
`GET /health/ready` - A version/build endpoint such as `GET /version` -
Structured logs to stdout/stderr. - Correct HTTP status codes. - Input
validation. - Unit tests.

Do not return secrets, stack traces, or internal infrastructure details
from health endpoints.

## 1.7 Implement the services incrementally

Build in this order:

### Step A --- User Service

-   Registration endpoint.
-   Login endpoint.
-   Password hashing using a suitable password-hashing library.
-   JWT issuance and validation.
-   User profile endpoint.
-   Input validation and unit tests.

### Step B --- Product Service

-   Create product.
-   List products.
-   Get product by ID.
-   Update inventory.
-   Validate inventory cannot become negative.
-   Add unit tests.

### Step C --- Order Service

-   Create order.
-   Get order by ID.
-   List a user's orders.
-   Validate product availability.
-   Implement idempotency for order creation.
-   Add unit and integration tests.

### Step D --- API Gateway

-   Route requests to services.
-   Validate authentication where required.
-   Add request IDs.
-   Apply request size limits and basic rate limiting.
-   Return consistent error responses.

### Step E --- Background workers

-   Implement a payment simulator; do not integrate real payment
    credentials.
-   Implement notification processing.
-   Use a local queue or a simple adapter first.
-   Later replace the adapter with AWS SQS.

### Step F --- PostgreSQL

-   Run PostgreSQL in Docker Compose.
-   Create separate service databases or schemas.
-   Use separate database users.
-   Add migrations.
-   Add health checks and persistent local volumes.
-   Never commit database passwords.

## 1.8 Containerize every service

Use multi-stage Dockerfiles: 1. Dependency/build stage. 2. Runtime stage
with production dependencies only. 3. Non-root runtime user. 4. Minimal
base image. 5. Health check strategy compatible with Kubernetes probes.
6. No secrets in image layers. 7. `.dockerignore` excludes
`node_modules`, `.git`, local env files, logs, coverage, and build
output not needed at runtime.

Example Dockerfile pattern (adapt paths and package scripts for each
service):

``` dockerfile
FROM node:<supported-LTS>-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:<supported-LTS>-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=dependencies /app/node_modules ./node_modules
COPY package*.json ./
COPY src ./src
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

For a real production image, use a separate build stage and prune
development dependencies; pin base images by digest for release builds.
Verify that the selected base image includes the libraries your
dependencies require.

Build and test:

``` bash
docker build -t user-service:dev .
docker run --rm -p 3001:3000 user-service:dev
```

## 1.9 Create Docker Compose integration environment

Compose should start: - API Gateway. - User Service. - Product
Service. - Order Service. - Payment Worker. - Notification Worker. -
PostgreSQL. - Optional local queue emulator.

Requirements: - Named Docker network. - Health checks. - Persistent
database volume. - Environment variables from an untracked local
`.env`. - `depends_on` health conditions where supported. - Restart
policies appropriate for local development. - No unnecessary host port
exposure.

Run:

``` bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f
```

Test the full user-to-order flow using curl or an API client from the
remote development environment.

Stop without deleting data:

``` bash
docker compose down
```

Delete disposable local volumes only when intentionally resetting the
database:

``` bash
docker compose down -v
```

## 1.10 Add application tests and quality gates

Required test layers: - Unit tests for business logic. - API integration
tests. - Database integration tests. - Contract tests for service
boundaries. - Smoke tests for health endpoints.

Add: - ESLint. - Test coverage reports. - A reasonable coverage
threshold. - Dependency lockfile checks. - Failure tests for invalid
input and unavailable dependencies.

**Part 1 acceptance criteria** - All services run in Docker Compose. -
PostgreSQL data persists across container restarts. - API flows work
end-to-end. - Unit and integration tests pass. - Containers run as
non-root. - No credentials are committed. - The development workflow
works from the remote Docker host without installing the toolchain on
the laptop.

------------------------------------------------------------------------

# PART 2 --- Build AWS infrastructure, Jenkins CI, ECR, EKS, Kubernetes and GitOps CD

**Outcome:** Reproducible AWS infrastructure and an automated delivery
path from GitHub to EKS.

## 2.1 Bootstrap Terraform state storage

Terraform state must be stored remotely before the main infrastructure
is created.

Create a dedicated S3 bucket for state: - Globally unique bucket name. -
Block all public access. - Enable versioning. - Enable server-side
encryption. - Restrict access to the project IAM role. - Enable native
S3 state locking using `use_lockfile = true`. - Use a separate key for
each environment.

Example backend configuration:

``` hcl
terraform {
  backend "s3" {
    bucket       = "<state-bucket-name>"
    key          = "enterprise-devops/dev/terraform.tfstate"
    region       = "<aws-region>"
    encrypt      = true
    use_lockfile = true
  }
}
```

The bucket must exist before Terraform can initialize this backend.
Create it through a separately documented bootstrap step, then protect
it from accidental deletion.

Never commit state files.

## 2.2 Create Terraform repository structure

``` text
devops-infrastructure/
├── terraform/
│   ├── bootstrap/
│   ├── modules/
│   │   ├── networking/
│   │   ├── iam/
│   │   ├── ecr/
│   │   ├── eks/
│   │   ├── nodegroup/
│   │   └── observability/
│   └── environments/
│       ├── dev/
│       ├── staging/
│       └── production/
├── jenkins/
├── security/
└── scripts/
```

Each module must have: - `main.tf` - `variables.tf` - `outputs.tf` -
`versions.tf` - README with inputs, outputs, dependencies, and examples.

Pin Terraform and provider versions. Commit `.terraform.lock.hcl`.

## 2.3 Terraform engineering workflow

For every infrastructure change:

``` bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
```

Review the plan before applying:

``` bash
terraform apply tfplan
```

Do not use `-auto-approve` for initial learning or production-like
changes.

Use: - Variables and typed inputs. - Module outputs. - Locals for shared
expressions. - Data sources where appropriate. - Separate state keys per
environment. - `sensitive = true` for sensitive outputs (but do not
treat this as encryption). - Explicit tagging. - Lifecycle protections
for important resources. - Terraform plan review.

## 2.4 Build the VPC module

Target production topology: - VPC `10.0.0.0/16`. - Two public subnets in
different AZs. - Two private subnets in different AZs. - Internet
Gateway. - Public route tables. - Private route tables. - NAT or VPC
endpoints for controlled private egress. - Kubernetes subnet tags for
load balancer discovery. - Flow logs only if budget permits and
retention is controlled.

Example subnet allocation:

  Subnet      CIDR
  ----------- ----------------
  Public A    `10.0.1.0/24`
  Public B    `10.0.2.0/24`
  Private A   `10.0.11.0/24`
  Private B   `10.0.12.0/24`

**Budget lab alternative:** Start with the local `kind` cluster. When
EKS is needed, use the smallest viable lab topology and understand that
public-subnet worker nodes are a temporary learning compromise, not the
target production design. Do not create a NAT Gateway just to follow a
diagram.

## 2.5 Create IAM roles and permissions

Create separate roles for: - Terraform provisioning. - Jenkins image
publishing. - EKS cluster. - EKS worker nodes. - AWS Load Balancer
Controller. - Application workloads requiring AWS access.

Use least privilege: - Jenkins should push to specific ECR repositories,
not administer the AWS account. - Worker nodes should have only required
node permissions and image-pull access. - Application pods should
receive permissions through EKS Pod Identity or IRSA. - Do not put
long-lived access keys in images, Git, Jenkinsfiles, or Kubernetes
manifests.

Use short-lived role credentials where possible.

## 2.6 Create ECR repositories

Create one repository per service or a clearly documented repository
strategy.

Configure: - Image scanning. - Immutable tags for release images. -
Lifecycle policies. - Encryption. - Least-privilege repository access.

Use immutable tags such as:

``` text
user-service:git-<short-commit-sha>
order-service:git-<short-commit-sha>
```

Do not deploy `latest`.

## 2.7 Create EKS only for planned exercises

Before creating EKS: 1. Confirm the AWS account plan allows EKS. 2.
Check current EKS version support. 3. Estimate cluster, EC2, EBS, IPv4,
load balancer, and data transfer charges. 4. Check service quotas. 5.
Confirm the selected instance type is available in the selected AZs. 6.
Confirm the credit balance. 7. Set a calendar reminder to destroy the
cluster after the exercise.

Create: - EKS cluster. - Managed node group. - Cluster IAM role. - Node
IAM role. - EKS access entry / access policy. - Required networking
configuration. - EKS add-ons compatible with the chosen cluster version.

Use a small node group for the lab. A single node is not highly
available and may not have enough capacity to run every monitoring and
CI component. Keep Jenkins and heavy scanning tools on the remote
development host rather than on the EKS worker.

Configure kubeconfig:

``` bash
aws eks update-kubeconfig --region <region> --name <cluster-name>
kubectl get nodes
kubectl get namespaces
```

Verify: - Cluster API is reachable. - Nodes are `Ready`. - Core system
pods are healthy. - ECR image pulls work. - Worker node network access
works.

## 2.8 Install and verify EKS add-ons

Evaluate and install the required components: - VPC CNI. - CoreDNS. -
kube-proxy. - EBS CSI driver if persistent EBS volumes are needed. -
Metrics Server. - AWS Load Balancer Controller when ingress is
implemented.

Use versions compatible with the EKS Kubernetes version. Do not blindly
install the newest add-on version without checking compatibility.

## 2.9 Deploy Jenkins for CI

For the cost-controlled lab, run Jenkins in Docker on the remote
development host.

Separate: - Jenkins controller. - Build agents. - Credentials. - Shared
library. - Pipeline definitions.

Recommended initial pipeline stages:

1.  Checkout.
2.  Install dependencies with `npm ci`.
3.  Lint.
4.  Unit tests.
5.  Coverage.
6.  SonarQube analysis and quality gate.
7.  Dependency vulnerability scan.
8.  Docker build.
9.  Container image scan.
10. SBOM generation.
11. Image signing.
12. Push image to ECR.
13. Publish test and scan reports.

Jenkins requirements: - Jenkinsfile in source control. - Multibranch
pipeline. - Pull request validation. - Pipeline timeouts. - Retry only
for genuinely transient steps. - Parallel independent scans/tests. -
Artifact retention. - Build metadata. - No secrets in pipeline source. -
No deployment credentials in untrusted PR jobs.

**Docker build security:** Avoid giving untrusted pull-request jobs
unrestricted access to the host Docker socket. Use isolated ephemeral
agents or a controlled BuildKit builder. Document any lab-only socket
mount as a security exception.

## 2.10 Configure Jenkins to authenticate to AWS

Preferred approaches: - If Jenkins runs on EC2, attach a dedicated
instance role with restricted ECR permissions. - If Jenkins runs outside
AWS, use a supported short-lived federation approach rather than
long-lived IAM user keys. - Never put AWS access keys in a Dockerfile or
source repository.

Verify ECR authentication and push a test image before automating all
microservices.

## 2.11 Create Kubernetes Helm charts

Use a reusable chart or service-specific charts.

Each service should define: - Deployment. - Service. - ConfigMap. -
Secret references (not literal secrets). - ServiceAccount. - Resource
requests and limits. - Liveness/readiness/startup probes. - Rolling
update strategy. - Security context. - PodDisruptionBudget for
production. - Topology spread constraints for production. -
NetworkPolicy where supported by the cluster networking setup. - HPA
when metrics are available.

Separate environment values:

``` text
helm/
  ecommerce-service/
    Chart.yaml
    templates/
    values.yaml
    values-dev.yaml
    values-staging.yaml
    values-production.yaml
```

Use different replica counts and resource values by environment. Do not
run production-sized replicas in the low-cost lab.

## 2.12 Configure ingress

Install AWS Load Balancer Controller using its official AWS instructions
and the appropriate IAM permissions.

Create an Ingress resource that routes: - `/users` to User Service. -
`/products` to Product Service. - `/orders` to Order Service.

Use: - HTTPS. - ACM certificate. - DNS record if a domain is
available. - Health checks. - Restricted backend access.

**Cost gate:** An ALB incurs charges while provisioned. Create it only
for the ingress milestone and delete it after the test if not needed.

## 2.13 Install Argo CD

Install Argo CD in a dedicated namespace.

Configure: - GitOps repository access. - AppProjects. - Applications. -
Environment-specific values. - Sync policy. - Pruning policy. -
Self-heal behavior. - RBAC. - Secret handling.

Do not expose the Argo CD admin interface publicly without strong
authentication and access restrictions.

## 2.14 Implement GitOps deployment flow

Jenkins must: 1. Build and test the application. 2. Scan the image. 3.
Push an immutable image to ECR. 4. Update the image tag in the GitOps
repository. 5. Create a traceable commit or pull request.

Argo CD must: 1. Detect the GitOps change. 2. Render Helm configuration.
3. Compare desired and live state. 4. Synchronize approved changes. 5.
Report application health and sync status.

For production-like releases, require review/approval of GitOps changes.
Do not allow arbitrary application code to gain unrestricted deployment
rights.

## 2.15 Implement rollback

Document two separate rollback mechanisms:

**Kubernetes rollout rollback** - Inspect Deployment rollout history. -
Roll back to a prior ReplicaSet when appropriate.

**GitOps rollback** - Revert the GitOps commit to the previous
known-good image tag. - Allow Argo CD to reconcile the desired state. -
Verify application health and version.

Argo CD self-healing corrects drift; it does not automatically determine
that a release is defective. Add progressive delivery and automated
analysis later.

**Part 2 acceptance criteria** - Terraform can create and destroy the
lab infrastructure. - State is remote, encrypted, versioned, and
locked. - EKS nodes become Ready. - Images are published to ECR with
immutable tags. - Jenkins CI passes tests and security gates. - Helm
deploys the services. - Argo CD synchronizes the GitOps repository. - A
controlled rollback is demonstrated. - No secrets are committed or
embedded in images.

------------------------------------------------------------------------

# PART 3 --- DevSecOps, observability, production engineering, troubleshooting and cleanup

**Outcome:** Demonstrate operational maturity: security controls,
metrics, logs, alerts, incident response, recovery, scaling, and cost
discipline.

## 3.1 Add code quality and security scanning

### SonarQube

-   Run SonarQube only when needed to reduce idle compute.
-   Connect Jenkins using a dedicated token stored in Jenkins
    Credentials.
-   Publish analysis results.
-   Configure a quality gate.
-   Fail the pipeline when the quality gate fails.

### Trivy

Scan: - Source repository and dependencies. - Docker images. -
Kubernetes manifests. - Terraform configuration.

Set a policy for blocking critical/high vulnerabilities, with documented
exceptions and expiry dates. Do not simply suppress findings to make the
pipeline green.

### Checkov

-   Scan Terraform before apply.
-   Review security findings.
-   Fix public access, weak encryption, excessive permissions, and
    unsafe network rules.
-   Keep policy exceptions documented.

### SBOM and image signing

-   Generate an SBOM for each release image using Syft.
-   Sign release images using Cosign.
-   Verify signatures before deployment where the chosen
    admission/policy design supports it.
-   Preserve build provenance and commit-to-image traceability.

## 3.2 Secure Kubernetes workloads

For each workload: - Run as non-root. - Set
`allowPrivilegeEscalation: false`. - Drop Linux capabilities not
needed. - Use read-only root filesystem where practical. - Set resource
requests and limits. - Use dedicated ServiceAccounts. - Avoid mounting
the Kubernetes API token unless needed. - Use RBAC least privilege. -
Use NetworkPolicies and verify that the cluster network implementation
enforces them. - Reference secrets from a secure secret integration. -
Avoid plaintext secrets in Git and Helm values.

Use AWS Secrets Manager with an appropriate EKS integration when
implementing managed secrets. Do not assume Kubernetes Secret objects
are automatically safe simply because they are base64 encoded.

## 3.3 Add application observability

Instrument Node.js services using OpenTelemetry: - HTTP request count. -
Request duration histogram. - Error count. - Dependency/database
latency. - Trace IDs. - Service name and version. - Runtime/process
metrics.

Use Prometheus for metrics, Grafana for dashboards, Loki for logs, and
Alertmanager for alert routing.

Keep labels low-cardinality. Do not use user IDs, order IDs, raw URLs,
or arbitrary request values as Prometheus labels.

## 3.4 Deploy monitoring components

Install only the components required for the current exercise: -
Prometheus. - Grafana. - kube-state-metrics. - Node exporter. - Loki. -
Promtail or a supported log collector. - Alertmanager.

For a small single-node lab, use reduced retention and resource limits.
Monitoring stacks can consume substantial memory and disk. Do not run
every observability component on a tiny EKS worker if it causes
application instability.

Create dashboards:

1.  EKS cluster health.
2.  Kubernetes node capacity.
3.  Pod restarts and readiness.
4.  Application request rate.
5.  HTTP 4xx/5xx rate.
6.  P50/P95/P99 latency.
7.  Database health and connection pool.
8.  Jenkins build duration and failure rate.
9.  Deployment status.
10. AWS cost and resource usage (using Billing/Cost Explorer data
    separately where required).

## 3.5 Define SLI and SLO targets

Use measurable targets as learning objectives, not as claims of real
production service levels.

Example: - Availability objective: 99.9%. - P95 API latency target:
below 500 ms for the test workload. - Error-rate target: below 1% during
normal load. - Deployment success objective: at least 95% of planned
releases. - Recovery objective: document and measure MTTR during
exercises.

Define how each metric is calculated and over what time window. Avoid
claiming a 99.9% SLO based on a short demo.

## 3.6 Configure alert rules

Create alerts for: - Pod crash/restart increase. - Deployment
unavailable. - Node not Ready. - CPU saturation. - Memory pressure. -
Disk space low. - HTTP 5xx spike. - P95 latency regression. - Database
connection failures. - Jenkins pipeline failure. - Argo CD application
OutOfSync or Degraded. - Certificate nearing expiry.

Each alert must include: - Severity. - Description. - Dashboard/runbook
link. - Expected first response. - Escalation or notification
destination.

Test alerts by deliberately creating a controlled failure.

## 3.7 Run production troubleshooting exercises

For each scenario, follow the same incident workflow:

1.  Detect the symptom.
2.  Assess user/business impact.
3.  Check dashboards and alerts.
4.  Inspect application and platform logs.
5.  Form a hypothesis.
6.  Run a safe diagnostic command.
7.  Mitigate or roll back.
8.  Verify recovery.
9.  Record root cause.
10. Add a preventive action.

### Scenario A --- CrashLoopBackOff

Commands:

``` bash
kubectl get pods -A
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Investigate: - Application startup error. - Missing environment
variable. - Invalid secret reference. - Failed database connection. -
Incorrect command or image. - Liveness probe too aggressive.

### Scenario B --- ImagePullBackOff

Investigate: - Image name and immutable tag. - ECR repository
existence. - Node IAM permissions. - Image architecture. - Registry
connectivity. - Pull events.

### Scenario C --- OOMKilled

Investigate: - Container memory limit. - Node memory pressure. - Memory
leak. - Request/limit mismatch. - Heap configuration. - Traffic pattern.

### Scenario D --- Bad release

-   Identify release commit and image digest.
-   Check health and error-rate changes.
-   Revert the GitOps commit.
-   Confirm Argo CD synchronization.
-   Confirm previous version is healthy.
-   Record the failed release and prevention.

### Scenario E --- Node failure

-   Inspect node conditions.
-   Check pod scheduling.
-   Review PodDisruptionBudget.
-   Check replica distribution.
-   Confirm capacity and autoscaling behavior.
-   Understand why a one-node lab cannot demonstrate true node-level
    high availability.

### Scenario F --- Database outage

-   Inspect connection errors.
-   Check database health.
-   Check DNS and network policy.
-   Check credentials and rotation.
-   Inspect connection pool exhaustion.
-   Validate retry/backoff and idempotency.

### Scenario G --- GitOps drift

-   Manually change a non-critical lab resource.
-   Observe Argo CD drift detection.
-   Confirm self-heal behavior if enabled.
-   Restore the Git-declared state.
-   Document why Git is the source of truth.

## 3.8 Load testing and scaling

Use a containerized load-testing tool such as k6.

Test: - Normal traffic. - Gradual ramp-up. - Short burst. - Sustained
load. - Error handling under dependency failure.

Measure: - Requests per second. - P95/P99 latency. - HTTP error rate. -
CPU/memory. - Pod replica count. - Database connection usage.

Then: 1. Configure Metrics Server. 2. Configure HPA. 3. Define
CPU/memory requests. 4. Generate controlled load. 5. Observe scaling. 6.
Observe scale-down behavior. 7. Record limits and bottlenecks.

Do not run aggressive load tests against an unbudgeted public endpoint.

## 3.9 Blue-green or canary deployment

After standard rolling deployments work: - Install Argo Rollouts if
compatible with the selected ingress/routing design. - Implement canary
or blue-green release. - Define analysis metrics. - Compare candidate
release against stable release. - Abort a rollout when health metrics
fail. - Demonstrate manual promotion and rollback.

This is an advanced extension. Complete and document normal GitOps
deployment first.

## 3.10 Backup and recovery

Document: - PostgreSQL backup method. - Restore procedure. - Terraform
state recovery using S3 versioning. - GitOps repository recovery. - ECR
image retention. - Secrets recovery and rotation. - Recovery validation.

Perform at least one restore test. A backup that has never been restored
is not a verified recovery plan.

## 3.11 Production documentation

Create these documents:

``` text
docs/
├── architecture/
│   ├── system-architecture.md
│   ├── aws-network-architecture.md
│   ├── ci-cd-architecture.md
│   └── security-architecture.md
├── runbooks/
│   ├── deployment.md
│   ├── rollback.md
│   ├── crashloopbackoff.md
│   ├── imagepullbackoff.md
│   ├── database-outage.md
│   └── cluster-recovery.md
├── incidents/
│   ├── incident-001.md
│   ├── incident-002.md
│   └── incident-003.md
├── operations/
│   ├── cost-management.md
│   ├── backup-restore.md
│   └── disaster-recovery.md
└── evidence/
    ├── pipeline-results/
    ├── scan-reports/
    └── dashboard-screenshots/
```

Each incident report should contain: - Summary. - Timeline. - Impact. -
Detection. - Root cause. - Resolution. - Verification. - Preventive
action. - Follow-up owner/status.

Do not include credentials, personal information, or public account
identifiers in screenshots.

## 3.12 Cost-control and teardown procedure

This is mandatory, not optional.

After every AWS exercise:

1.  Stop test traffic.
2.  Delete temporary Ingress resources.
3.  Delete ALBs created by the AWS Load Balancer Controller by deleting
    the owning Kubernetes resources first.
4.  Remove temporary application resources.
5.  Delete EKS node groups.
6.  Delete the EKS cluster.
7.  Check for leftover ENIs.
8.  Check for unattached EBS volumes and snapshots.
9.  Check Elastic IPs and public IPv4 addresses.
10. Check NAT Gateways.
11. Check load balancers.
12. Check CloudWatch log groups and retention.
13. Check ECR storage and old images.
14. Check S3 state bucket and keep it unless the project is permanently
    retired.
15. Check Cost Explorer after resource deletion.

Do not delete the Terraform state bucket while the project still needs
its state. Do not manually delete Terraform-managed resources and then
assume state is clean. Prefer `terraform destroy` for resources managed
by that state, after reviewing the plan.

Example cleanup workflow:

``` bash
terraform plan -destroy
terraform destroy
```

If Kubernetes controllers created AWS resources, remove the relevant
Kubernetes resources and wait for AWS resources to be deleted before
destroying the VPC. Follow the dependency order and verify in the AWS
Console.

Keep a cost ledger:

  Exercise                Start time   End time   Resources   Actual cost
  ----------------------- ------------ ---------- ----------- -------------
  EKS integration 1                                           
  Ingress test                                                
  Autoscaling test                                            
  Production simulation                                       

**Part 3 acceptance criteria** - Security scans run in CI. - Image SBOM
and signature are produced. - Kubernetes workloads follow
least-privilege and container hardening standards. - Dashboards show
application and cluster health. - Alerts are tested. - At least five
incident exercises are documented. - A rollback is demonstrated. - A
database restore is tested. - AWS resources are cleaned up and billing
checked.

------------------------------------------------------------------------

# Final project completion checklist

## Application

-   [ ] Six service/workload components implemented.
-   [ ] API integration tests pass.
-   [ ] Database migrations documented.
-   [ ] Health and readiness endpoints implemented.
-   [ ] Structured logs and trace IDs implemented.

## Docker

-   [ ] Multi-stage builds.
-   [ ] Non-root containers.
-   [ ] Docker Compose integration.
-   [ ] Image size reviewed.
-   [ ] No secrets in images.

## CI/CD

-   [ ] GitHub branch protection.
-   [ ] Jenkins pipeline as code.
-   [ ] Automated tests and quality gates.
-   [ ] Security scans.
-   [ ] ECR image publishing.
-   [ ] GitOps update.
-   [ ] Argo CD synchronization.
-   [ ] Rollback demonstrated.

## AWS and Terraform

-   [ ] Billing controls configured.
-   [ ] Remote state and locking configured.
-   [ ] VPC and subnet modules.
-   [ ] IAM least privilege.
-   [ ] ECR repositories.
-   [ ] EKS lab environment.
-   [ ] Infrastructure teardown tested.

## Kubernetes

-   [ ] Deployments and Services.
-   [ ] Helm charts.
-   [ ] Ingress and HTTPS.
-   [ ] Probes and resource requests/limits.
-   [ ] HPA.
-   [ ] RBAC and NetworkPolicies.
-   [ ] Pod disruption and topology strategy documented.

## Observability and operations

-   [ ] Prometheus.
-   [ ] Grafana dashboards.
-   [ ] Loki logs.
-   [ ] Alertmanager.
-   [ ] SLI/SLO definitions.
-   [ ] Incident reports.
-   [ ] Backup and restore test.
-   [ ] Cost ledger and cleanup evidence.

------------------------------------------------------------------------

# Recommended execution order

Do not attempt to build everything at once.

  -----------------------------------------------------------------------
  Stage                   Work                    Exit condition
  ----------------------- ----------------------- -----------------------
  1                       AWS billing and remote  Secure remote
                          Docker host             environment ready

  2                       Node.js services        API flows and tests
                                                  work

  3                       Docker Compose          Entire application runs
                                                  in containers

  4                       Local CI                Jenkins builds and
                                                  tests services

  5                       Terraform               AWS resources can be
                                                  planned and destroyed

  6                       ECR and EKS             Image can run on EKS

  7                       Helm                    Repeatable Kubernetes
                                                  deployments

  8                       Argo CD                 GitOps deployment works

  9                       DevSecOps               Security gates and SBOM
                                                  work

  10                      Observability           Dashboards and alerts
                                                  work

  11                      Incident exercises      Troubleshooting
                                                  evidence exists

  12                      Teardown and portfolio  Costs checked and
                                                  documentation complete
  -----------------------------------------------------------------------

## Definition of done

The project is complete only when you can demonstrate this entire flow:

**GitHub pull request → Jenkins CI → automated tests → security gates →
Docker image → ECR → GitOps commit → Argo CD → EKS → application health
→ monitoring → incident detection → rollback/recovery.**

You must also be able to explain: - Why each component exists. - What
fails if it is unavailable. - How it authenticates. - How it is
monitored. - How it is recovered. - What it costs. - How it is safely
removed.

------------------------------------------------------------------------

## Official documentation

Use official documentation as the source of truth because CLI flags,
provider versions, Kubernetes compatibility, and AWS pricing change.

-   AWS Free Tier: https://aws.amazon.com/free/
-   AWS EKS: https://docs.aws.amazon.com/eks/
-   AWS EKS pricing: https://aws.amazon.com/eks/pricing/
-   AWS VPC: https://docs.aws.amazon.com/vpc/
-   AWS ECR: https://docs.aws.amazon.com/ecr/
-   AWS IAM: https://docs.aws.amazon.com/iam/
-   Terraform: https://developer.hashicorp.com/terraform/docs
-   Terraform S3 backend:
    https://developer.hashicorp.com/terraform/language/backend/s3
-   Docker Engine: https://docs.docker.com/engine/
-   Docker Compose: https://docs.docker.com/compose/
-   Jenkins: https://www.jenkins.io/doc/
-   Kubernetes: https://kubernetes.io/docs/
-   Helm: https://helm.sh/docs/
-   Argo CD: https://argo-cd.readthedocs.io/
-   Prometheus: https://prometheus.io/docs/
-   Grafana: https://grafana.com/docs/
-   Loki: https://grafana.com/docs/loki/
-   Trivy: https://trivy.dev/
-   Checkov: https://www.checkov.io/
-   OpenTelemetry: https://opentelemetry.io/docs/

------------------------------------------------------------------------

**Project principle:** Build it, test it, break it, recover it, document
it, and destroy temporary infrastructure when finished. That is the
engineering discipline this project is designed to teach.
