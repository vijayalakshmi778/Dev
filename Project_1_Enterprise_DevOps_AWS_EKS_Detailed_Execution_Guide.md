# Project 1 --- Enterprise DevOps Platform on AWS EKS

## Practical, click-by-click and command-by-command implementation guide

**This is the execution manual, not just an architecture description.**\
Follow the steps in order. Each step tells you **where to work**, **what
to create**, **what to type**, **what result to expect**, and **when to
stop and verify**.

------------------------------------------------------------------------

# Read this first

## What we are building

A realistic delivery platform for a small e-commerce application made of
Node.js services:

-   API Gateway
-   User Service
-   Product Service
-   Order Service
-   Payment Worker (simulated; no real payments)
-   Notification Worker
-   PostgreSQL database

The delivery platform will use:

-   GitHub for source control
-   Docker and Docker Compose for application containers
-   Jenkins for Continuous Integration (CI)
-   Terraform for AWS infrastructure
-   Amazon ECR for container images
-   Amazon EKS and Kubernetes for deployment
-   Helm for Kubernetes packaging
-   Argo CD for GitOps delivery
-   SonarQube, Trivy, Checkov, Syft and Cosign for security
-   Prometheus, Grafana, Loki and Alertmanager for monitoring and
    alerting

## Important: where each activity happens

You said you do not want to install DevOps tools on your laptop. We will
keep the tools off your laptop.

  -----------------------------------------------------------------------
  Place                               What you do there
  ----------------------------------- -----------------------------------
  **Your laptop browser**             AWS Console, GitHub website,
                                      documentation, and opening the
                                      remote development session

  **Remote Linux EC2 development      Docker Engine, project folders,
  host**                              source code, Docker Compose,
                                      Jenkins, Terraform/kubectl/Helm
                                      containers, tests and scans

  **AWS Console**                     Billing checks, EC2 host creation,
                                      IAM, ECR, EKS and cost review

  **GitHub website**                  Create repositories, configure
                                      branch protection, review pull
                                      requests

  **Remote terminal**                 Run the commands shown in this
                                      guide. Unless a step explicitly
                                      says AWS Console or GitHub website,
                                      assume the command runs in this
                                      terminal.
  -----------------------------------------------------------------------

**Do not run the Linux commands in Windows PowerShell on your laptop.**
Run them in the terminal connected to the remote Linux EC2 host.

## Cost warning --- read before creating AWS resources

Your USD 200 credits are not a guaranteed spending cap. Budget alerts
notify you; they do not automatically stop resources. EKS, EC2, EBS,
public IPv4 addresses, load balancers, NAT Gateways, logs and data
transfer can all cost money.

For that reason:

1.  We first build and test the application on the remote development
    host.
2.  We practise Kubernetes locally in the cloud using `kind` (a
    Kubernetes cluster running in Docker).
3.  We create EKS only for a planned integration exercise.
4.  We delete EKS and any load balancer after the exercise.
5.  We check Billing and Cost Explorer after every AWS stage.

Do not create an EKS cluster until the EKS cost gate in Part 2.

------------------------------------------------------------------------

# Part 0 --- Preparation and workspace

## Step 0.1 --- Check your AWS account and credits

**Where:** Laptop browser → AWS Console.

1.  Sign in to the AWS account.
2.  In the Console search bar, search for **Billing and Cost
    Management** and open it.
3.  Open **Credits** (the exact menu placement may vary).
4.  Write down the remaining credit balance and expiry date.
5.  Open **Bills** and inspect whether there is already any charge.
6.  Open **Cost Explorer** and inspect current month-to-date usage.
7.  Open **Budgets** and create a monthly cost budget appropriate to
    your remaining credits.
8.  Add email alerts at 25%, 50%, 75% and 90% of that budget.
9.  Confirm that billing alerts are enabled.

**Record these values in a private note (not in GitHub):**

``` text
AWS account plan:
AWS region:
Remaining credits:
Credit expiry:
Budget alert email:
```

**Expected result:** You know your plan type, credit balance and expiry
date, and you have billing alerts.

**Stop here if:** You cannot see the credit balance, the account has an
unpaid bill, or you do not understand the account plan. Resolve that
before creating infrastructure.

## Step 0.2 --- Choose one AWS region

**Where:** Laptop browser → AWS Console.

1.  Open the region selector in the top-right of the AWS Console.
2.  Compare `ap-south-1` (Mumbai) and `ap-southeast-1` (Singapore).
3.  Choose one region for the entire lab.
4.  Use the same region in every AWS command and Terraform environment.

For the examples below, replace `<AWS_REGION>` with your chosen region.
Do not type the angle brackets.

Example:

``` text
AWS_REGION=ap-south-1
```

**Expected result:** One region is selected and recorded. Do not create
resources in multiple regions accidentally.

## Step 0.3 --- Create the remote Linux development host

**Where:** Laptop browser → AWS Console → EC2.

1.  Search for **EC2** and open the EC2 console.
2.  Confirm the selected region is the region from Step 0.2.
3.  Choose **Launch instance**.
4.  Name it `enterprise-devops-lab`.
5.  Choose a current Ubuntu LTS or Amazon Linux image.
6.  Choose a small instance type that is available and whose current
    price you have checked.
7.  Create or select a key pair if your chosen access method requires
    one. Store the private key securely; never upload it to GitHub.
8.  Under Network settings, create or select a security group.
9.  Allow SSH (TCP 22) only from **your current public IP** if using
    SSH. Do not use `0.0.0.0/0`.
10. Do not add inbound rules for Jenkins, Docker, Grafana, SonarQube or
    code-server.
11. Review the storage size and price.
12. Launch the instance.
13. Wait until Instance state is **Running** and both status checks
    pass.

**Expected result:** One small Linux EC2 instance is running.

