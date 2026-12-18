# Single-Server DevOps CI/CD Project

## AWS Ubuntu EC2 + Jenkins + Docker + Kubernetes (K3s) + GitHub Webhook

**Goal:** Create one Ubuntu EC2 server running Jenkins, Docker and K3s
Kubernetes. Write the application and all project files in VS Code on
Windows. Push code to GitHub; a GitHub webhook triggers Jenkins, which
tests the code, builds and pushes a Docker image, deploys it to
Kubernetes on the same EC2 server, and checks the live application.

**Architecture:** Windows + VS Code → GitHub → webhook → Jenkins → tests
→ Docker build → Docker Hub → K3s Kubernetes → application.

> Training/lab architecture only. All services share one machine. It is
> not highly available and is not a production security design. Restrict
> access and clean up AWS resources when finished.

------------------------------------------------------------------------

# 1. Requirements and planning

On Windows, install: - Visual Studio Code - Git for Windows - Python 3 -
PowerShell (included in current Windows) - A browser

Accounts: - AWS - GitHub - Docker Hub

Recommended EC2 configuration: - Ubuntu Server 24.04 LTS, 64-bit x86 -
`t3.xlarge` (4 vCPU, 16 GiB RAM) recommended for Jenkins + Docker + K3s
together - 40--50 GiB gp3 EBS volume - Public IPv4 address

A smaller machine may work for a very small demo but can become slow or
run out of memory. Check AWS pricing for your region. Compute, storage
and public IPv4 charges may apply.

Record your AWS region, EC2 key-pair filename, GitHub username and
Docker Hub username. Never share your `.pem` key, passwords or access
tokens.

# 2. Create the EC2 security group

AWS Console → EC2 → Security Groups → Create security group.

Name: `sg-single-server-devops`

Select the VPC in which the instance will run. Add inbound rules:

  Type            Port Source                 Purpose
  ------------ ------- ---------------------- --------------------
  SSH               22 Your public IP `/32`   SSH administration
  Custom TCP      8080 Your public IP `/32`   Jenkins UI
  Custom TCP     30080 Your public IP `/32`   Demo application

Keep outbound access enabled so the server can download packages and
contact GitHub and Docker Hub.

**Security:** Do not open SSH or Jenkins to `0.0.0.0/0`. Do not expose
Kubernetes API port 6443 to the internet. GitHub webhook delivery also
needs to reach Jenkins; webhook networking is covered later. Do not
solve webhook problems by permanently exposing Jenkins to everyone.

# 3. Launch one Ubuntu EC2 instance

1.  EC2 → Instances → Launch instances.
2.  Name: `devops-cicd-server`.
3.  AMI: Ubuntu Server 24.04 LTS (64-bit x86).
4.  Instance type: `t3.xlarge` recommended.
5.  Select or create an EC2 key pair; download the `.pem` file.
6.  Select the VPC used by the security group.
7.  Enable Auto-assign public IP.
8.  Select `sg-single-server-devops`.
9.  Set storage to 40--50 GiB gp3.
10. Launch.

Wait until the instance is Running and status checks pass. Record its
public IPv4 address. Do not share the private key.

# 4. Connect from Windows PowerShell

Open PowerShell and move to the folder containing your downloaded key:

``` powershell
cd $HOME\Downloads
ssh -i .\YOUR-KEY.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace the key filename and public IP. On first connection, verify the
host fingerprint before accepting it.

Update Ubuntu:

``` bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget unzip git ca-certificates gnupg \
  lsb-release jq python3 python3-venv python3-pip
sudo reboot
```

The SSH session closes during reboot. Wait, then reconnect with the same
command.

Verify:

``` bash
lsb_release -a
free -h
df -h
```

Confirm Ubuntu 24.04, available memory and disk space.

# 5. Install Docker Engine

Run on Ubuntu:

``` bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Verify:

``` bash
sudo docker version
sudo docker run --rm hello-world
```

The hello-world container should run successfully. K3s uses containerd
internally; Docker Engine can coexist on this training host and is used
by Jenkins to build images.

# 6. Install Kubernetes using K3s

Run:

``` bash
curl -sfL https://get.k3s.io | sh -
```

Check K3s:

``` bash
sudo systemctl status k3s --no-pager
sudo k3s kubectl get nodes -o wide
```

Wait for the node status to become `Ready`.

Configure kubectl for the Ubuntu account:

``` bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$USER":"$USER" ~/.kube/config
chmod 600 ~/.kube/config
```

Install the standalone kubectl client:

``` bash
KUBECTL_VERSION="$(curl -L -s https://dl.k8s.io/release/stable.txt)"
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

Test:

``` bash
kubectl get nodes
kubectl get pods -A
```

The node should be Ready. Some system pods may need a few minutes.

# 7. Install Java 21 and Jenkins

Install Java:

``` bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