**Cost action:** Stop it when you finish a session. Stopping does not
necessarily remove storage or public IPv4 charges. Terminate it when you
no longer need the host and have backed up your work.

## Step 0.4 --- Connect to the remote host

**Where:** Laptop browser → EC2 console.

1.  Select `enterprise-devops-lab`.
2.  Choose **Connect**.
3.  If available, use **EC2 Instance Connect** in the browser. Otherwise
    use your secured SSH method.
4.  Open the terminal session.
5.  Confirm you are on Linux:

``` bash
whoami
uname -a
pwd
```

**Expected result:** A Linux username, Linux kernel details and a
home-directory path are displayed.

From now on, commands in this guide run in this remote terminal unless
the guide explicitly says otherwise.

## Step 0.5 --- Install Docker Engine on the remote host only

**Where:** Remote Linux terminal.

Docker Engine is installed on the EC2 host, not on your laptop. Use the
official installation instructions for the Linux distribution you
selected:

https://docs.docker.com/engine/install/

Follow the instructions for that exact distribution. Do not mix Ubuntu
commands with Amazon Linux commands.

After installation, verify:

``` bash
docker --version
docker compose version
sudo systemctl status docker
```

If the service is not running, start it using the service command
documented for your distribution, then repeat the checks.

For a dedicated disposable learning host, you may configure your user to
run Docker commands without `sudo` using Docker's official post-install
instructions. **Warning:** membership in the `docker` group effectively
grants root-level control of that host. Do this only on this dedicated
lab machine.

Verify:

``` bash
docker run --rm hello-world
```

**Expected result:** Docker downloads and runs the test image and prints
a success message.

**If it fails:** Check `sudo systemctl status docker`, the installation
instructions for your Linux distribution, and the exact error message.
Do not proceed until the test works.

## Step 0.6 --- Create the project workspace

**Where:** Remote Linux terminal.

Run:

``` bash
mkdir -p ~/enterprise-devops/{app,infra,gitops,observability,docs,scripts}
cd ~/enterprise-devops
pwd
find . -maxdepth 1 -type d | sort
```

**Expected result:** You see the `app`, `infra`, `gitops`,
`observability`, `docs` and `scripts` directories beneath your project
folder.

This folder is the main working directory for the lab.

## Step 0.7 --- Decide how command-line tools will run

**Where:** Remote Linux terminal.

We will run command-line tools in containers where practical. This
avoids installing Node.js, Terraform, AWS CLI, kubectl, Helm, Trivy and
similar tools on your laptop.

Create a small helper directory:

``` bash
mkdir -p ~/enterprise-devops/tooling
cd ~/enterprise-devops/tooling
```

A tool container may need access to the current project folder. The
general pattern is:

``` bash
docker run --rm -it -v "$PWD":/work -w /work <tool-image> <command>
```

This is a pattern, not a command to run with the literal `<tool-image>`
placeholder. Each later step gives the specific image and command.

**Important:** Docker commands are sent to the Docker Engine on the
remote host. Never expose the Docker daemon TCP port to the internet.

------------------------------------------------------------------------

# Part 1 --- Build and test the application with Docker

**Part 1 finish line:** All application services run together with
Docker Compose, their tests pass, and no application toolchain is
installed on your laptop.

## Step 1.1 --- Create GitHub repositories

**Where:** Laptop browser → https://github.com

Create these repositories (one at a time):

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

For each repository:

1.  Sign in to GitHub.
2.  Click the **+** menu → **New repository**.
3.  Enter the repository name exactly as shown.
4.  Choose Private while learning unless you intentionally want the code
    public.
5.  Add a README.
6.  Create the repository.
7.  Open **Settings → Branches** and configure protection/rules for
    `main` where your GitHub plan supports it.
8.  Require pull requests and CI checks before merging when those
    options are available.

**Security:** Never commit `.env`, passwords, tokens, private keys, AWS
credentials, Terraform state or kubeconfig files.

## Step 1.2 --- Connect the remote host to GitHub

**Where:** Remote Linux terminal.

Check whether Git is available:

``` bash
git --version
```

If it is missing, install Git using the package manager for your remote
Linux distribution. This installation is on the EC2 host, not the
laptop.

Set your Git identity:

``` bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_GITHUB_EMAIL"
```

Use GitHub's documented authentication method (SSH key or GitHub CLI
authentication). Do not paste a password or personal access token into a
command that may be saved in shell history.

Test access by cloning one repository. Replace the URL with the clone
URL shown on your GitHub repository page:

``` bash
cd ~/enterprise-devops/app
git clone <YOUR_REPOSITORY_CLONE_URL>
```

**Expected result:** A repository folder appears and `git status` works
inside it.

## Step 1.3 --- Create the first Node.js service

We start with `user-service`. The same pattern will be repeated for the
other services.

**Where:** Remote Linux terminal, inside the cloned
`ecommerce-user-service` repository.

Create the initial structure:

``` bash
cd ~/enterprise-devops/app/ecommerce-user-service
mkdir -p src tests
```

Create `package.json`:

``` json
{
  "name": "ecommerce-user-service",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Create `src/server.js`:

``` javascript
const express = require("express");

const app = express();
app.use(express.json());

app.get("/health/live", (_req, res) => {
  res.status(200).json({ status: "alive" });
});

app.get("/health/ready", (_req, res) => {
  res.status(200).json({ status: "ready" });
});

app.get("/version", (_req, res) => {
  res.status(200).json({
    service: "user-service",
    version: process.env.APP_VERSION || "local"
  });
});

app.get("/users", (_req, res) => {
  res.status(200).json({ users: [] });
});

const port = Number(process.env.PORT || 3000);
const server = app.listen(port, "0.0.0.0", () => {
  console.log(JSON.stringify({
    level: "info",
    message: "user-service started",
    port
  }));
});

process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
});
```

Create `tests/health.test.js`:

``` javascript
const test = require("node:test");
const assert = require("node:assert");

test("placeholder test runs", () => {
  assert.equal(1 + 1, 2);
});
```

This is the starter service. We will improve its business logic and
tests in later steps.

## Step 1.4 --- Generate the Node.js lockfile and run the service

**Where:** Remote Linux terminal, in the `ecommerce-user-service`
folder.

Run Node.js through a container:

``` bash
docker run --rm -it \
  -v "$PWD":/app \
  -w /app \
  node:22-alpine \
  sh -lc "npm install"
```

This creates `package-lock.json` in the repository. The exact supported
Node.js LTS image should be checked when you begin; use the same major
version in development and CI.

Run the tests:

``` bash
docker run --rm -it \
  -v "$PWD":/app \
  -w /app \
  node:22-alpine \
  sh -lc "npm ci && npm test"
```

**Expected result:** The test runner reports one passing test.

Start the service temporarily:

``` bash
docker run --rm -d \
  --name user-service-test \
  -p 3001:3000 \
  -v "$PWD":/app \
  -w /app \
  node:22-alpine \
  sh -lc "npm ci && npm start"
```

Test it from the remote host:

``` bash
curl http://localhost:3001/health/live
curl http://localhost:3001/version
```

**Expected result:** JSON responses show `alive` and the service
name/version.

Stop the temporary container:

``` bash
docker rm -f user-service-test
```

If a command fails, copy the complete error output and resolve it before
continuing.

## Step 1.5 --- Add a Dockerfile

**Where:** Remote Linux terminal, in the `ecommerce-user-service`
repository.

Create a file named `Dockerfile`:

``` dockerfile
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY src ./src
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

Create `.dockerignore`:

``` text
node_modules
.git
.env
*.log
coverage
```

Build the image:

``` bash
docker build -t user-service:dev .
```

Run it:

``` bash
docker run --rm -d --name user-service -p 3001:3000 user-service:dev
curl http://localhost:3001/health/ready
docker logs user-service
docker rm -f user-service
```

**Expected result:** The image builds, the readiness endpoint responds,
and the container logs show the service startup message.

## Step 1.6 --- Commit the first service

**Where:** Remote Linux terminal, in the repository.

Run:

``` bash
git status
git add package.json package-lock.json src tests Dockerfile .dockerignore
git commit -m "Build initial user service with health endpoints"
git push -u origin main
```

If your repository uses a different default branch, use that branch
name. Confirm the files appear on the GitHub website.

## Step 1.7 --- Repeat the service pattern

Create the following repositories and services using the same structure,
Dockerfile pattern, health endpoints, tests and Git workflow.

  -----------------------------------------------------------------------
  Service                             First endpoints / behaviour
  ----------------------------------- -----------------------------------
  `product-service`                   `GET /products`,
                                      `GET /products/:id`,
                                      `POST /products`

  `order-service`                     `POST /orders`, `GET /orders/:id`,
                                      validate product availability

  `api-gateway`                       Routes requests to user, product
                                      and order services

  `payment-worker`                    Consumes a test payment job and
                                      marks it simulated-success or
                                      simulated-failure

  `notification-worker`               Processes a notification job and
                                      writes a structured log
  -----------------------------------------------------------------------

Do not implement real payment processing. This project is a learning
system.

For each service, complete this checklist before moving on:

-   [ ] `package.json` and `package-lock.json` exist.
-   [ ] `src/server.js` or the worker entry point exists.
-   [ ] Health endpoint works for HTTP services.
-   [ ] At least one meaningful automated test exists.
-   [ ] Dockerfile builds.
-   [ ] Container runs as non-root.
-   [ ] `.dockerignore` exists.
-   [ ] No secret is committed.
-   [ ] Code is pushed to GitHub.

## Step 1.8 --- Add PostgreSQL with Docker Compose

**Where:** Remote Linux terminal, in `~/enterprise-devops/app`.

Create a separate integration repository or folder called
`ecommerce-local-stack`. It will hold the Compose file that starts the
services together.

Create `compose.yaml` with these initial services:

``` yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-this-local-password
      POSTGRES_DB: ecommerce
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d ecommerce"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  postgres_data:
```

For the local exercise, the password is a placeholder. Replace it with a
local-only value and keep any `.env` file out of Git. Do not reuse this
password in AWS or production.

Start PostgreSQL:

``` bash
docker compose up -d
docker compose ps
docker compose logs postgres
```

Check readiness:

``` bash
docker compose exec postgres pg_isready -U appuser -d ecommerce
```

**Expected result:** PostgreSQL reports that it is accepting
connections.

## Step 1.9 --- Add application services to Compose

**Where:** Remote Linux terminal, in `ecommerce-local-stack`.

Add each service to `compose.yaml`. Use `build` paths that point to the
service source folders, and connect them to the same Compose network.
Set each service's database connection using environment variables. Do
not publish every service port to the host; expose only the gateway and
database port if needed for debugging.

Then run:

``` bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f
```

Open a second remote terminal session to run tests while logs are
streaming.

**Expected result:** All containers show `Up` or `running`; health
checks pass; the gateway can reach its backend services by Compose
service name.

Stop the log stream with `Ctrl+C` (this stops viewing logs, not the
containers).

Stop the stack:

``` bash
docker compose down
```

Keep the database volume. Only delete it when you intentionally want to
reset local database data:

``` bash
docker compose down -v
```

## Step 1.10 --- Add real tests and quality checks

**Where:** Each service repository, remote terminal.

Add tests for:

1.  Successful request.
2.  Invalid request body.
3.  Missing required fields.
4.  Not-found response.
5.  Database unavailable.
6.  Duplicate order request (idempotency).
7.  Service dependency timeout.

Add ESLint and a test coverage report. Use `npm ci` in automated builds
so the lockfile controls dependency versions.