Add the Jenkins stable repository:

``` bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

Get the initial password:

``` bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open this on your Windows browser:

``` text
http://YOUR_EC2_PUBLIC_IP:8080
```

1.  Paste the initial administrator password.
2.  Select Install suggested plugins.
3.  Create your Jenkins administrator user.
4.  Confirm the Jenkins URL and finish.

Keep port 8080 restricted to trusted access. Do not share the password.

## 7.1 Allow Jenkins to use Docker

For this training lab:

``` bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify:

``` bash
sudo -u jenkins -H bash -lc 'id'
sudo -u jenkins -H bash -lc 'docker version'
sudo -u jenkins -H bash -lc 'docker ps'
```

If permission is denied:

``` bash
getent group docker
sudo systemctl restart docker
sudo systemctl restart jenkins
sudo -u jenkins -H bash -lc 'docker ps'
```

Docker group membership effectively grants root-level control of the
host. This is a lab shortcut, not a recommended production Jenkins
design.

Install supporting tools:

``` bash
sudo apt install -y git python3 python3-venv python3-pip curl
git --version
python3 --version
```

# 8. Create a restricted Kubernetes deployer for Jenkins

Do not give Jenkins the K3s administrator kubeconfig. Create a
ServiceAccount with access only to the application namespace.

Run as the Ubuntu user:

``` bash
kubectl create namespace devops-demo
```

Create the RBAC file:

``` bash
cat > jenkins-rbac.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-deployer
  namespace: devops-demo
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-deployer
  namespace: devops-demo
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
- apiGroups: [""]
  resources: ["services", "pods", "events"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
EOF

kubectl apply -f jenkins-rbac.yaml
```

Create a short-lived token:

``` bash
kubectl -n devops-demo create token jenkins-deployer --duration=24h
```

Copy the output securely for the Jenkins credential step. Do not put it
in a source file, GitHub or chat. The token expires after 24 hours; when
expired, create a new token and update the Jenkins credential.

Verify permissions:

``` bash
kubectl auth can-i create deployments \
  --as=system:serviceaccount:devops-demo:jenkins-deployer -n devops-demo
kubectl auth can-i get pods \
  --as=system:serviceaccount:devops-demo:jenkins-deployer -n devops-demo
kubectl auth can-i get nodes \
  --as=system:serviceaccount:devops-demo:jenkins-deployer
```

Expected: `yes`, `yes`, `no`.

Copy the public cluster CA certificate to a temporary path:

``` bash
sudo cp /var/lib/rancher/k3s/server/tls/server-ca.crt /tmp/k3s-server-ca.crt
sudo chown ubuntu:ubuntu /tmp/k3s-server-ca.crt
```

From a second PowerShell window on Windows, copy it locally:

``` powershell
scp -i .\YOUR-KEY.pem ubuntu@YOUR_EC2_PUBLIC_IP:/tmp/k3s-server-ca.crt .\k3s-server-ca.crt
```

This is a public CA certificate, not the CA private key. Do not copy or
disclose any private key.

# 9. Create the complete project in VS Code on Windows

On Windows:

1.  Create a folder named `single-server-devops-cicd`.
2.  Open VS Code.
3.  Select File → Open Folder and open that folder.
4.  Create the following folders and files exactly:

``` text
single-server-devops-cicd/
├── app/
│   ├── index.html
│   └── style.css
├── tests/
│   └── test_site.py
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Jenkinsfile
└── requirements-test.txt
```

All application and pipeline files below are created in VS Code, not on
the EC2 server.

## 9.1 `app/index.html`

``` html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="A web application delivered through an automated DevOps pipeline.">
  <title>DevOps Delivery Platform</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <header class="topbar">
    <a class="brand" href="/">
      <span class="brand-mark">D</span>
      <span>DELIVERY<span class="brand-light">PLATFORM</span></span>
    </a>
    <span class="topbar-label">ENGINEERING / DEMO ENVIRONMENT</span>
  </header>

  <main class="layout">
    <section class="hero">
      <div class="hero-copy">
        <p class="eyebrow"><span class="pulse"></span> AUTOMATED DELIVERY WORKFLOW</p>
        <h1>Build. Ship.<br><span>Run with confidence.</span></h1>
        <p class="lead">
          A modern web application delivered through Git, Jenkins, Docker
          and Kubernetes — automatically, consistently and repeatably.
        </p>
        <div class="actions">
          <button id="checkButton" class="primary-button" type="button">
            Verify application <span aria-hidden="true">↗</span>
          </button>
          <span class="action-note">Live application health check</span>
        </div>
        <p id="result" class="result" role="status" aria-live="polite">
          Ready for verification.
        </p>
      </div>

      <div class="visual-card">
        <div class="visual-card-head">
          <span>DELIVERY PIPELINE</span>
          <span class="live-tag"><i></i> ACTIVE</span>
        </div>
        <div class="pipeline">
          <div class="pipeline-step">
            <span class="step-icon">01</span>
            <span><strong>Source</strong><small>GitHub repository</small></span>
            <b class="step-check">✓</b>
          </div>
          <div class="connector"></div>
          <div class="pipeline-step">
            <span class="step-icon">02</span>
            <span><strong>Integrate</strong><small>Jenkins pipeline</small></span>
            <b class="step-check">✓</b>
          </div>
          <div class="connector"></div>
          <div class="pipeline-step">
            <span class="step-icon">03</span>
            <span><strong>Package</strong><small>Docker image</small></span>
            <b class="step-check">✓</b>
          </div>
          <div class="connector"></div>
          <div class="pipeline-step final-step">
            <span class="step-icon">04</span>
            <span><strong>Deploy</strong><small>Kubernetes cluster</small></span>
            <b class="step-check">✓</b>
          </div>
        </div>
        <div class="visual-card-foot">
          <span>DELIVERY STATUS</span>
          <strong><i></i> READY</strong>
        </div>
      </div>
    </section>

    <section class="metrics">
      <article class="metric">
        <span class="metric-number">01</span>
        <div><strong>Continuous Integration</strong><p>Automated source validation and tests.</p></div>
      </article>
      <article class="metric">
        <span class="metric-number">02</span>
        <div><strong>Container Delivery</strong><p>Consistent Docker image packaging.</p></div>
      </article>
      <article class="metric">
        <span class="metric-number">03</span>
        <div><strong>Orchestrated Runtime</strong><p>Kubernetes deployment and recovery.</p></div>
      </article>
    </section>
  </main>

  <footer>
    <span>DEVOPS DELIVERY PLATFORM</span>
    <span>Built for continuous delivery learning</span>
  </footer>

  <script>
    const checkButton = document.getElementById("checkButton");
    const result = document.getElementById("result");

    checkButton.addEventListener("click", async () => {
      checkButton.disabled = true;
      result.textContent = "Checking application health...";
      try {
        const response = await fetch("/healthz", { cache: "no-store" });
        if (!response.ok) throw new Error("Health endpoint returned an error.");
        const message = await response.text();
        result.textContent = `✓ Application is healthy: ${message.trim()}`;
      } catch (error) {
        result.textContent = "Health check failed. Please try again.";
      } finally {
        checkButton.disabled = false;
      }
    });
  </script>
</body>
</html>
```

## 9.2 `app/style.css`

``` css
:root {
  color-scheme: dark;
  --bg: #09111f;
  --text: #f4f7fc;
  --muted: #9aabc2;
  --line: #263750;
  --blue: #6ea8fe;
  --cyan: #69e0d0;
  --green: #63d7a0;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  background:
    radial-gradient(ellipse at 75% 12%, rgba(48, 104, 172, .18), transparent 36%),
    var(--bg);
  color: var(--text);
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.topbar {
  min-height: 76px;
  padding: 0 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid rgba(154, 171, 194, .15);
}

.brand {
  display: flex;
  align-items: center;
  gap: 11px;
  color: var(--text);
  text-decoration: none;
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 1.5px;
}

.brand-mark {
  width: 34px;
  height: 34px;
  display: grid;
  place-items: center;
  border-radius: 10px;
  color: #071321;
  background: linear-gradient(135deg, var(--cyan), var(--blue));
  font-size: 18px;
}

.brand-light { color: var(--muted); font-weight: 500; }
.topbar-label, .eyebrow, .visual-card-head, .visual-card-foot, footer {
  font-size: 10px;
  letter-spacing: 1.5px;
  font-weight: 700;
}
.topbar-label { color: #8194ad; }

.layout { width: min(1120px, 86%); margin: 0 auto; }

.hero {
  min-height: 550px;
  padding: 90px 0 70px;
  display: grid;
  grid-template-columns: 1.1fr .9fr;
  align-items: center;
  gap: 70px;
}

.eyebrow { color: var(--cyan); display: flex; align-items: center; gap: 9px; }
.pulse, .live-tag i, .visual-card-foot i {
  width: 7px;
  height: 7px;
  display: inline-block;
  border-radius: 50%;
  background: var(--green);
  box-shadow: 0 0 12px rgba(99, 215, 160, .65);
}

h1 {
  margin: 23px 0 20px;
  font-size: clamp(42px, 5.4vw, 68px);
  line-height: 1.05;
  letter-spacing: -3px;
}
h1 span { color: var(--blue); }

.lead {
  max-width: 540px;
  color: var(--muted);
  font-size: 16px;
  line-height: 1.8;
}

.actions { display: flex; align-items: center; gap: 17px; margin-top: 32px; }
.primary-button {
  border: 0;
  border-radius: 8px;
  padding: 14px 19px;
  color: #071321;
  background: linear-gradient(100deg, var(--cyan), var(--blue));
  font-weight: 800;
  cursor: pointer;
}
.primary-button:hover { filter: brightness(1.08); }
.primary-button:disabled { opacity: .6; cursor: wait; }
.action-note { color: #8294ad; font-size: 11px; }
.result { min-height: 24px; color: var(--green); font-size: 13px; }

.visual-card {
  padding: 24px;
  border: 1px solid #2a3d58;
  border-radius: 16px;
  background: linear-gradient(145deg, #15243a, #0d192a);
  box-shadow: 0 25px 80px rgba(0, 0, 0, .25);
}
.visual-card-head, .visual-card-foot { display: flex; justify-content: space-between; color: #90a4bf; }
.live-tag { color: var(--green); display: flex; align-items: center; gap: 7px; }
.pipeline { padding: 25px 0; }
.pipeline-step {
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 13px;
  border: 1px solid #2b405c;
  border-radius: 10px;
  background: rgba(7, 17, 31, .45);
}
.step-icon {
  width: 35px;
  height: 35px;
  display: grid;
  place-items: center;
  border-radius: 8px;
  color: var(--cyan);
  background: #1b3850;
  font-size: 11px;
  font-weight: 800;
}
.pipeline-step strong, .pipeline-step small { display: block; }
.pipeline-step strong { font-size: 13px; }
.pipeline-step small { margin-top: 4px; color: var(--muted); font-size: 11px; }
.step-check { margin-left: auto; color: var(--green); }
.connector { height: 17px; margin-left: 30px; border-left: 1px dashed #4b6a8c; }
.final-step { border-color: rgba(105, 224, 208, .5); }
.visual-card-foot { padding-top: 17px; border-top: 1px solid var(--line); }
.visual-card-foot strong { color: var(--green); display: flex; align-items: center; gap: 8px; }

.metrics {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  padding-bottom: 65px;
}
.metric {
  display: flex;
  gap: 14px;
  padding: 21px;
  border: 1px solid rgba(154, 171, 194, .16);
  border-radius: 11px;
  background: rgba(17, 29, 48, .65);
}
.metric-number { color: var(--cyan); font-size: 12px; font-weight: 800; }
.metric strong { font-size: 13px; }
.metric p { margin: 7px 0 0; color: var(--muted); font-size: 11px; line-height: 1.6; }

footer {
  min-height: 65px;
  padding: 0 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-top: 1px solid rgba(154, 171, 194, .15);
  color: #71839c;
  font-size: 9px;
}

@media (max-width: 800px) {
  .hero { grid-template-columns: 1fr; gap: 35px; padding-top: 60px; }
  .metrics { grid-template-columns: 1fr; }
}
@media (max-width: 520px) {
  .topbar { padding: 0 5%; }
  .topbar-label { display: none; }
  .layout { width: 90%; }
  h1 { letter-spacing: -1.8px; }
  .actions { align-items: flex-start; flex-direction: column; }
  footer { padding: 15px 5%; gap: 10px; flex-direction: column; align-items: flex-start; }
}
```

## 9.3 `Dockerfile`

``` dockerfile
FROM nginx:1.27-alpine

COPY app/ /usr/share/nginx/html/

RUN printf '%s\n' \
  'server {' \
  '  listen 80;' \
  '  server_name _;' \
  '  root /usr/share/nginx/html;' \
  '  index index.html;' \
  '  location / { try_files $uri $uri/ =404; }' \
  '  location = /healthz { access_log off; default_type text/plain; return 200 "ok\n"; }' \
  '}' > /etc/nginx/conf.d/default.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/healthz || exit 1
```

## 9.4 `.dockerignore`

``` text
.git
.github
.venv
__pycache__
.pytest_cache
*.pyc
tests
```

## 9.5 `.gitignore`

``` text
.venv/
__pycache__/
.pytest_cache/
*.pyc
.env
*.pem
kubeconfig
k3s-server-ca.crt
```

## 9.6 `requirements-test.txt`

``` text
pytest==8.3.5
requests==2.32.3
```

## 9.7 `tests/test_site.py`

``` python
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
HTML = (ROOT / "app" / "index.html").read_text(encoding="utf-8")
CSS = (ROOT / "app" / "style.css").read_text(encoding="utf-8")
DOCKERFILE = (ROOT / "Dockerfile").read_text(encoding="utf-8")


def test_page_title_and_heading_exist():
    assert "<title>DevOps Delivery Platform</title>" in HTML
    assert "Build. Ship." in HTML


def test_pipeline_tools_are_described():
    assert "Jenkins" in HTML
    assert "Docker" in HTML
    assert "Kubernetes" in HTML


def test_health_check_button_exists():
    assert 'id="checkButton"' in HTML
    assert 'fetch("/healthz"' in HTML


def test_responsive_css_exists():
    assert "@media (max-width: 800px)" in CSS
    assert "@media (max-width: 520px)" in CSS


def test_docker_healthcheck_exists():
    assert "HEALTHCHECK" in DOCKERFILE
    assert "/healthz" in DOCKERFILE
```

## 9.8 `k8s/deployment.yaml`

Replace `DOCKERHUB_USERNAME` with your actual Docker Hub username before
committing.

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: devops-demo
  labels:
    app: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: webapp
          image: DOCKERHUB_USERNAME/single-server-devops-cicd:latest
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

## 9.9 `k8s/service.yaml`

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp
  namespace: devops-demo
spec:
  type: NodePort
  selector:
    app: webapp
  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080
```

## 9.10 `Jenkinsfile`

Replace `DOCKERHUB_USERNAME` with your Docker Hub username. Jenkins and
K3s share this EC2 host, so Jenkins talks to the Kubernetes API at
`https://127.0.0.1:6443`.

``` groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "DOCKERHUB_USERNAME/single-server-devops-cicd"
        K8S_NAMESPACE = "devops-demo"
        K3S_API = "https://127.0.0.1:6443"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                sh '''
                    set -eu
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements-test.txt
                    pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set -eu
                        echo "$DOCKER_TOKEN" | docker login \
                          --username "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(credentialsId: 'k3s-deployer-token', variable: 'K8S_TOKEN'),
                    file(credentialsId: 'k3s-server-ca', variable: 'K8S_CA_FILE')
                ]) {
                    sh '''
                        set -eu
                        KUBECONFIG_FILE="$(mktemp)"
                        trap 'rm -f "$KUBECONFIG_FILE"' EXIT
                        CA_DATA="$(base64 -w 0 "$K8S_CA_FILE")"

                        cat > "$KUBECONFIG_FILE" <<EOF
apiVersion: v1
kind: Config
clusters:
- name: local-k3s
  cluster:
    certificate-authority-data: ${CA_DATA}
    server: ${K3S_API}
users:
- name: jenkins-deployer
  user:
    token: ${K8S_TOKEN}
contexts:
- name: training
  context:
    cluster: local-k3s
    user: jenkins-deployer
    namespace: ${K8S_NAMESPACE}
current-context: training
EOF

                        export KUBECONFIG="$KUBECONFIG_FILE"
                        kubectl apply -f k8s/service.yaml
                        kubectl apply -f k8s/deployment.yaml
                        kubectl set image deployment/webapp \
                          webapp=${IMAGE_NAME}:${BUILD_NUMBER} \
                          -n ${K8S_NAMESPACE}
                        kubectl rollout status deployment/webapp \
                          -n ${K8S_NAMESPACE} --timeout=180s
                        kubectl get pods -n ${K8S_NAMESPACE} -o wide
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    set -eu
                    for attempt in $(seq 1 12); do
                      if curl --fail --silent http://127.0.0.1:30080/healthz; then
                        echo "Application health check passed."
                        exit 0
                      fi
                      echo "Waiting for application endpoint (attempt ${attempt}/12)..."
                      sleep 5
                    done
                    echo "Application health check failed."
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Review the failed stage and console output.'
        }
        always {
            sh 'docker logout || true'
        }
    }
}
```

**Important:** This guide assumes the Docker Hub repository is Public. A
private repository also needs a Kubernetes image-pull secret in
`devops-demo`. The Jenkins pipeline deploys the unique build-number
image tag, rather than relying only on `latest`.

# 10. Run tests locally in VS Code

Open VS Code terminal at the project root. In Windows PowerShell:

``` powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements-test.txt
pytest -v
```

If PowerShell blocks activation:

``` powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Expected: **5 tests passed**.

If `py` is not recognized, install Python 3 and reopen VS Code.

Docker Desktop is not required for this project because Jenkins builds
the image on EC2. Optional local Docker test, if Docker Desktop is
installed:

``` powershell
docker build -t single-server-devops-cicd:local .
docker run -d --name devops-demo-local -p 8081:80 single-server-devops-cicd:local
```

Open `http://localhost:8081`. Test:

``` powershell
curl.exe http://localhost:8081/healthz
```

Expected response: `ok`. Clean up:

``` powershell
docker rm -f devops-demo-local
```

# 11. Push the project to GitHub

1.  Create a GitHub repository named `single-server-devops-cicd`.
2.  Choose Public or Private. Private repositories need Jenkins Git
    credentials.
3.  Do not initialize with a README if your local project already
    contains files.
4.  Copy the HTTPS repository URL.

Before pushing: - Replace `DOCKERHUB_USERNAME` in
`k8s/deployment.yaml`. - Replace `DOCKERHUB_USERNAME` in
`Jenkinsfile`. - Check that no passwords, tokens, `.pem` files or
kubeconfig files are included.

In VS Code terminal:

``` bash
git init
git branch -M main
git add .
git status
git commit -m "Initial single server DevOps CI CD project"
git remote add origin https://github.com/GITHUB_USERNAME/single-server-devops-cicd.git
git push -u origin main
```

Replace `GITHUB_USERNAME` with your GitHub username. Confirm all files
are visible in GitHub.

Never commit secrets. If GitHub asks for HTTPS credentials, use GitHub's
supported authentication flow or a Personal Access Token, not your
account password.

# 12. Create Docker Hub repository and Jenkins credentials

## 12.1 Docker Hub

1.  Sign in to Docker Hub.
2.  Create repository `single-server-devops-cicd`.
3.  Choose **Public** for the simplest lab setup.
4.  Create a Docker Hub Personal Access Token with the minimum
    permissions required to push images.
5.  Store the token securely. Do not use your Docker Hub account
    password.

## 12.2 Docker Hub credential in Jenkins

Jenkins → Manage Jenkins → Credentials → System → Global credentials →
Add Credentials.

Set: - Kind: Username with password - Username: Docker Hub username -
Password: Docker Hub PAT - ID: `dockerhub-credentials` - Description:
Docker Hub push credential

Save.

## 12.3 Kubernetes token credential in Jenkins

Add Credentials: - Kind: Secret text - Secret: the ServiceAccount token
created in Step 8 - ID: `k3s-deployer-token` - Description: K3s
namespace deployer token

Save.

## 12.4 Kubernetes CA certificate credential in Jenkins

Add Credentials: - Kind: Secret file - File: `k3s-server-ca.crt` copied
to Windows in Step 8 - ID: `k3s-server-ca` - Description: K3s public CA
certificate

Save.

Credential IDs must match the Jenkinsfile exactly. The Kubernetes token
expires after 24 hours; generate a new token and update the Jenkins
credential when it expires.

# 13. Install Jenkins plugins and create the pipeline job

## 13.1 Required plugins

Jenkins → Manage Jenkins → Plugins. Ensure these plugins are
installed: - Pipeline - Git - GitHub - Credentials Binding

Install missing plugins and restart Jenkins if requested.

## 13.2 Create Pipeline job

1.  Jenkins dashboard → New Item.
2.  Name: `single-server-devops-cicd`.
3.  Select **Pipeline** and click OK.
4.  Under Build Triggers, select **GitHub hook trigger for GITScm
    polling**.
5.  Under Pipeline:
    -   Definition: `Pipeline script from SCM`
    -   SCM: `Git`
    -   Repository URL:
        `https://github.com/GITHUB_USERNAME/single-server-devops-cicd.git`
    -   Credentials: select GitHub credentials if the repository is
        private; leave blank for a public repository.
    -   Branch Specifier: `*/main`
    -   Script Path: `Jenkinsfile`
6.  Save.

## 13.3 First manual build

Click **Build Now**. Open the build → Console Output.

Expected stages: 1. Checkout 2. Unit Tests 3. Build Docker Image 4. Push
to Docker Hub 5. Deploy to Kubernetes 6. Smoke Test

Do not configure the webhook until this manual build succeeds.
Troubleshoot a failed stage before continuing.

# 14. Verify the Kubernetes deployment

On Ubuntu:

``` bash
kubectl get namespaces
kubectl get deployments -n devops-demo
kubectl get pods -n devops-demo -o wide
kubectl get services -n devops-demo
```

Expected: - Namespace `devops-demo` exists. - Deployment `webapp` is
available. - Two pods are Ready. - Service `webapp` has NodePort
`30080`.

Open in Windows browser:

``` text
http://YOUR_EC2_PUBLIC_IP:30080
```

Test locally on Ubuntu:

``` bash
curl http://127.0.0.1:30080/healthz
```

Expected response:

``` text
ok
```

If the page does not open, check inbound TCP 30080 from your current
public IP, pod readiness, service selector, Docker Hub image path and
repository visibility.

# 15. Configure the GitHub webhook

Only do this after the first manual Jenkins build succeeds.

## 15.1 Add webhook

In the GitHub repository:

1.  Settings → Webhooks → Add webhook.
2.  Payload URL:

``` text
http://YOUR_EC2_PUBLIC_IP:8080/github-webhook/
```

3.  Content type: `application/json`.
4.  Secret: optional for this lab. If using a secret, configure matching
    webhook secret handling in Jenkins.
5.  Select **Just the push event**.
6.  Click Add webhook.

**Networking warning:** GitHub's webhook servers must be able to reach
your Jenkins endpoint. If the EC2 security group allows port 8080 only
from your home IP, GitHub cannot deliver the webhook. Do not permanently
expose an unauthenticated Jenkins controller to the internet. For a real
deployment, use HTTPS, authentication and an appropriate network
allowlist or private integration. If you temporarily adjust access for
this lab, understand the exposure and restore restrictive access
afterward.

## 15.2 Test automatic triggering

In VS Code, change a small text in `app/index.html`, save, then:

``` bash
git add .
git commit -m "Test automatic deployment webhook"
git push origin main
```

Check GitHub → Settings → Webhooks → your webhook → Recent Deliveries. A
successful delivery should show a successful HTTP response.

Check Jenkins. A new build should start automatically.

Expected automated flow: 1. GitHub receives the push. 2. GitHub sends
webhook to Jenkins. 3. Jenkins checks out the latest code. 4. Jenkins
runs tests. 5. Jenkins builds Docker image. 6. Jenkins pushes the
versioned image to Docker Hub. 7. Jenkins deploys that image to K3s. 8.
Jenkins runs the smoke test.

Refresh:

``` text
http://YOUR_EC2_PUBLIC_IP:30080
```

The updated application should appear.

# 16. Kubernetes practical exercises

Run on Ubuntu.

## 16.1 Inspect resources

``` bash
kubectl get all -n devops-demo
kubectl get pods -o wide -n devops-demo
kubectl describe deployment webapp -n devops-demo
kubectl get events -n devops-demo --sort-by=.metadata.creationTimestamp
```

## 16.2 Scale two replicas to four

``` bash
kubectl scale deployment webapp --replicas=4 -n devops-demo
kubectl get pods -w -n devops-demo
```

Return to two:

``` bash
kubectl scale deployment webapp --replicas=2 -n devops-demo
```

## 16.3 Demonstrate self-healing

``` bash
kubectl get pods -n devops-demo
```

Copy one actual pod name and delete it:

``` bash
kubectl delete pod POD_NAME -n devops-demo
kubectl get pods -w -n devops-demo
```

The Deployment's ReplicaSet controller creates a replacement to maintain
the desired replica count.

## 16.4 Rolling update

Change text in `app/index.html`, then commit and push:

``` bash
git add .
git commit -m "Update application release"
git push origin main
```

Jenkins should deploy a new build-number image. Watch:

``` bash
kubectl rollout status deployment/webapp -n devops-demo
kubectl rollout history deployment/webapp -n devops-demo
```

## 16.5 Rollback

``` bash
kubectl rollout undo deployment/webapp -n devops-demo
kubectl rollout status deployment/webapp -n devops-demo
kubectl rollout history deployment/webapp -n devops-demo
```

A later Jenkins run may deploy the latest source again. Kubernetes
rollback changes the running Deployment revision; reverting source code
in Git is a separate action.

## 16.6 Prove that tests stop a bad release

1.  Temporarily change an assertion in `tests/test_site.py` so it fails.
2.  Commit and push.
3.  Jenkins should fail at Unit Tests.
4.  Confirm Docker build, Docker push and Kubernetes deployment did not
    run.
5.  Restore the correct assertion.
6.  Commit and push the fix.
7.  Confirm the pipeline succeeds again.

Do not leave intentionally failing code on the main branch.

# 17. Troubleshooting guide

When an error occurs, capture the full error, the failed stage and the
command that produced it. Never paste passwords, tokens, private keys or
credential contents.

  -------------------------------------------------------------------------------------
  Problem                             Checks
  ----------------------------------- -------------------------------------------------
  Cannot SSH                          Verify public IP, key path/name, `ubuntu`
                                      username, route table and inbound TCP 22 source
                                      IP.

  Jenkins page unavailable            `sudo systemctl status jenkins`;
                                      `sudo journalctl -u jenkins -n 100 --no-pager`;
                                      check TCP 8080 rule.

  Jenkins cannot run Docker           `sudo -u jenkins -H bash -lc 'docker ps'`; check
                                      Docker service and Jenkins group membership;
                                      restart services.

  K3s node not Ready                  `sudo systemctl status k3s`;
                                      `sudo journalctl -u k3s -n 100 --no-pager`;
                                      `kubectl get pods -A`.

  kubectl cannot connect              Check `~/.kube/config`, K3s service and file
                                      permissions. Compare with
                                      `sudo k3s kubectl get nodes`.

  Jenkins cannot deploy               Check credential IDs, token expiry, CA file,
                                      namespace, Role and RoleBinding.

  Unauthorized                        Token expired or wrong. Create a new token and
                                      update Jenkins secret-text credential.

  Forbidden                           Check ServiceAccount namespace, Role, RoleBinding
                                      and required verbs.

  x509 certificate error              Confirm CA file is from this K3s server and
                                      Jenkins uses the `k3s-server-ca` credential.

  Docker login fails                  Use Docker Hub username and PAT; check
                                      `dockerhub-credentials` ID.

  ImagePullBackOff                    Check image path, tag and Docker Hub visibility.
                                      Private repositories require an image-pull
                                      secret.

  Pod not ready                       `kubectl describe pod POD_NAME -n devops-demo`;
                                      `kubectl logs POD_NAME -n devops-demo`; verify
                                      `/healthz`.

  App URL times out                   Check TCP 30080 rule, NodePort service, pod
                                      readiness and EC2 public IP.

  Webhook does not trigger            Check GitHub delivery response, URL, port 8080
                                      reachability, job trigger and GitHub plugin.

  Jenkinsfile not found               Check branch `main`, exact root-level filename
                                      `Jenkinsfile` and Script Path.

  pytest fails                        Run tests locally in VS Code; check file names,
                                      indentation and assertions.

  Server is slow                      Check `free -h`, `df -h`, `top`, `docker ps` and
                                      `kubectl get pods -A`; check instance capacity.
  -------------------------------------------------------------------------------------

Useful logs:

``` bash
# Jenkins
sudo journalctl -u jenkins -f

# Docker
sudo journalctl -u docker -f

# K3s
sudo journalctl -u k3s -f

# Kubernetes
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get pods -A -o wide
```

# 18. Security checklist

-   Restrict SSH and Jenkins access to trusted networks.
-   Never expose Kubernetes API port 6443 publicly.
-   Never commit `.pem`, kubeconfig, tokens, passwords or private keys.
-   Store Docker Hub PAT and Kubernetes token in Jenkins Credentials.
-   Rotate the 24-hour Kubernetes token when it expires.
-   Use namespace-scoped RBAC, not cluster-admin, for Jenkins.
-   Understand that Docker group access grants powerful host
    permissions.
-   Use HTTPS and authenticated access for Jenkins in real environments.
-   Do not leave a public Jenkins endpoint exposed after the lab.
-   Use image-pull secrets for private registries.
-   This single-node K3s setup is not highly available.

# 19. Cleanup --- avoid ongoing AWS charges

When the lab is complete:

1.  Save the GitHub repository and project notes.
2.  Back up Jenkins configuration if needed.
3.  Remove the demo namespace if you want to clean Kubernetes but keep
    the EC2:

``` bash
kubectl delete namespace devops-demo
```

4.  If the lab is finished, terminate the EC2 instance in AWS Console.
5.  Check for unattached EBS volumes, snapshots, Elastic IPs and other
    billable resources.
6.  Delete the security group and key pair only if they are not used
    elsewhere.

Stopping an EC2 instance may stop compute charges, but EBS storage and
some other resources may continue to incur charges. Terminate only after
backing up anything needed.

# 20. Final verification checklist

-   [ ] Launch one Ubuntu 24.04 EC2 instance.
-   [ ] Configure restricted security group rules.
-   [ ] Connect from Windows PowerShell.
-   [ ] Install Docker and run `hello-world`.
-   [ ] Install K3s and confirm node is Ready.
-   [ ] Install Java 21 and Jenkins.
-   [ ] Complete Jenkins initial setup.
-   [ ] Configure Jenkins Docker access for this lab.
-   [ ] Create namespace and restricted ServiceAccount.
-   [ ] Create all project files in VS Code on Windows.
-   [ ] Run all five tests locally.
-   [ ] Push source to GitHub.
-   [ ] Create Docker Hub repository and PAT.
-   [ ] Add Docker Hub and Kubernetes credentials in Jenkins.
-   [ ] Create Jenkins Pipeline from SCM.
-   [ ] Run manual build successfully.
-   [ ] Confirm two Kubernetes pods are Ready.
-   [ ] Open application at EC2 public IP port 30080.
-   [ ] Configure GitHub webhook.
-   [ ] Push a code change and confirm automatic Jenkins build.
-   [ ] Confirm the new image deploys and page updates.
-   [ ] Demonstrate scaling, self-healing, rolling update and rollback.
-   [ ] Demonstrate failed tests block deployment.
-   [ ] Clean up AWS resources after the lab.

## Completion definition

The project is complete when a code change made in VS Code and pushed to
GitHub automatically triggers Jenkins through a webhook, passes tests,
builds and pushes a versioned Docker image, deploys that image to K3s on
the same Ubuntu EC2 server, and the updated application is reachable at:

`http://YOUR_EC2_PUBLIC_IP:30080`

# 21. Official documentation

-   AWS EC2:
    https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html
-   Ubuntu Server: https://ubuntu.com/server/docs
-   Jenkins installation:
    https://www.jenkins.io/doc/book/installing/linux/
-   Docker Engine on Ubuntu:
    https://docs.docker.com/engine/install/ubuntu/
-   K3s: https://docs.k3s.io/
-   Kubernetes kubectl: https://kubernetes.io/docs/tasks/tools/
-   Kubernetes Deployments:
    https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
-   Kubernetes RBAC:
    https://kubernetes.io/docs/reference/access-authn-authz/rbac/
-   GitHub webhooks: https://docs.github.com/en/webhooks
-   Docker Hub: https://docs.docker.com/docker-hub/