**Expected result:** A failing test causes the test command to exit
non-zero. A passing test suite exits successfully.

## Part 1 completion gate

Do not start Part 2 until:

-   [ ] Every service runs in a container.
-   [ ] Docker Compose starts the complete local stack.
-   [ ] Gateway-to-service calls work.
-   [ ] PostgreSQL health check passes.
-   [ ] Tests pass.
-   [ ] Images use non-root users.
-   [ ] Source is pushed to GitHub.
-   [ ] No secrets are in Git history.
-   [ ] You can stop and restart the stack successfully.

------------------------------------------------------------------------

# Part 2 --- Terraform, AWS ECR/EKS, Jenkins and Argo CD

**Part 2 finish line:** A tested image is built by Jenkins, stored in
ECR, and deployed to Kubernetes through a GitOps change reconciled by
Argo CD.

## Step 2.1 --- Install Terraform as a container command

**Where:** Remote Linux terminal.

Check the current official Terraform Docker image and version. Use a
pinned version rather than `latest`.

The command pattern is:

``` bash
docker run --rm -it \
  -v "$PWD":/work \
  -w /work \
  hashicorp/terraform:<PINNED_VERSION> \
  version
```

Replace `<PINNED_VERSION>` with a real version tag. Do not include the
angle brackets.

**Expected result:** Terraform prints its version. You have not
installed Terraform on your laptop.

## Step 2.2 --- Create the infrastructure repository structure

**Where:** Remote Linux terminal, inside `devops-infrastructure`.

Create:

``` text
terraform/
  bootstrap/
  modules/
    networking/
    iam/
    ecr/
    eks/
  environments/
    dev/
    staging/
    production/
jenkins/
scripts/
security/
README.md
```

Use one Terraform module per reusable infrastructure responsibility.
Each module should contain `main.tf`, `variables.tf`, `outputs.tf`,
`versions.tf` and a README.

## Step 2.3 --- Bootstrap remote Terraform state

**Where:** AWS Console first, then remote terminal.

Terraform's state bucket must exist before the main Terraform
configuration can use it.

**AWS Console:**

1.  Open S3 in the selected region.
2.  Choose **Create bucket**.
3.  Enter a globally unique bucket name, for example
    `yourname-enterprise-devops-tfstate-unique`.
4.  Keep **Block all public access** enabled.
5.  Enable bucket versioning.
6.  Enable default encryption.
7.  Create the bucket.
8.  Do not add a public bucket policy.

**Remote terminal:**

Create the bootstrap Terraform configuration or use the AWS Console for
this one-time bucket. Record the bucket name in a private note.

Configure the main Terraform S3 backend with the bucket, key, region,
encryption and native S3 lockfile support:

``` hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE_WITH_YOUR_BUCKET"
    key          = "enterprise-devops/dev/terraform.tfstate"
    region       = "REPLACE_WITH_YOUR_REGION"
    encrypt      = true
    use_lockfile = true
  }
}
```

Replace the example values. Never commit state files or credentials.

## Step 2.4 --- Create and validate the first Terraform environment

**Where:** Remote terminal,
`devops-infrastructure/terraform/environments/dev`.

Create `versions.tf` and pin the Terraform and AWS provider versions you
have checked against current official documentation.

Create a minimal `main.tf`, `variables.tf` and `outputs.tf`. Start with
harmless data lookups or a small tagged resource only after reviewing
its price.

Run these commands in this order:

``` bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan
```

Read the entire plan. Confirm the region, resource types, names and
estimated cost. Only then apply:

``` bash
terraform apply
```

Do not use `-auto-approve` while learning.

**Expected result:** Terraform validates and produces a plan you
understand. You can explain every resource before applying it.

## Step 2.5 --- Build the VPC module

**Where:** Remote terminal, `terraform/modules/networking`.

Create a reusable VPC module with variables for:

-   VPC CIDR
-   Availability Zones
-   Public subnet CIDRs
-   Private subnet CIDRs
-   Project/environment tags

Target architecture:

``` text
VPC 10.0.0.0/16
  Public subnet A  10.0.1.0/24
  Public subnet B  10.0.2.0/24
  Private subnet A 10.0.11.0/24
  Private subnet B 10.0.12.0/24
```

Create an Internet Gateway and route tables. For the full production
target, private subnets need a secure egress design (NAT Gateway or VPC
endpoints). NAT Gateways cost money; do not create one in the budget lab
without checking the price.

Run `terraform fmt`, `terraform validate` and `terraform plan` after
writing the module. Inspect the plan before applying.

## Step 2.6 --- Create IAM roles with least privilege

**Where:** AWS Console for reviewing IAM; Terraform repository for
defining roles.

Create separate roles for:

-   Terraform provisioning
-   Jenkins image publishing
-   EKS control plane
-   EKS worker nodes
-   AWS Load Balancer Controller
-   Application workloads that need AWS access

Do not use the AWS root user for daily work. Do not place long-lived AWS
keys in source code, Docker images, Jenkinsfiles or Kubernetes
manifests.

Jenkins should receive only the ECR permissions required to push to the
project repositories. It should not have administrator access to the AWS
account.

## Step 2.7 --- Create ECR repositories

**Where:** AWS Console or Terraform, selected region.

Create one ECR repository per service, or document and consistently use
a shared repository strategy.

Configure image scanning, encryption, lifecycle rules and immutable
release tags where supported by your design.

Use tags tied to source commits, for example:

``` text
user-service:git-a1b2c3d
order-service:git-d4e5f6a
```

Do not deploy the mutable `latest` tag.

## Step 2.8 --- EKS cost and account-plan gate

**Where:** AWS Console → Billing, EKS pricing page and Service Quotas.

Before creating EKS:

1.  Confirm the account plan permits EKS.
2.  Check the current EKS cluster hourly fee.
3.  Estimate worker EC2, EBS, public IPv4, load balancer, data transfer
    and logging costs.
4.  Check available service quotas.
5.  Confirm the desired EC2 type is available in the selected
    Availability Zones.
6.  Check remaining credits and expiry.
7.  Decide the exact date/time window for the EKS exercise.
8.  Put a reminder in your calendar to delete the cluster and related
    resources.

**Do not proceed if you cannot estimate the cost or if the account plan
does not allow the service.** Continue learning Kubernetes with `kind`
on the remote Docker host instead.

## Step 2.9 --- Create the EKS cluster

**Where:** Terraform repository, remote terminal.

Only after Step 2.8 is approved, configure the EKS module and a small
managed node group. Keep Jenkins and heavy scanning tools on the remote
development host rather than on the EKS worker nodes.

Use current EKS documentation to choose a supported Kubernetes version
and compatible add-on versions.

Review the Terraform plan carefully. Apply only the resources required
for the exercise.

After creation, configure access from the remote host using a supported
AWS CLI container and your approved AWS authentication method:

``` bash
aws eks update-kubeconfig --region <AWS_REGION> --name <CLUSTER_NAME>
kubectl get nodes
kubectl get namespaces
```

Replace the placeholders. The AWS CLI and kubectl commands must run in
the remote terminal/container environment with valid AWS credentials.

**Expected result:** The node status becomes `Ready`; system pods are
healthy.

If nodes do not become Ready, inspect the EKS console, node-group
health, IAM permissions, subnet routes, security groups and Kubernetes
events. Do not continue to deployments until the cluster is healthy.

## Step 2.10 --- Install required cluster add-ons

**Where:** Remote terminal connected to the EKS cluster.

Check compatibility for the selected Kubernetes version before
installing:

-   VPC CNI
-   CoreDNS
-   kube-proxy
-   EBS CSI driver if persistent EBS volumes are required
-   Metrics Server
-   AWS Load Balancer Controller later, at the ingress stage

Verify:

``` bash
kubectl get pods -A
kubectl get nodes
```

**Expected result:** Core system pods are Running and nodes remain
Ready.

## Step 2.11 --- Run Jenkins on the remote development host

**Where:** Remote terminal, `~/enterprise-devops`.

Run Jenkins using the official Jenkins container image and a persistent
Docker volume. Pin a Jenkins LTS image version after checking the
current official image guidance.

Do not publish Jenkins to the public internet. Access it through a
secured tunnel, private network or authenticated browser-based access
method.

The first time Jenkins starts:

1.  Read the initial setup password from the container logs or
    documented Jenkins location.
2.  Open Jenkins through your secured access path.
3.  Complete the setup wizard.
4.  Install only required plugins: Pipeline, Git, Credentials Binding
    and the relevant source-control integration.
5.  Create an administrator account with a strong password.
6.  Configure a dedicated build agent strategy.
7.  Back up Jenkins configuration and credentials securely.

**Security warning:** Mounting `/var/run/docker.sock` into Jenkins gives
Jenkins powerful control over the host. Treat it as a lab-only shortcut
on a disposable host. Prefer isolated ephemeral agents and BuildKit for
a stronger design.

## Step 2.12 --- Connect GitHub to Jenkins

**Where:** GitHub website and Jenkins browser interface.

1.  In Jenkins, create a Multibranch Pipeline or Pipeline job.
2.  Add the GitHub repository URL.
3.  Configure a narrowly scoped GitHub credential or app integration.
4.  Configure branch discovery and pull-request discovery.
5.  Add a `Jenkinsfile` to the service repository.
6.  Configure a webhook if your network/access setup supports it;
    otherwise use polling for the lab.
7.  Trigger a build.

**Expected result:** Jenkins checks out the repository and starts the
pipeline.

## Step 2.13 --- Create the initial Jenkins pipeline

**Where:** Service repository, remote terminal/editor.

Create a `Jenkinsfile` with stages in this order:

1.  Checkout
2.  Dependency install (`npm ci`)
3.  Lint
4.  Unit tests
5.  Coverage
6.  SonarQube analysis (after configured)
7.  Dependency scan
8.  Docker image build
9.  Trivy image scan
10. SBOM generation
11. Image signing (after configured)
12. Push to ECR
13. Publish test and scan reports

Begin with checkout, test and lint only. Run the pipeline and verify it
fails when a test is intentionally broken. Then add the remaining stages
one at a time.

Never expose deployment credentials to untrusted pull-request builds.

## Step 2.14 --- Authenticate Jenkins to ECR

**Where:** AWS IAM and Jenkins credentials configuration.

If Jenkins runs on EC2, prefer a dedicated instance role with restricted
ECR permissions. If it runs outside AWS, use a supported short-lived
federation approach. Avoid long-lived IAM user access keys.

Test the workflow with one service:

1.  Jenkins builds `user-service`.
2.  Jenkins tags it with the Git commit SHA.
3.  Jenkins authenticates to ECR.
4.  Jenkins pushes the image.
5.  You confirm the image appears in the ECR console.

Do not automate every service until this one-service path succeeds.

## Step 2.15 --- Create Helm charts

**Where:** `devops-gitops` repository, remote terminal.

Create a chart for each service or one reusable chart with
service-specific values.

Each workload should define:

-   Deployment
-   Service
-   ConfigMap
-   Secret references (never literal secret values)
-   ServiceAccount
-   Resource requests and limits
-   Startup, readiness and liveness probes
-   Rolling update strategy
-   Non-root security context
-   Environment-specific values

Start with one service (`user-service`). Render and validate the chart
before deploying:

``` bash
helm lint ./path/to/chart
helm template user-service ./path/to/chart -f ./path/to/chart/values-dev.yaml
```

Replace the example path with your actual chart path.

## Step 2.16 --- Deploy one service to Kubernetes

**Where:** Remote terminal connected to the cluster.

Deploy the user service first. Verify:

``` bash
kubectl get deployments -A
kubectl get pods -A
kubectl get services -A
kubectl describe deployment <DEPLOYMENT_NAME> -n <NAMESPACE>
kubectl logs deployment/<DEPLOYMENT_NAME> -n <NAMESPACE>
```

Test the service through an appropriate temporary port-forward or
internal test pod before creating a public load balancer.

**Expected result:** The deployment has the desired number of available
replicas and the readiness probe succeeds.

## Step 2.17 --- Add ingress only when needed

**Where:** AWS IAM, Helm and Kubernetes manifests.

Install AWS Load Balancer Controller using the current official AWS
instructions and the appropriate IAM role.

Create an Ingress that routes:

-   `/users` to User Service
-   `/products` to Product Service
-   `/orders` to Order Service

Use HTTPS and an ACM certificate for a production-like design. An ALB
costs money while provisioned. Create it only for the test and delete it
after the exercise if it is not needed.

## Step 2.18 --- Install Argo CD

**Where:** Remote terminal connected to the cluster.

Install Argo CD in a dedicated namespace using the current official
installation instructions. Keep its UI private; do not expose the admin
interface publicly without strong authentication and access
restrictions.

Configure:

-   GitOps repository access
-   AppProject
-   Application resources
-   Environment-specific Helm values
-   RBAC
-   Secret handling
-   Sync policy

Verify Argo CD can read the GitOps repository and render the Helm chart.

## Step 2.19 --- Connect Jenkins CI to Argo CD GitOps

**Where:** Jenkins pipeline and GitHub GitOps repository.

The release workflow should be:

1.  A developer pushes code or opens a pull request.
2.  Jenkins checks out the code.
3.  Jenkins runs lint and tests.
4.  Jenkins builds an immutable Docker image.
5.  Jenkins scans the image.
6.  Jenkins pushes the image to ECR.
7.  Jenkins opens or updates a pull request in the GitOps repository
    with the new image tag.
8.  A reviewer approves and merges the GitOps change.
9.  Argo CD detects the desired-state change.
10. Argo CD deploys the approved image.
11. The team verifies application health and version.

Do not give arbitrary application code unrestricted production
deployment rights.

## Step 2.20 --- Demonstrate rollback

**Where:** Remote terminal and GitHub website.

Perform a controlled test:

1.  Deploy a known-good image.
2.  Record its image tag and Git commit.
3.  Deploy a second test version.
4.  Confirm the new version is running.
5.  Revert the GitOps commit to the known-good image tag.
6.  Wait for Argo CD to reconcile.
7.  Confirm the old version is running and healthy.
8.  Record the steps and result in `docs/rollback-runbook.md`.

**Part 2 completion gate:**

-   [ ] Terraform state is remote and protected.
-   [ ] Infrastructure plans are reviewed before apply.
-   [ ] ECR receives immutable images.
-   [ ] Jenkins tests and builds the image.
-   [ ] EKS nodes are Ready.
-   [ ] Helm deploys at least one service.
-   [ ] Argo CD syncs the GitOps repository.
-   [ ] A rollback is demonstrated.
-   [ ] No secret is stored in Git.

------------------------------------------------------------------------

# Part 3 --- DevSecOps, monitoring, incident response and production readiness

**Part 3 finish line:** You can show security reports, dashboards,
alerts, incident troubleshooting, rollback evidence and a clean
teardown.

## Step 3.1 --- Add SonarQube code quality analysis

**Where:** Remote development host, Jenkins browser interface and
service repository.

1.  Start SonarQube only when you need it; do not leave it running
    unnecessarily on a small host.
2.  Open it only through a secured access path.
3.  Create a project for `user-service`.
4.  Generate a project analysis token.
5.  Store the token in Jenkins Credentials, not in the Jenkinsfile.
6.  Add the SonarQube scanner stage to Jenkins.
7.  Configure a quality gate.
8.  Run the pipeline.
9.  Introduce a controlled code-quality issue and confirm the gate
    reports it.
10. Fix the issue and confirm the gate passes.

Repeat for the other services.

## Step 3.2 --- Add Trivy scanning

**Where:** Jenkins pipeline on the remote host.

Add scans for:

-   Application dependencies
-   Docker images
-   Kubernetes manifests
-   Terraform files

Set a documented policy for blocking critical/high vulnerabilities.
Review each finding; do not blindly suppress results. Record any
exception, owner and expiry date.

**Expected result:** Jenkins publishes a scan report and fails when a
finding violates the agreed blocking policy.

## Step 3.3 --- Add Checkov for Terraform

**Where:** Jenkins pipeline and infrastructure repository.

Run Checkov against the Terraform directory before any infrastructure
apply.

Review and fix issues such as:

-   Publicly exposed storage
-   Missing encryption
-   Overly broad IAM permissions
-   Unrestricted inbound network rules
-   Missing logging or retention controls

Keep justified exceptions documented with an expiry date.

## Step 3.4 --- Generate an SBOM and sign images

**Where:** Jenkins pipeline.

For each release image:

1.  Generate a Software Bill of Materials (SBOM) using Syft.
2.  Store the SBOM as a build artifact.
3.  Sign the image using Cosign with an appropriate keyless or
    managed-key design.
4.  Record the image digest, source commit and build number.
5.  Verify the signature before deployment where your admission/policy
    design supports it.

Do not put signing private keys in the source repository or Docker
image.

## Step 3.5 --- Harden Kubernetes workloads

**Where:** Helm chart templates in the GitOps repository.

For each Deployment:

-   Run as a non-root user.
-   Set `allowPrivilegeEscalation: false`.
-   Drop Linux capabilities that are not required.
-   Use a read-only root filesystem where practical.
-   Set CPU and memory requests/limits.
-   Use a dedicated ServiceAccount.
-   Avoid mounting the Kubernetes API token unless needed.
-   Use least-privilege RBAC.
-   Add NetworkPolicies and verify that your cluster networking
    implementation enforces them.
-   Reference secrets from a secure integration; do not commit plaintext
    secrets.

Do not assume Kubernetes Secret values are encrypted simply because they
are base64 encoded.

## Step 3.6 --- Add application metrics and traces

**Where:** Each Node.js service repository.

Instrument services with OpenTelemetry. Start with:

-   HTTP request count
-   HTTP request duration
-   HTTP error count
-   Database latency
-   Dependency call latency
-   Trace ID and span ID
-   Service name and version

Do not put user IDs, order IDs or arbitrary request values into
Prometheus labels. High-cardinality labels can overload the monitoring
system.

## Step 3.7 --- Deploy Prometheus and Grafana

**Where:** Kubernetes cluster for the EKS exercise, or `kind` for the
low-cost practice environment.

Install a Prometheus/Grafana stack using the current official chart
documentation. Pin chart versions and use small resource requests for
the learning cluster.

Create dashboards for:

1.  Cluster and node health
2.  Pod restarts and readiness
3.  CPU and memory usage
4.  API request rate
5.  HTTP 4xx/5xx rate
6.  P50, P95 and P99 latency
7.  Database health
8.  Jenkins build duration and failure rate
9.  Argo CD sync and health status

Monitoring components consume memory and disk. If the cluster is small,
run the monitoring stack on `kind` or use reduced retention rather than
making the application unstable.

## Step 3.8 --- Add logs with Loki

**Where:** Kubernetes and Grafana.

Deploy Loki and a supported log collector using current project
documentation. Configure short retention for the lab.

Ensure application logs are structured JSON and include:

-   Timestamp
-   Log level
-   Service name
-   Request/correlation ID
-   Message
-   Error type (when applicable)

Do not log passwords, access tokens, payment details or other secrets.

In Grafana, create a log query that filters by service name and request
ID.

## Step 3.9 --- Configure Alertmanager

**Where:** Prometheus alert rules and Alertmanager configuration.

Create alerts for:

-   Pod restart spikes
-   Deployment unavailable
-   Node not Ready
-   CPU saturation
-   Memory pressure
-   Disk nearly full
-   HTTP 5xx spike
-   P95 latency regression
-   Database connection failure
-   Jenkins build failure
-   Argo CD OutOfSync or Degraded
-   Certificate nearing expiry

Every alert must contain a severity, clear description,
dashboard/runbook reference and first-response instruction.

Trigger one controlled test alert and confirm it reaches the configured
notification destination.

## Step 3.10 --- Define SLI and SLO measurements

**Where:** `docs/slo.md` in the observability repository.

Define how you measure:

-   Availability
-   Error rate
-   Request latency
-   Successful deployments
-   Mean time to recovery (MTTR)

Example learning targets (not a claim of real production performance):

-   P95 API latency below 500 ms under the agreed test load.
-   Error rate below 1% during the normal test window.
-   At least 95% successful planned deployments.

Record the measurement window and test conditions. Do not claim a 99.9%
SLO based on a short demonstration.

## Step 3.11 --- Run controlled incident exercise: CrashLoopBackOff

**Where:** Remote terminal connected to the test cluster.

First identify the failing pod:

``` bash
kubectl get pods -A
```

Inspect it:

``` bash
kubectl describe pod <POD_NAME> -n <NAMESPACE>
kubectl logs <POD_NAME> -n <NAMESPACE>
kubectl logs <POD_NAME> -n <NAMESPACE> --previous
kubectl get events -n <NAMESPACE> --sort-by=.lastTimestamp
```

Look for:

-   Application startup exception
-   Missing environment variable
-   Failed dependency connection
-   Incorrect command or image
-   Probe misconfiguration
-   Permission error

Fix the cause or roll back the deployment. Confirm the pod becomes
Ready. Write the symptom, evidence, root cause, mitigation and
prevention in an incident report.

## Step 3.12 --- Run controlled incident exercise: ImagePullBackOff

**Where:** Remote terminal and ECR console.

Run:

``` bash
kubectl describe pod <POD_NAME> -n <NAMESPACE>
kubectl get events -n <NAMESPACE> --sort-by=.lastTimestamp
```

Check:

-   Image repository name
-   Image tag or digest
-   ECR repository region
-   Node IAM permissions
-   Image pull permissions
-   Network path to ECR

Correct the image reference or permissions. Confirm the pod starts.
Record the root cause and prevention.

## Step 3.13 --- Run controlled incident exercise: service unavailable

**Where:** Remote terminal.

Check resources and endpoints:

``` bash
kubectl get deployments,services,endpoints -n <NAMESPACE>
kubectl get pods -o wide -n <NAMESPACE>
kubectl describe service <SERVICE_NAME> -n <NAMESPACE>
```

Check:

-   Service selector matches pod labels
-   Pods are Ready
-   Container port and Service targetPort match
-   Readiness probe is correct
-   NetworkPolicy permits the connection

Use a temporary port-forward or test pod to isolate whether the problem
is the application, Service or ingress layer.

## Step 3.14 --- Run controlled incident exercise: high latency

**Where:** Grafana, Loki and remote terminal.

1.  Identify when latency increased.
2.  Compare request rate, error rate, CPU and memory.
3.  Inspect application traces.
4.  Check database latency and connection-pool saturation.
5.  Review recent deployment changes.
6.  Mitigate by rolling back or reducing load if appropriate.
7.  Confirm latency returns to the expected range.
8.  Record the root cause and a preventive action.

Do not generate load against public systems. Load tests must target only
your own lab.

## Step 3.15 --- Run a load test

**Where:** Remote development host, targeting your own test service
only.

Use a containerized load-testing tool such as k6. Start with a very
small request rate and short duration. Watch CPU, memory, error rate and
latency. Increase gradually.

Record:

-   Test duration
-   Virtual users
-   Request rate
-   Error rate
-   P50/P95/P99 latency
-   Resource usage
-   Bottleneck found
-   Change made
-   Before/after result

Stop immediately if the host becomes unstable or AWS spend rises
unexpectedly.

## Step 3.16 --- Write runbooks and incident reports

**Where:** `devops-observability/docs` or the main `docs` folder.

Create these documents:

``` text
docs/
  architecture.md
  deployment-runbook.md
  rollback-runbook.md
  crashloopbackoff-runbook.md
  imagepullbackoff-runbook.md
  service-unavailable-runbook.md
  high-latency-runbook.md
  backup-restore-runbook.md
  incident-report-template.md
  slo.md
  cost-cleanup-checklist.md
```

Each runbook must state:

1.  Symptom
2.  Impact
3.  Dashboard to inspect
4.  Commands to run
5.  How to mitigate
6.  How to verify recovery
7.  Escalation/rollback condition
8.  Prevention

## Step 3.17 --- Backup and restore exercise

**Where:** Remote host and database environment.

For PostgreSQL:

1.  Create a test database backup using `pg_dump`.
2.  Store it in a protected location, not in GitHub.
3.  Create a fresh test database.
4.  Restore the backup.
5.  Run application queries to verify the restored data.
6.  Record the backup and restore duration.
7.  Delete the temporary test database when finished.

Do not claim disaster recovery is proven until you have completed a
restore test.

## Step 3.18 --- Destroy AWS resources and verify cleanup

**Where:** Remote terminal and AWS Console.

This is mandatory to protect your credits.

1.  Remove Kubernetes Ingress resources that created an ALB.
2.  Confirm the ALB and related target groups are deleted.
3.  Uninstall optional monitoring components if they created persistent
    resources.
4.  Destroy the EKS node group and cluster using the same Terraform
    environment/state that created them.
5.  Destroy the VPC resources only after the cluster and dependencies
    are gone.
6.  Keep the Terraform state bucket if you still need the project; it
    has its own storage cost.
7.  Stop or terminate the remote EC2 development host when no longer
    needed.
8.  Check EC2, EKS, EBS, Load Balancers, NAT Gateways, Elastic
    IPs/Public IPv4 and S3 in the selected region.
9.  Open Billing and Cost Explorer and verify no unexpected resources
    remain.

Do not manually delete Terraform-managed resources while leaving
Terraform state inconsistent unless you know how to reconcile the state.

## Part 3 completion gate

-   [ ] SonarQube quality gate is demonstrated.
-   [ ] Trivy scans are published.
-   [ ] Checkov scans Terraform.
-   [ ] SBOM is generated.
-   [ ] Image signing/verification is demonstrated.
-   [ ] Kubernetes workloads use security contexts and resource limits.
-   [ ] Grafana dashboards show application and cluster signals.
-   [ ] Loki can find a request by correlation ID.
-   [ ] An alert has been triggered and received.
-   [ ] At least three incident scenarios are documented.
-   [ ] A load test has a recorded result.
-   [ ] A backup has been restored successfully.
-   [ ] AWS resources have been cleaned up and billing reviewed.

------------------------------------------------------------------------

# Final portfolio evidence --- what to show a recruiter

Create a `project-evidence` folder in your documentation repository.
Include:

1.  Architecture diagram showing GitHub → Jenkins → ECR → GitOps → Argo
    CD → Kubernetes.
2.  Repository links.
3.  Screenshots of successful Jenkins pipelines.
4.  Test and coverage reports.
5.  Trivy and Checkov reports.
6.  SBOM and image signature verification output.
7.  Terraform plan (remove account IDs and sensitive values).
8.  Kubernetes deployment and pod status.
9.  Argo CD application health and sync status.
10. Grafana dashboards.
11. Alert example.
12. Incident reports with evidence, root cause and corrective action.
13. Rollback demonstration.
14. Backup/restore evidence.
15. Cost cleanup checklist.

Never publish credentials, tokens, private endpoints, account-sensitive
information or unredacted logs.

# How we will work through this together

Do not try to complete the whole document in one sitting. We will work
one numbered step at a time.

**Start at Step 0.1.** Tell me: - whether your AWS account shows Free or
Paid plan, - the remaining credit balance and expiry date (do not share
account ID or payment details), - and whether you have already created
an EC2 instance.

I will then guide you through the next exact action and check the result
before we move forward.

------------------------------------------------------------------------

# Official documentation

-   AWS Free Tier: https://aws.amazon.com/free/
-   AWS Billing and credits:
    https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/
-   Amazon EKS pricing: https://aws.amazon.com/eks/pricing/
-   EC2: https://docs.aws.amazon.com/ec2/
-   Docker Engine installation: https://docs.docker.com/engine/install/
-   Docker Compose: https://docs.docker.com/compose/
-   Node.js: https://nodejs.org/en/docs
-   GitHub: https://docs.github.com/
-   Terraform: https://developer.hashicorp.com/terraform/docs
-   Amazon ECR: https://docs.aws.amazon.com/ecr/
-   Amazon EKS: https://docs.aws.amazon.com/eks/
-   Kubernetes: https://kubernetes.io/docs/
-   Helm: https://helm.sh/docs/
-   Jenkins: https://www.jenkins.io/doc/
-   Argo CD: https://argo-cd.readthedocs.io/
-   SonarQube: https://docs.sonarsource.com/sonarqube/
-   Trivy: https://trivy.dev/
-   Checkov: https://www.checkov.io/
-   Syft: https://github.com/anchore/syft
-   Cosign: https://docs.sigstore.dev/cosign/
-   Prometheus: https://prometheus.io/docs/
-   Grafana: https://grafana.com/docs/
-   Loki: https://grafana.com/docs/loki/
-   OpenTelemetry: https://opentelemetry.io/docs/
