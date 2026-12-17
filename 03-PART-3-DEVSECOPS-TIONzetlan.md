# Part 3 – DevSecOps, Monitoring, Logging, Production Troubleshooting and Reliability Engineering

**Part 3 outcome:** Add code, dependency, container and IaC security gates; sign the exact image digest that was published; harden Kubernetes; collect metrics/logs/traces; define SLOs; and practice incident response with repeatable runbooks.

**Environment:** All source/configuration changes are made in VS Code on the Ubuntu laptop. Build and scan locally where appropriate. EKS is used only for planned Kubernetes validation, and resources are destroyed after the exercise according to Part 2.

> **Version note:** Security scanners, SonarQube, Helm charts and Kubernetes add-ons release frequently. Use their official release pages and pin a tested version in Jenkins/Helm rather than copying a stale version from a tutorial. The Trivy documentation checked for this guide lists v0.77.0 examples; verify the latest supported release before pinning. The steps below distinguish commands that are stable from release-specific installation choices.

## 0. Security and reliability pipeline overview

The target pipeline is:

```text
Git commit / pull request
  -> unit tests + ESLint
  -> SonarQube quality gate
  -> dependency + secret + filesystem scan (Trivy)
  -> Terraform IaC scan (Checkov)
  -> build immutable container images
  -> image vulnerability scan (Trivy)
  -> SBOM generation (Syft)
  -> sign image digest (Cosign)
  -> publish artifacts / ECR
  -> update GitOps commit
  -> Argo CD sync
  -> Kubernetes runtime policies + monitoring + alerting
```

Security gates should stop promotion for clearly defined conditions (for example, a new exploitable Critical finding or failed quality gate). Document approved exceptions with owner, reason, compensating control and expiry date. Do not suppress every finding to make a green build.

## 1. SonarQube local setup

**Objective:** Run a local code-quality server so source code remains on the laptop and cloud costs stay low.  
**Where:** Ubuntu terminal and VS Code editor.  
**Files:** `security/sonarqube-compose.yml`, `.env.sonarqube` (ignored, local only).

### 1.1 Prepare directory and host prerequisites

**Command 1 – Move to the project root**
```bash
cd ~/enterprise-devops-platform
```

**Command 2 – Create all Part 3 configuration folders**
```bash
mkdir -p security/kubernetes observability loadtest
```

Expected: the folders are created if missing; existing files are preserved. This makes the paths used throughout Part 3 available.

SonarQube’s embedded search engine requires host kernel settings. Confirm the current SonarQube Docker prerequisites in official docs before changing a host.

**Command 2 – Set `vm.max_map_count` for the current session**
```bash
sudo sysctl -w vm.max_map_count=524288
```

**Command 3 – Set file descriptor limit for the current session**
```bash
sudo sysctl -w fs.file-max=131072
```

Expected: each command prints the updated value. For a persistent laptop setting, create `/etc/sysctl.d/99-sonarqube.conf` containing:
```text
vm.max_map_count=524288
fs.file-max=131072
```
Then apply:
```bash
sudo sysctl --system
```
Only set host-level values on a machine you administer; revert them if another workload requires different limits.

### 1.2 Create a local Compose stack

**File:** `security/sonarqube-compose.yml`.
```yaml
name: sonarqube-lab
services:
  sonar-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: ${SONAR_DB_PASSWORD}
      POSTGRES_DB: sonarqube
    volumes:
      - sonar_db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar -d sonarqube"]
      interval: 5s
      timeout: 3s
      retries: 15
    restart: unless-stopped

  sonarqube:
    image: sonarqube:community
    depends_on:
      sonar-db:
        condition: service_healthy
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://sonar-db:5432/sonarqube
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: ${SONAR_DB_PASSWORD}
    ports:
      - "127.0.0.1:9000:9000"
    volumes:
      - sonar_data:/opt/sonarqube/data
      - sonar_extensions:/opt/sonarqube/extensions
      - sonar_logs:/opt/sonarqube/logs
    restart: unless-stopped

volumes:
  sonar_db_data:
  sonar_data:
  sonar_extensions:
  sonar_logs:
```

Use a current supported SonarQube Community Build image tag/digest from SonarSource documentation for a reproducible pipeline. The readable `community` tag is convenient for a laptop lab but moves over time; production deployments must pin a release/digest.

**Command 1 – Create local-only Sonar database password file**
```bash
printf 'SONAR_DB_PASSWORD=%s\n' "$(openssl rand -hex 24)" > security/.env.sonarqube
```
Add `security/.env.sonarqube` to root `.gitignore`:
```gitignore
security/.env.sonarqube
```

**Command 2 – Validate Compose**
```bash
docker compose --env-file security/.env.sonarqube -f security/sonarqube-compose.yml config --quiet
```

**Command 3 – Start SonarQube**
```bash
docker compose --env-file security/.env.sonarqube -f security/sonarqube-compose.yml up -d
```

**Command 4 – Check startup logs**
```bash
docker compose --env-file security/.env.sonarqube -f security/sonarqube-compose.yml logs -f sonarqube
```
Wait until the server reports that it is operational. First startup can take several minutes.

**Browser step:** Open `http://localhost:9000`. Complete the first-login password change immediately. Create a project named `enterprise-devops-platform` and generate a project analysis token. Store the token in your password manager and Jenkins credential store, not in Git.

**Checkpoint:** SonarQube UI loads locally; the password is changed; project token is safely stored.

## 2. Configure SonarQube analysis in the repository

**Objective:** Scan the six Node.js services as one monorepo project.  
**Where:** VS Code editor.  
**File:** `sonar-project.properties` at repository root.

```properties
sonar.projectKey=enterprise-devops-platform
sonar.projectName=Enterprise DevOps Platform
sonar.sourceEncoding=UTF-8
sonar.sources=services
sonar.tests=services
sonar.test.inclusions=**/*.test.js
sonar.exclusions=**/node_modules/**,**/coverage/**,**/*.test.js
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

This guide’s baseline tests use Node’s built-in test runner and do not automatically generate LCOV. If you add a coverage tool (for example, c8) and generate `coverage/lcov.info`, keep the report path. Otherwise remove the coverage property until the report exists; do not pretend coverage is being measured when it is not.

### 2.1 Install SonarScanner CLI

Use SonarSource’s official SonarScanner CLI installation documentation for the current Linux archive and checksum. Choose the distribution matching your Ubuntu architecture, verify the archive, extract under `~/tools`, and add its `bin` directory to `PATH`.

**Command 1 – Verify scanner executable**
```bash
sonar-scanner --version
```

### 2.2 Run a local scan

**Command 2 – Export a temporary token**
```bash
export SONAR_TOKEN='PASTE_TOKEN_FROM_SONARQUBE_UI_IN_THIS_TERMINAL_ONLY'
```
Do not paste a real token into shell history or screenshots. A safer approach is reading it from a password manager into an environment variable without echoing it.

**Command 3 – Scan source**
```bash
sonar-scanner -Dsonar.host.url=http://localhost:9000 -Dsonar.token="$SONAR_TOKEN"
```

**Command 4 – Verify result**
Open the project in SonarQube and inspect Bugs, Vulnerabilities, Security Hotspots, Code Smells and the Quality Gate. Fix findings at the source; do not blindly mark security hotspots reviewed.

## 3. Jenkins and SonarQube quality-gate integration

**Objective:** Make code quality a CI gate.  
**Where:** Jenkins website and `Jenkinsfile` editor.

1. Install the Jenkins SonarQube Scanner plugin.
2. Manage Jenkins → System → SonarQube servers: add server name `sonarqube-local`, URL `http://SONAR_HOST_REACHABLE_FROM_AGENT:9000`, and credential containing the analysis token. `localhost` works only if Jenkins and SonarQube run in the same network namespace; a containerized Jenkins agent needs a reachable host/service DNS name.
3. Manage Jenkins → Tools → SonarQube Scanner: configure the installed scanner or a pinned tool install.
4. In SonarQube, configure a webhook to Jenkins’ `sonarqube-webhook/` endpoint if using `waitForQualityGate`; protect webhook access in a shared environment.

**Jenkinsfile stage snippet:** Add after unit tests and before container build:
```groovy
stage('SonarQube analysis') {
  steps {
    withSonarQubeEnv('sonarqube-local') {
      sh 'sonar-scanner'
    }
  }
}
stage('Wait for SonarQube quality gate') {
  steps {
    timeout(time: 10, unit: 'MINUTES') {
      waitForQualityGate abortPipeline: true
    }
  }
}
```

**Expected:** A failed quality gate stops the image build/promotion. If the wait stage times out, confirm the SonarQube webhook URL and Jenkins reachability rather than removing the gate.

## 4. Trivy – filesystem, dependency and secret scans

**Objective:** Find vulnerable dependencies, exposed secrets, and infrastructure/configuration issues before image build.  
**Where:** Ubuntu terminal – repository root.

Install Trivy from the official Aqua Security APT repository. Review the official installation instructions for the current signing key and repository URI before executing; the installation mechanism may change.

**Command 1 – Install repository prerequisites**
```bash
sudo apt-get update && sudo apt-get install -y wget gnupg
```

**Command 2 – Add official Trivy signing key**
```bash
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
```

**Command 3 – Add official Trivy repository**
```bash
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list
```

**Command 4 – Install Trivy**
```bash
sudo apt-get update
```
```bash
sudo apt-get install -y trivy
```

**Command 5 – Verify**
```bash
trivy --version
```

**Command 6 – Scan repository for vulnerabilities, secrets and misconfigurations**
```bash
trivy fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL .
```
Expected: report of findings, or no findings. Review each finding and its file/package path.

**Command 7 – Produce a machine-readable report for CI artifacts**
```bash
trivy fs --scanners vuln,secret,misconfig --format json --output trivy-fs-report.json .
```
Do not commit reports that reveal internal paths or secret snippets in a public repository. Jenkins should archive them with restricted access.

## 5. Trivy – container image vulnerability scanning

**Objective:** Scan the exact images that will be pushed to ECR.  
**Where:** Ubuntu terminal – repository root.

**Command 1 – Build a local service image**
```bash
docker build -f docker/Dockerfile.node-service --build-arg SERVICE=api-gateway -t api-gateway:security-test .
```

**Command 2 – Scan the image**
```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed api-gateway:security-test
```
`--ignore-unfixed` hides vulnerabilities with no available fix; it does not make the image safe. Keep a report of ignored/unfixed issues and monitor them.

**Command 3 – Save JSON report**
```bash
trivy image --format json --output trivy-api-gateway-image.json api-gateway:security-test
```

**Command 4 – Scan all local service images**
```bash
for service in api-gateway user-service product-service order-service payment-worker notification-worker; do
  trivy image --severity HIGH,CRITICAL --ignore-unfixed "$service:security-test"
done
```
If not all images have the `security-test` tag, build each one first with the `SERVICE` build argument.

### CI gate policy example

- Fail on an introduced Critical vulnerability with a fix available.
- Fail on a High vulnerability above the agreed risk threshold.
- Allow only documented time-bound exceptions; archive the scan result and exception ticket.
- Rebuild after base-image security updates even if application source has not changed.
- Scan the final digest after build, not merely `node:24-bookworm-slim` before application dependencies are installed.

## 6. Checkov – Terraform and Kubernetes misconfiguration scanning

**Objective:** Catch public access, insecure IAM/network settings and risky Kubernetes manifests before apply.  
**Where:** Ubuntu terminal – project root.

Install in a Python virtual environment to avoid modifying Ubuntu’s system-managed Python packages.

**Command 1 – Create a venv**
```bash
python3 -m venv ~/.venvs/checkov
```

**Command 2 – Activate it**
```bash
source ~/.venvs/checkov/bin/activate
```

**Command 3 – Install Checkov**
```bash
python -m pip install --upgrade pip checkov
```

**Command 4 – Verify**
```bash
checkov --version
```

**Command 5 – Scan Terraform**
```bash
checkov --directory infra/terraform
```

**Command 6 – Scan Kubernetes and Helm-rendered manifests**
```bash
helm template enterprise-platform ~/enterprise-devops-gitops/helm/enterprise-platform --namespace enterprise > /tmp/enterprise-platform.yaml
```
```bash
checkov --file /tmp/enterprise-platform.yaml
```

**Command 7 – Generate JSON report**
```bash
checkov --directory infra/terraform --output json --output-file-path console,checkov-report.json
```
Expected: findings grouped by check ID, file and line. Read the check explanation and fix the root configuration. Do not add `--skip-check` globally just to clear the pipeline.

## 7. Generate a Software Bill of Materials with Syft

**Objective:** Produce a machine-readable inventory of packages in each container image.  
**Where:** Ubuntu terminal – repository root.

Install Syft from Anchore’s official release/install page. Pin a release and verify its checksum/signature before use. Example command form from the official installer:
```bash
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b "$HOME/.local/bin"
```
Add `~/.local/bin` to `PATH` if needed and verify:
```bash
syft version
```

**Command 1 – Generate CycloneDX JSON SBOM**
```bash
syft api-gateway:security-test -o cyclonedx-json=sbom-api-gateway.cdx.json
```

**Command 2 – Generate SPDX JSON SBOM**
```bash
syft api-gateway:security-test -o spdx-json=sbom-api-gateway.spdx.json
```

**Command 3 – Inspect a summary**
```bash
jq '{bomFormat, specVersion, componentCount: (.components | length)}' sbom-api-gateway.cdx.json
```

**CI practice:** Generate one SBOM per immutable image; archive it with the build number, Git commit, image tag and digest. SBOMs describe discovered components; they are not proof that an image is vulnerability-free.

## 8. Cosign – sign and verify the image digest

**Objective:** Create verifiable provenance for the exact container digest promoted to the cluster.  
**Where:** Ubuntu terminal/isolated CI agent and Jenkins Credentials.

Use the official Sigstore Cosign installation/release page and install a pinned release for your architecture. Verify the download/checksum. Confirm `cosign version`.

### 8.1 Key-pair method for this local Jenkins lab

**Command 1 – Create a signing key pair**
```bash
cosign generate-key-pair
```
Enter a strong passphrase when prompted. The private key `cosign.key` and public key `cosign.pub` are created in the current directory. Add `cosign.key` to `.gitignore` and never commit it. Store the private key as a Jenkins **Secret file** credential or a protected key-management system. Public key can be committed to a security policy repository.

### 8.2 Sign by immutable digest

After pushing the image, obtain the digest from ECR:
```bash
aws ecr describe-images --repository-name enterprise-devops/api-gateway --image-ids imageTag="$IMAGE_TAG" --region "$AWS_REGION" --query 'imageDetails[0].imageDigest' --output text
```

Set the full image reference:
```bash
export IMAGE_REF="$ECR_REGISTRY/enterprise-devops/api-gateway@$IMAGE_DIGEST"
```

**Command 2 – Sign**
```bash
cosign sign --key cosign.key "$IMAGE_REF"
```
Confirm the signing prompt. The private key and passphrase must be available only to the CI identity.

**Command 3 – Verify**
```bash
cosign verify --key cosign.pub "$IMAGE_REF"
```
Expected: a verification payload showing a valid signature. Record the verified digest and key identity with the build artifact.

### 8.3 Keyless signing (recommended when CI identity supports OIDC)

Cosign can use a supported OIDC identity for ephemeral keyless signing. Jenkins must have a supported OIDC identity and network access to Sigstore services; a local AWS SSO login by itself is not the same as a GitHub Actions OIDC identity. Do not claim keyless signing unless the CI workload actually has an eligible OIDC identity. For Jenkins production, configure an approved workload identity and follow Sigstore’s policy/verification guidance.

## 9. Add security stages to Jenkins

**Objective:** Make scan and SBOM tasks part of the same image build that updates GitOps.  
**Where:** Jenkinsfile in application repository.

Add stages in this order: before Docker build run tests, Sonar, Trivy filesystem and Checkov; after build and before push run Trivy image; after push get image digest, generate SBOM, sign digest; only then update GitOps repository. Example shell snippets:

```groovy
stage('Filesystem and secret scan') {
  steps {
    sh 'trivy fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL .'
  }
}
stage('Terraform policy scan') {
  steps {
    sh 'checkov --directory infra/terraform'
  }
}
stage('Container scan') {
  steps {
    sh 'trivy image --severity HIGH,CRITICAL --ignore-unfixed "$ECR_REGISTRY/enterprise-devops/api-gateway:$IMAGE_TAG"'
  }
}
stage('SBOM') {
  steps {
    sh 'syft "$ECR_REGISTRY/enterprise-devops/api-gateway:$IMAGE_TAG" -o cyclonedx-json=sbom-api-gateway.cdx.json'
    archiveArtifacts artifacts: 'sbom-*.json', fingerprint: true, allowEmptyArchive: true
  }
}
stage('Sign image') {
  steps {
    withCredentials([file(credentialsId: 'cosign-private-key', variable: 'COSIGN_KEY_FILE')]) {
      sh '''
        set -euo pipefail
        IMAGE="$ECR_REGISTRY/enterprise-devops/api-gateway:$IMAGE_TAG"
        DIGEST=$(aws ecr describe-images --repository-name enterprise-devops/api-gateway --image-ids imageTag="$IMAGE_TAG" --region "$AWS_REGION" --query 'imageDetails[0].imageDigest' --output text)
        cosign sign --key "$COSIGN_KEY_FILE" "$ECR_REGISTRY/enterprise-devops/api-gateway@$DIGEST"
        cosign verify --key cosign.pub "$ECR_REGISTRY/enterprise-devops/api-gateway@$DIGEST"
      '''
    }
  }
}
```

This example illustrates the full gate sequence for the gateway image. Expand the loop to all six images and save six SBOMs/signatures. Jenkins must have scanner binaries, a key credential and the AWS ECR permissions. The verification public key `cosign.pub` must be controlled and available to the verification step. Pin tool/container versions in the real pipeline.

## 10. Kubernetes namespace and Pod Security Standards

**Objective:** Apply restricted defaults to the application namespace.  
**Where:** Ubuntu terminal – Kubernetes context for the EKS lab.

**Command 1 – Label namespace for restricted Pod Security Admission**
```bash
kubectl label namespace enterprise pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/audit=restricted pod-security.kubernetes.io/warn=restricted --overwrite
```

**Command 2 – Check namespace labels**
```bash
kubectl get namespace enterprise --show-labels
```

**Impact:** Restricted policy can reject pods that run as root, use host namespaces/paths, request privileged mode or have missing security settings. The Part 2 Helm template already sets `runAsNonRoot`, non-root UID/GID, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, and drops capabilities. Validate the rendered chart before enforcing policy on a live namespace.

**Command 3 – Server-side dry run before production enforcement**
```bash
helm template enterprise-platform ~/enterprise-devops-gitops/helm/enterprise-platform --namespace enterprise | kubectl apply --dry-run=server -f -
```
Expected: admission allows compliant resources. Fix violations in Helm source rather than disabling admission controls.

## 11. ServiceAccounts and RBAC

**Objective:** Give each workload an identity and only grant API permissions when required. The six application containers do not call Kubernetes API; they should not receive a mounted service-account token.  
**Where:** VS Code editor and Kubernetes CLI.

The Part 2 app template uses `automountServiceAccountToken: false`. Keep this setting for all app pods. For an observability operator that needs read-only access, use a distinct service account and namespaced Role.

**File:** `security/kubernetes/rbac-observer.yaml`.
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: platform-observer
  namespace: enterprise
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: platform-observer-readonly
  namespace: enterprise
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services", "endpoints", "events"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets", "statefulsets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: platform-observer-readonly
  namespace: enterprise
subjects:
  - kind: ServiceAccount
    name: platform-observer
    namespace: enterprise
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: platform-observer-readonly
```

**Command 1 – Apply RBAC**
```bash
kubectl apply -f security/kubernetes/rbac-observer.yaml
```

**Command 2 – Inspect permissions**
```bash
kubectl auth can-i list pods -n enterprise --as=system:serviceaccount:enterprise:platform-observer
```
Expected: `yes`.

**Command 3 – Confirm it cannot create deployments**
```bash
kubectl auth can-i create deployments -n enterprise --as=system:serviceaccount:enterprise:platform-observer
```
Expected: `no`.

Never bind a workload service account to `cluster-admin` just to fix a permission error. Grant only the verb/resource/namespace pair the workload needs.

## 12. NetworkPolicies

**Objective:** Define which pods may communicate. This requires a Kubernetes network plugin that enforces NetworkPolicy; confirm EKS VPC CNI network-policy support/configuration for your cluster version before relying on policies. A manifest object alone does not enforce traffic if the CNI does not implement it.

**File:** `security/kubernetes/network-policy.yaml`.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress-and-egress
  namespace: enterprise
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: enterprise
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-apps-to-postgres
  namespace: enterprise
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values: [user-service, product-service, order-service, payment-worker, notification-worker]
      ports:
        - { protocol: TCP, port: 5432 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-gateway-to-api-services
  namespace: enterprise
spec:
  podSelector:
    matchExpressions:
      - key: app.kubernetes.io/name
        operator: In
        values: [user-service, product-service, order-service]
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: api-gateway
      ports:
        - { protocol: TCP, port: 3001 }
        - { protocol: TCP, port: 3002 }
        - { protocol: TCP, port: 3003 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-gateway-egress-to-services
  namespace: enterprise
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: api-gateway
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values: [user-service, product-service, order-service]
      ports:
        - { protocol: TCP, port: 3001 }
        - { protocol: TCP, port: 3002 }
        - { protocol: TCP, port: 3003 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-apps-egress-to-postgres
  namespace: enterprise
spec:
  podSelector:
    matchExpressions:
      - key: app.kubernetes.io/name
        operator: In
        values: [user-service, product-service, order-service, payment-worker, notification-worker]
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - { protocol: TCP, port: 5432 }
```

**Important ingress check:** This baseline does not yet permit external ALB traffic to `api-gateway`. Add a narrowly scoped ingress rule that matches the actual ALB/controller traffic path and your CNI’s source-IP behavior after testing in a non-production cluster. Do not blindly add `0.0.0.0/0`. Apply one policy at a time and keep a recovery path so you do not lock yourself out.

### 12.1 Permit metrics scraping and OTLP export

Part 3 adds a Prometheus `ServiceMonitor` and an OpenTelemetry Collector in the `observability` namespace. The default-deny policy above blocks the required cross-namespace traffic unless it is explicitly allowed.

**File:** `security/kubernetes/observability-network-policy.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scrape
  namespace: enterprise
spec:
  podSelector:
    matchExpressions:
      - key: app.kubernetes.io/name
        operator: In
        values: [api-gateway, user-service, product-service, order-service]
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: observability
      ports:
        - { protocol: TCP, port: 8080 }
        - { protocol: TCP, port: 3001 }
        - { protocol: TCP, port: 3002 }
        - { protocol: TCP, port: 3003 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-apps-egress-to-otel-collector
  namespace: enterprise
spec:
  podSelector:
    matchExpressions:
      - key: app.kubernetes.io/name
        operator: In
        values: [api-gateway, user-service, product-service, order-service]
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: observability
          podSelector:
            matchLabels:
              app: otel-collector
      ports:
        - { protocol: TCP, port: 4318 }
```

This allows pods in the dedicated `observability` namespace to scrape only the application metrics ports. If the namespace is shared, tighten the source with actual Prometheus pod labels after checking `kubectl get pods -n observability --show-labels`. The OTLP rule permits only the four instrumented HTTP services to reach Collector pods on TCP 4318. The Collector Service in Step 19.3 must select pods with `app: otel-collector`.

**Command 1 – Apply the observability-specific policies after the base policy**
```bash
kubectl apply -f security/kubernetes/observability-network-policy.yaml
```

**Command 2 – Inspect all policies**
```bash
kubectl get networkpolicy -n enterprise
```

**Command 3 – Verify metrics targets and Collector ingestion**
Open Prometheus → Status → Targets and confirm the four HTTP service targets are UP. Generate a gateway request and inspect Collector logs for OTLP spans.

**Command 1 – Apply policies after confirming CNI enforcement**
```bash
kubectl apply -f security/kubernetes/network-policy.yaml
```

**Command 2 – Verify objects**
```bash
kubectl get networkpolicy -n enterprise
```

**Command 3 – Test service readiness**
```bash
kubectl get pods -n enterprise
```
```bash
kubectl port-forward -n enterprise service/api-gateway 8083:8080
```
In another terminal, verify `/readyz`. If service communication fails, inspect policy selectors, labels and CNI enforcement before changing the policy.

## 13. Kubernetes Secrets and AWS Secrets Manager

**Objective:** Avoid secrets in Git, container images, Helm values, console output and Jenkins logs.

### Learning environment

Part 2 creates `enterprise-db` in the namespace using `kubectl create secret`. The Secret is outside the GitOps repository. Kubernetes Secrets are base64-encoded data; base64 is not encryption. Enable EKS secret encryption at rest/KMS where appropriate, restrict `get/list/watch` permissions, limit API audit exposure, and rotate credentials.

**Command 1 – Confirm a Secret name without printing its value**
```bash
kubectl get secret enterprise-db -n enterprise
```

**Command 2 – Confirm only key names**
```bash
kubectl get secret enterprise-db -n enterprise -o json | jq -r '.data | keys[]'
```
Do not use `kubectl get secret -o yaml` in a screenshot or ticket because it exposes encoded values.

### Production design

Use AWS Secrets Manager with a dedicated IAM role per workload via EKS Pod Identity or IRSA and an External Secrets Operator / Secrets Store CSI provider. Scope IAM policy to only the named secret ARN, enable rotation and audit access. Do not attach secret-read permission to the whole node role. Follow official EKS IAM and Secrets Manager documentation for the exact integration version.

## 14. Requests, limits and scheduling controls

**Objective:** Prevent a noisy workload from exhausting node capacity.  
**Where:** GitOps Helm chart.

The Part 2 app template begins with conservative example values:
```yaml
resources:
  requests:
    cpu: 50m
    memory: 96Mi
  limits:
    cpu: 500m
    memory: 256Mi
```
These are starting lab values, not a capacity recommendation. Measure actual usage and adjust per service. CPU limits can throttle; memory limit breaches cause OOMKilled. Requests influence scheduling and cluster autoscaler decisions.

**Command 1 – Inspect usage**
```bash
kubectl top pods -n enterprise
```
If `kubectl top` reports Metrics API unavailable, install metrics-server using the EKS-supported approach before using HPA.

**Command 2 – Inspect events and container limits**
```bash
kubectl describe pod POD_NAME -n enterprise
```

**Checkpoint:** Each workload has CPU and memory requests/limits based on measured behavior, not copied blindly.

## 15. Prometheus and Grafana using kube-prometheus-stack

**Objective:** Collect cluster/node/pod metrics and provide dashboards.  
**Where:** Ubuntu terminal – EKS Kubernetes context.

**Cost warning:** This stack consumes memory, CPU and possibly persistent storage. The lab uses single replicas and no PVC for Prometheus/Grafana to reduce spend; data can disappear when pods are recreated. For production, configure retention, persistent storage, backups and HA.

**Command 1 – Create observability namespace**
```bash
kubectl create namespace observability
```

**Command 2 – Add Prometheus Community Helm repository**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```
```bash
helm repo update
```

**File:** `observability/kube-prometheus-values.yaml` in application repository or a dedicated GitOps chart.
```yaml
grafana:
  enabled: true
  persistence:
    enabled: false
  service:
    type: ClusterIP
prometheus:
  prometheusSpec:
    replicas: 1
    retention: 24h
    retentionSize: 2GB
    storageSpec: {}
alertmanager:
  enabled: true
  alertmanagerSpec:
    replicas: 1
    configSecret: alertmanager-config
```

**Command 3 – Install or upgrade chart**
```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace observability \
  --values observability/kube-prometheus-values.yaml
```
Pin the chart release in production using `--version` after checking the current chart compatibility matrix. Save `helm show values` output for the pinned chart as a reviewed artifact before changing custom values.

**Command 4 – Wait for core deployments**
```bash
kubectl get pods -n observability -w
```

**Command 5 – Port-forward Grafana**
```bash
kubectl port-forward -n observability svc/monitoring-grafana 3000:80
```
Open `http://localhost:3000`. Retrieve the initial admin password from the chart-generated Secret only when required and rotate it immediately. Do not share the value in documentation or screenshots.

**Command 6 – Port-forward Prometheus UI**
```bash
kubectl port-forward -n observability svc/monitoring-kube-prometheus-prometheus 9090:9090
```
Open `http://localhost:9090` and query `up`, `kube_pod_status_ready`, `container_cpu_usage_seconds_total` and `container_memory_working_set_bytes`.

## 16. Application metrics with prom-client

**Objective:** Expose request counters, latency histograms and Node process metrics for the four HTTP services.  
**Where:** VS Code editor – application repository.

### 16.1 Add dependency to HTTP service packages

Add `prom-client` to the `dependencies` object in these four files:

- `services/api-gateway/package.json`
- `services/user-service/package.json`
- `services/product-service/package.json`
- `services/order-service/package.json`

**Command – Update package and lock files for each HTTP service**
```bash
for service in api-gateway user-service product-service order-service; do
  npm install --prefix "services/$service" prom-client
done
```

### 16.2 Create metrics module in each HTTP service

Create the following exact same file in each of these paths:

- `services/api-gateway/src/metrics.js`
- `services/user-service/src/metrics.js`
- `services/product-service/src/metrics.js`
- `services/order-service/src/metrics.js`

Full file contents:
```javascript
import client from 'prom-client';

export const registry = new client.Registry();
client.collectDefaultMetrics({ register: registry, prefix: 'nodejs_' });

const requestCounter = new client.Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'route', 'status_code'],
  registers: [registry]
});
const requestDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
  registers: [registry]
});

export function metricsMiddleware(req, res, next) {
  const start = process.hrtime.bigint();
  res.once('finish', () => {
    if (req.path === '/metrics') return;
    const route = req.route?.path ? String(req.route.path) : 'unmatched';
    const labels = { method: req.method, route, status_code: String(res.statusCode) };
    requestCounter.inc(labels);
    const elapsed = Number(process.hrtime.bigint() - start) / 1e9;
    requestDuration.observe(labels, elapsed);
  });
  next();
}

export async function metricsHandler(_req, res) {
  res.set('Content-Type', registry.contentType);
  res.end(await registry.metrics());
}
```

### 16.3 Wire metrics into the four Express apps

For each app `src/index.js`:

1. Add import: `import { metricsMiddleware, metricsHandler } from './metrics.js';`
2. After `app.use(express.json(...))`, add `app.use(metricsMiddleware);`.
3. Add `app.get('/metrics', metricsHandler);` before application routes.
4. Do not expose `/metrics` through a public internet ingress; keep scraping inside the cluster.

### 16.4 Add ServiceMonitor

**File:** `observability/enterprise-services-monitor.yaml`.
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: enterprise-services
  namespace: observability
  labels:
    release: monitoring
spec:
  namespaceSelector:
    matchNames: [enterprise]
  selector:
    matchExpressions:
      - key: app
        operator: DoesNotExist
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
```

The Part 2 Services have no `app` label, so this selector matches the four HTTP Services and may also inspect the database Service (which has a different named port). For stricter selection, add `app.kubernetes.io/part-of: enterprise-platform` to all four HTTP Services in the Helm template and change the selector to `matchLabels: { app.kubernetes.io/part-of: enterprise-platform }`.

**Command 1 – Apply monitor**
```bash
kubectl apply -f observability/enterprise-services-monitor.yaml
```

**Command 2 – Verify scrape targets**
Open Prometheus → Status → Targets and confirm each HTTP service target is UP. If no targets appear, check that the ServiceMonitor CRD exists, `release: monitoring` matches the Helm release selector, Service port is named `http`, and `/metrics` responds. With the Part 3 default-deny NetworkPolicy, add a narrowly scoped allow rule for Prometheus pods in `observability` to scrape port 3001/3002/3003/8080 before expecting targets to work.

## 17. Loki logging

**Objective:** Centralize container logs and query them from Grafana.  
**Where:** Ubuntu terminal and VS Code editor.

For a compact, temporary lab, use the Grafana Loki Helm chart in single-binary mode with local filesystem storage. This is not a highly available production Loki topology; for production use object storage (such as S3), retention/compactor settings, authentication, and a tested scalable deployment mode.

**Command 1 – Add Grafana chart repository**
```bash
helm repo add grafana https://grafana.github.io/helm-charts
```
```bash
helm repo update
```

**File:** `observability/loki-values.yaml`.
```yaml
deploymentMode: SingleBinary
loki:
  auth_enabled: false
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem
    filesystem:
      chunks_directory: /var/loki/chunks
      rules_directory: /var/loki/rules
  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: index_
          period: 24h
singleBinary:
  replicas: 1
  persistence:
    enabled: false
read:
  replicas: 0
write:
  replicas: 0
backend:
  replicas: 0
chunksCache:
  enabled: false
resultsCache:
  enabled: false
gateway:
  enabled: false
```

This values layout follows the single-binary mode pattern; validate it against the exact chart version using `helm show values` and `helm template` before installation. Chart values change across major versions.

**Command 2 – Install Loki**
```bash
helm upgrade --install loki grafana/loki -n observability --values observability/loki-values.yaml
```

**Command 3 – Inspect Loki pods and service**
```bash
kubectl get pods,svc -n observability | grep loki
```

### Log collection with Grafana Alloy

**File:** `observability/alloy-values.yaml`.

```yaml
controller:
  type: daemonset
alloy:
  mounts:
    varlog: true
  configMap:
    create: true
    content: |
      logging {
        level  = "info"
        format = "logfmt"
      }

      discovery.kubernetes "pods" {
        role = "pod"
      }

      loki.source.kubernetes "pods" {
        targets    = discovery.kubernetes.pods.targets
        forward_to = [loki.write.endpoint.receiver]
      }

      loki.write "endpoint" {
        endpoint {
          url       = "http://loki.observability.svc.cluster.local:3100/loki/api/v1/push"
          tenant_id = "local"
        }
      }
```

The Loki service name/port can differ by chart release and deployment mode. Before installing Alloy, run `kubectl get svc -n observability`; edit the URL above to match the actual Loki write endpoint. Do not enable a public Loki service for this lab.

**Command 1 – Inspect the published Alloy chart versions**
```bash
helm search repo grafana/alloy --versions | head -20
```
Choose a chart version compatible with your Kubernetes version, and record it in your change notes.

**Command 2 – Set the selected chart version**
```bash
export ALLOY_CHART_VERSION=YOUR_VERIFIED_ALLOY_CHART_VERSION
```
Replace the placeholder with the exact version selected from Command 1; do not leave it literal.

**Command 3 – Render the chart before installation**
```bash
helm template alloy grafana/alloy --namespace observability --version "$ALLOY_CHART_VERSION" --values observability/alloy-values.yaml > /tmp/alloy-rendered.yaml
```
Inspect `/tmp/alloy-rendered.yaml` for a DaemonSet, least-privilege RBAC and the expected Alloy config. Do not apply if rendering fails.

**Command 4 – Install Alloy**
```bash
helm upgrade --install alloy grafana/alloy --namespace observability --version "$ALLOY_CHART_VERSION" --values observability/alloy-values.yaml
```

**Command 5 – Verify Alloy pods and logs**
```bash
kubectl get pods -n observability -l app.kubernetes.io/name=alloy
```
```bash
kubectl logs -n observability -l app.kubernetes.io/name=alloy --tail=100
```
Expected: Alloy starts without River configuration or Loki push errors. Confirm new application logs arrive in Grafana Explore. Do not run two agents that collect the same log files, or logs will be duplicated.

### Add Loki datasource in Grafana

Grafana → Connections → Data sources → Add data source → Loki. Use the in-cluster Loki service URL discovered by:
```bash
kubectl get svc -n observability | grep loki
```
The URL typically uses service DNS `http://loki.observability.svc.cluster.local:<service-port>`; confirm the actual service name/port from the command, then click **Save & test**.

### Example LogQL queries

```logql
{namespace="enterprise", container="api-gateway"}
```
```logql
{namespace="enterprise"} |= "level":"error"
```
```logql
sum by (pod) (count_over_time({namespace="enterprise"} |= "502" [5m]))
```
Use JSON parsing where log format is JSON; keep labels low-cardinality. Do not label every request with user ID, email, order ID or arbitrary URL.

## 18. Alertmanager and Prometheus alert rules

**Objective:** Alert on symptoms that affect service health, not every transient warning.  
**Where:** VS Code editor and Helm deployment.

**File:** `observability/enterprise-alert-rules.yaml`.
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: enterprise-platform-alerts
  namespace: observability
  labels:
    release: monitoring
spec:
  groups:
    - name: enterprise-platform.rules
      rules:
        - alert: EnterpriseGatewayUnavailable
          expr: up{service=~".*api-gateway.*"} == 0
          for: 2m
          labels:
            severity: critical
            service: api-gateway
          annotations:
            summary: API gateway scrape target is unavailable
            description: Check pod readiness, service endpoints and network policies.
        - alert: EnterpriseHigh5xxRate
          expr: |
            sum(rate(http_requests_total{status_code=~"5.."}[5m]))
            / clamp_min(sum(rate(http_requests_total[5m])), 0.001) > 0.05
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: More than five percent of requests are HTTP 5xx
        - alert: EnterpriseHighP95Latency
          expr: |
            histogram_quantile(0.95,
              sum by (le) (rate(http_request_duration_seconds_bucket[5m]))) > 1
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: P95 HTTP request latency is above one second
        - alert: EnterprisePodRestarting
          expr: increase(kube_pod_container_status_restarts_total{namespace="enterprise"}[15m]) > 3
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: Container restarted more than three times in fifteen minutes
```

**Command 1 – Apply alerts**
```bash
kubectl apply -f observability/enterprise-alert-rules.yaml
```

**Command 2 – Verify Prometheus rule objects**
```bash
kubectl get prometheusrules -n observability
```

### Alertmanager receiver and routing

The chart is configured to read a Secret named `alertmanager-config`. Create the full Alertmanager configuration locally; the file contains a webhook endpoint, so keep it out of Git.

**File:** `security/alertmanager.local.yaml`.

```yaml
global:
  resolve_timeout: 5m
route:
  receiver: lab-webhook
  group_by: [alertname, namespace, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - severity="critical"
      receiver: lab-webhook
      continue: false
    - matchers:
        - severity="warning"
      receiver: lab-webhook
      continue: false
inhibit_rules:
  - source_matchers: [severity="critical"]
    target_matchers: [severity="warning"]
    equal: [alertname, namespace, service]
receivers:
  - name: lab-webhook
    webhook_configs:
      - url: "YOUR_APPROVED_WEBHOOK_RECEIVER_URL"
        send_resolved: true
```

Replace the URL with a receiver you control (for example, a test webhook endpoint). If your provider embeds a token in the URL, treat this entire file as a secret and never commit or print it. Add `security/alertmanager.local.yaml` to the repository `.gitignore`.

**Command 1 – Create/update the Kubernetes Secret without printing its contents**
```bash
kubectl create secret generic alertmanager-config -n observability --from-file=alertmanager.yaml=security/alertmanager.local.yaml --dry-run=client -o yaml | kubectl apply -f -
```

**Command 2 – Apply the Helm values again**
```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack --namespace observability --values observability/kube-prometheus-values.yaml
```

**Command 3 – Confirm Alertmanager rollout**
```bash
kubectl rollout status statefulset/alertmanager-monitoring-kube-prometheus-alertmanager -n observability --timeout=180s
```
Check the actual StatefulSet name with `kubectl get statefulsets -n observability` if the chart release changed it. Use Alertmanager’s UI to inspect routes and send a test alert. A receiver URL without a running endpoint will correctly cause delivery failures; verify the destination and inspect Alertmanager logs rather than assuming notification delivery.

## 19. OpenTelemetry Collector and distributed traces

**Objective:** Propagate trace context across gateway and microservices and export OTLP spans to a collector.  
**Where:** VS Code editor, Docker/Helm and EKS.

### 19.1 Add OpenTelemetry dependencies to each HTTP service

In the four HTTP service directories (`api-gateway`, `user-service`, `product-service`, `order-service`), run:
```bash
for service in api-gateway user-service product-service order-service; do
  npm install --prefix "services/$service" @opentelemetry/sdk-node @opentelemetry/auto-instrumentations-node @opentelemetry/exporter-trace-otlp-http
done
```

This installs compatible current package versions and records exact resolved versions in the lockfiles. Review the `npm install` result and lockfile changes; pin versions with your dependency-update policy rather than inserting an unverified version number from a tutorial.

### 19.2 Create an instrumentation bootstrap

Create the following same file in each HTTP service:

- `services/api-gateway/src/otel.js`
- `services/user-service/src/otel.js`
- `services/product-service/src/otel.js`
- `services/order-service/src/otel.js`

Full file contents:
```javascript
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';

const endpoint = process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT || 'http://otel-collector.observability.svc.cluster.local:4318/v1/traces';
const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({ url: endpoint }),
  instrumentations: [getNodeAutoInstrumentations()]
});
await sdk.start();

export async function shutdownTelemetry() {
  await sdk.shutdown();
}
```

At the very top of each HTTP service entry point (`src/index.js`), before importing/initializing Express or `pg`, add:
```javascript
import './otel.js';
```

For graceful shutdown, import `shutdownTelemetry` and call it after closing the HTTP server/pool in SIGTERM/SIGINT. In ESM, static imports are evaluated before the rest of the module; keep instrumentation startup module first in the entry point and test it locally. For a strict implementation, export and call the SDK shutdown promise from the entry point rather than relying on process exit.

### 19.3 Deploy a basic OpenTelemetry Collector

**File:** `observability/otel-collector.yaml`.
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-collector-config
  namespace: observability
data:
  config.yaml: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318
    processors:
      memory_limiter:
        check_interval: 1s
        limit_mib: 256
      batch: {}
    exporters:
      debug:
        verbosity: basic
    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [debug]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-collector
  namespace: observability
spec:
  replicas: 1
  selector:
    matchLabels: { app: otel-collector }
  template:
    metadata:
      labels: { app: otel-collector }
    spec:
      containers:
        - name: collector
          image: otel/opentelemetry-collector:YOUR_VERIFIED_RELEASE_TAG
          args: ["--config=/etc/otelcol/config.yaml"]
          ports:
            - { name: otlp-grpc, containerPort: 4317 }
            - { name: otlp-http, containerPort: 4318 }
          volumeMounts:
            - { name: config, mountPath: /etc/otelcol }
          resources:
            requests: { cpu: 50m, memory: 96Mi }
            limits: { cpu: 300m, memory: 256Mi }
      volumes:
        - name: config
          configMap: { name: otel-collector-config }
---
apiVersion: v1
kind: Service
metadata:
  name: otel-collector
  namespace: observability
spec:
  selector: { app: otel-collector }
  ports:
    - { name: otlp-grpc, port: 4317, targetPort: 4317 }
    - { name: otlp-http, port: 4318, targetPort: 4318 }
```

Replace `YOUR_VERIFIED_RELEASE_TAG` with a published official Collector release tag after checking upstream releases; use an immutable digest in a production deployment.

**Command 1 – Apply collector**
```bash
kubectl apply -f observability/otel-collector.yaml
```

**Command 2 – Inspect collector logs**
```bash
kubectl logs deployment/otel-collector -n observability --tail=100
```
Expected after test traffic: debug-exporter span records. This proves trace ingestion but does not provide a full trace UI. To search and visualize traces in Grafana, configure a trace backend such as Grafana Tempo or Jaeger and change the Collector exporter to that backend. For production, do not use the debug exporter as a durable trace store.

### 19.4 Trace verification

1. Send a request through the gateway.
2. Inspect Collector logs for spans from the gateway and downstream service.
3. Confirm trace context propagation (`traceparent`) across HTTP requests. If spans appear only for the gateway, ensure auto-instrumentation loads before the HTTP client/Express modules.
4. Record an example trace ID in a sanitized runbook; do not record personal data in span attributes.

## 20. Grafana dashboards

Create dashboards with these panels:

| Dashboard | Panel | PromQL / source | Why it matters |
|---|---|---|---|
| Service overview | Request rate | `sum by (service) (rate(http_requests_total[5m]))` | Traffic trend per service. |
| Service overview | 5xx ratio | `sum(rate(http_requests_total{status_code=~"5.."}[5m])) / clamp_min(sum(rate(http_requests_total[5m])), 0.001)` | User-visible failures. |
| Latency | P95 | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` | Tail latency, not just average. |
| Kubernetes | CPU by pod | `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="enterprise",container!=""}[5m]))` | CPU saturation/throttling investigation. |
| Kubernetes | Memory by pod | `sum by (pod) (container_memory_working_set_bytes{namespace="enterprise",container!=""})` | Memory pressure/OOM risk. |
| Kubernetes | Restarts | `increase(kube_pod_container_status_restarts_total{namespace="enterprise"}[1h])` | Unstable containers. |
| Database | Connection count | Export PostgreSQL metrics with a compatible exporter and scrape it | Pool pressure and DB capacity. |
| Logs | Error events | Loki query `{namespace="enterprise"} |= "level":"error"` | Correlate failures with deployments. |

Add dashboard variables for namespace, service and pod. Use service-level labels; avoid high-cardinality user IDs, order IDs or raw URLs.


## 21. SLI, SLO and error budget

Define service reliability in user-visible terms before selecting alert thresholds.

| Service | SLI | Initial practice SLO | Window |
|---|---|---:|---|
| API Gateway | Successful non-5xx requests / valid requests | 99.5% | 30 days |
| API Gateway | P95 request latency | under 1 second | 30 days |
| Order Service | Order create request success rate (excluding client 4xx) | 99.5% | 30 days |
| Payment Worker | Accepted payment jobs processed within 2 minutes | 99% | 30 days |
| Notification Worker | Notification jobs processed within 5 minutes | 99% | 30 days |
| PostgreSQL | Availability measured by successful readiness checks | 99.5% | 30 days |

These are **learning targets**, not evidence of actual production availability. Calculate the error budget: for a 99.5% SLO over 30 days, allowed unavailability is 0.5% of the window. Track burn rate; alert on fast and slow burn rather than every isolated failure. Exclude invalid client requests only if the exclusion is explicitly defined and consistently measured.

## 22. Load testing

**Objective:** Generate controlled load and observe latency, errors and resource consumption.  
**Where:** Ubuntu terminal – local Compose first; EKS only during a planned, cost-aware window.

Install k6 from Grafana’s official installation instructions and verify `k6 version`.

**File:** `loadtest/orders.js`.
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 5 },
    { duration: '60s', target: 10 },
    { duration: '30s', target: 0 }
  ],
  thresholds: {
    http_req_failed: ['rate<0.05'],
    http_req_duration: ['p(95)<1000']
  }
};

export default function () {
  const response = http.get(`${__ENV.BASE_URL || 'http://localhost:8080'}/api/products`);
  check(response, { 'products returned HTTP 200': (r) => r.status === 200 });
  sleep(1);
}
```

This read-only scenario avoids creating many user/order records. A separate order load test should use a data-seeding setup and clean-up strategy. Never run uncontrolled stress tests against public endpoints or services you do not own.

**Command 1 – Run locally**
```bash
k6 run loadtest/orders.js
```

**Command 2 – Run against EKS port-forward only during the test window**
```bash
BASE_URL=http://localhost:8083 k6 run loadtest/orders.js
```

Interpretation: check request rate, error rate, p50/p95/p99 latency, CPU/memory, PostgreSQL connections, pending queue depth and worker processing time. Stop the test if error rates or resource use rise sharply.

## 23. Horizontal Pod Autoscaler (HPA)

**Objective:** Scale stateless API deployments when CPU demand increases. HPA requires Metrics API and CPU requests on the pods.  
**Where:** VS Code editor and Kubernetes CLI.

**File:** `security/kubernetes/hpa.yaml`.
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-gateway
  namespace: enterprise
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-gateway
  minReplicas: 1
  maxReplicas: 3
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 180
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60
```

**Command 1 – Verify Metrics API**
```bash
kubectl top nodes
```
If not available, install/enable a compatible metrics-server using its official chart/manifest and verify it works.

**Command 2 – Apply HPA**
```bash
kubectl apply -f security/kubernetes/hpa.yaml
```

**Command 3 – Watch HPA**
```bash
kubectl get hpa -n enterprise -w
```

Do not HPA stateful PostgreSQL or background workers blindly. Worker scaling requires queue visibility, concurrency limits and idempotency. HPA does not create EC2 capacity by itself; node capacity/Cluster Autoscaler or Karpenter is a separate cost-bearing component.

## 24. Troubleshooting framework

For every production-style incident, use this order:

1. **Impact and safety:** who is affected, what is failing, when did it start, and whether data may be at risk.
2. **Scope:** one pod/service/availability zone or the whole platform?
3. **Evidence:** preserve timestamps, deployment/image digest, events, logs and metrics before restarting things.
4. **Hypothesis:** one testable root-cause theory at a time.
5. **Mitigation:** restore user-visible service without destroying evidence.
6. **Verification:** smoke test and observe SLIs for a defined period.
7. **Prevention:** code/config/process change, test and owner.

All commands below should be run against the intended Kubernetes context and namespace. Before running `kubectl delete`, `rollout undo`, or changing replicas, verify `kubectl config current-context`.

### 24.1 CrashLoopBackOff

**Symptom:** Pod repeatedly starts and exits.  
**Possible causes:** Startup exception, missing environment variable/Secret, database connection failure, invalid command, permission/readonly filesystem issue, failed liveness probe, memory limit.

**Diagnostic commands**
```bash
kubectl get pods -n enterprise
```
```bash
kubectl describe pod POD_NAME -n enterprise
```
```bash
kubectl logs POD_NAME -n enterprise --previous
```
```bash
kubectl get events -n enterprise --sort-by=.lastTimestamp
```

**Interpretation/root cause:** `--previous` shows the prior crashed container. Look for stack trace, `OOMKilled`, probe failure, `CreateContainerConfigError`, missing Secret key or permission denied. Correlate the first failure time with the latest GitOps revision/image digest.

**Fix:** Correct code/config, Secret key, readiness/liveness timing or measured resource limit. Do not disable liveness probes as a permanent fix. Roll out a new immutable image tag via GitOps.

**Verification:** `kubectl rollout status deployment/DEPLOYMENT -n enterprise`; pod becomes Ready; readiness endpoint and smoke test pass.

**Prevention:** startup tests, config validation, non-root/readonly filesystem tests, resource tuning and alert on restart rate.

**Example incident record:** `INC-001 | Order Service CrashLoopBackOff | Root cause: PGHOST key omitted from environment Secret | Fix: restore key in Secret, restart rollout | Prevention: deployment integration test checks required keys.`

### 24.2 ImagePullBackOff / ErrImagePull

**Symptom:** Pod cannot download container image.  
**Possible causes:** Wrong ECR repository/tag, immutable tag typo, image not pushed, node role lacks ECR read permission, expired/missing registry credentials, network egress failure, architecture mismatch.

**Diagnostic commands**
```bash
kubectl describe pod POD_NAME -n enterprise
```
```bash
aws ecr describe-images --repository-name enterprise-devops/SERVICE --region "$AWS_REGION"
```
```bash
aws eks describe-nodegroup --cluster-name "$CLUSTER_NAME" --nodegroup-name "$NODEGROUP" --region "$AWS_REGION"
```

**Interpretation/root cause:** Event messages distinguish `manifest unknown`, `no basic auth credentials`, `AccessDenied`, DNS/timeout and architecture errors. Compare image tag and digest in GitOps values with ECR.

**Fix:** Push the exact image to the correct ECR repository; fix the GitOps tag; attach `AmazonEC2ContainerRegistryReadOnly` to the node role (Part 2 already does this) or correct network path. Do not make an ECR repository public to bypass access control.

**Verification:** `kubectl rollout status deployment/SERVICE -n enterprise`; confirm pod image and digest.

**Prevention:** CI verifies ECR push before GitOps update, tag is immutable, scan and sign by digest, and node role is tested.

**Example incident record:** `INC-002 | Gateway ImagePullBackOff | Root cause: GitOps tag was not present in ECR | Fix: publish correct image then revert/fix GitOps commit | Prevention: CI checks describe-images before updating GitOps.`

### 24.3 Pending Pod

**Symptom:** Pod remains `Pending`.  
**Possible causes:** Insufficient CPU/memory, unbound PVC, no matching node/zone, taints/tolerations, node affinity, quota or unavailable node group capacity.

**Diagnostic commands**
```bash
kubectl describe pod POD_NAME -n enterprise
```
```bash
kubectl get nodes -o wide
```
```bash
kubectl describe nodes
```
```bash
kubectl get pvc -n enterprise
```
```bash
kubectl get events -n enterprise --sort-by=.lastTimestamp
```

**Interpretation/root cause:** `Insufficient cpu/memory` means requests cannot fit; `unbound immediate PersistentVolumeClaims` points to storage class/CSI; taint/affinity messages point to scheduling constraints.

**Fix:** Right-size requests based on telemetry, add/scale nodes intentionally after cost review, correct storage class/CSI IAM and AZ, or correct selectors/tolerations. Never remove resource requests just to get a pod scheduled.

**Verification:** Pod schedules and becomes Ready; PVC is Bound; `kubectl top nodes` shows healthy headroom.

**Prevention:** capacity planning, HPA plus node autoscaling where appropriate, quota tests and PVC provisioning tests.

**Example incident record:** `INC-003 | PostgreSQL Pending | Root cause: EBS CSI service role missing | Fix: attach scoped EBS CSI role and repair add-on | Prevention: cluster bootstrap checklist verifies CSI pods and test PVC.`

### 24.4 Service connectivity failure

**Symptom:** Gateway returns 502/503 or one service cannot reach another.  
**Possible causes:** wrong Service DNS/port, selector mismatch, no endpoints, readiness failure, NetworkPolicy deny, container listening on loopback only, DNS failure.

**Diagnostic commands**
```bash
kubectl get svc,endpoints -n enterprise
```
```bash
kubectl get pods -n enterprise --show-labels
```
```bash
kubectl describe svc user-service -n enterprise
```
```bash
kubectl logs deployment/api-gateway -n enterprise --tail=100
```
```bash
kubectl exec deployment/api-gateway -n enterprise -- node -e "fetch('http://user-service:3001/readyz').then(r=>console.log(r.status)).catch(e=>{console.error(e);process.exit(1)})"
```

**Interpretation/root cause:** Empty Endpoints indicates labels/readiness issue; DNS `ENOTFOUND` indicates name/network/DNS; timeout may be NetworkPolicy or CNI; connection refused means process is not listening/port mismatch.

**Fix:** Align selectors, service ports and `USER_SERVICE_URL`; bind Express to `0.0.0.0` (the default when no host is passed); repair DNS or narrowly adjust NetworkPolicy.

**Verification:** gateway `/readyz` responds and request path returns expected status.

**Prevention:** service contract/integration tests, chart render tests and NetworkPolicy CI tests.

**Example incident record:** `INC-004 | Gateway cannot reach Product Service | Root cause: Service target port label mismatch | Fix: align named targetPort with container port | Prevention: Helm unit/render validation.`

### 24.5 Ingress / ALB failure

**Symptom:** Ingress has no hostname, ALB targets unhealthy, 404/502 or TLS handshake failure.  
**Possible causes:** controller missing/insufficient IAM, subnet tags, ingress class mismatch, invalid Service target port, security group rules, health path wrong, certificate ARN/region mismatch, DNS not updated.

**Diagnostic commands**
```bash
kubectl describe ingress enterprise-gateway -n enterprise
```
```bash
kubectl logs deployment/aws-load-balancer-controller -n kube-system --tail=200
```
```bash
kubectl get svc,endpoints -n enterprise
```
```bash
aws elbv2 describe-load-balancers --region "$AWS_REGION"
```
```bash
aws elbv2 describe-target-health --target-group-arn YOUR_TARGET_GROUP_ARN --region "$AWS_REGION"
```

**Interpretation/root cause:** Controller logs show IAM/permission or subnet discovery errors; target health reason codes indicate failed health checks or connection issues. Replace `YOUR_TARGET_GROUP_ARN` with the real ARN from AWS CLI/Console, never a guessed value.

**Fix:** Correct dedicated controller IAM, tags, ingress class, port/health path and actual ACM certificate ARN. Update DNS only after ALB is provisioned.

**Verification:** target group health is healthy, TLS cert matches domain and gateway smoke test works via the ALB hostname.

**Prevention:** controller/add-on version matrix, ingress dry-run, certificate expiry monitor and documented cleanup of ALBs.

**Example incident record:** `INC-005 | ALB target unhealthy | Root cause: health-check path pointed to /ready but gateway provides /healthz | Fix: update annotation | Prevention: route and health endpoint contract check.`

### 24.6 High CPU or memory / OOMKilled

**Symptom:** High latency, CPU throttling, container restarts or memory OOM.  
**Possible causes:** hot loop, traffic spike, memory leak, unbounded cache, inefficient query, too-small limits, sidecar overhead.

**Diagnostic commands**
```bash
kubectl top pods -n enterprise --containers
```
```bash
kubectl describe pod POD_NAME -n enterprise
```
```bash
kubectl get events -n enterprise --sort-by=.lastTimestamp
```
```bash
kubectl logs POD_NAME -n enterprise --since=15m
```
Inspect Grafana CPU, memory, request rate, p95 latency and restart dashboards.

**Interpretation/root cause:** `OOMKilled` indicates container exceeded memory limit; sustained CPU at limit with throttling indicates CPU constraint or high work; a sudden change after a deployment suggests regression.

**Fix:** Mitigate traffic, scale stateless replicas if node capacity exists, roll back the regressed version, fix leak/query, then adjust requests/limits based on measured baseline. Scaling pods without enough node capacity does not solve scheduling.

**Verification:** usage returns below SLO threshold, p95 normalizes and no new OOM/restarts occur during observation period.

**Prevention:** load tests, heap profiling, resource dashboards, HPA, capacity planning and release comparison.

**Example incident record:** `INC-006 | User Service OOMKilled | Root cause: response cache grew without bound | Fix: cap cache and deploy new immutable image | Prevention: memory soak test and memory growth alert.`

### 24.7 Database connection failure

**Symptom:** readiness returns 503, APIs return 500, workers cannot process jobs.  
**Possible causes:** wrong `PGHOST`/port/database/user/password, Secret mismatch, DB pod down, PVC full, connection pool exhaustion, DNS issue, security/network policy block.

**Diagnostic commands**
```bash
kubectl get pods,svc,pvc -n enterprise
```
```bash
kubectl logs statefulset/postgres -n enterprise --tail=100
```
```bash
kubectl describe pod postgres-0 -n enterprise
```
```bash
kubectl exec postgres-0 -n enterprise -- sh -c 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```
```bash
kubectl get secret enterprise-db -n enterprise -o json | jq -r '.data | keys[]'
```

**Interpretation/root cause:** `password authentication failed` points to Secret/Postgres password mismatch; `no route/timeout` points to DNS/NetworkPolicy/network; `too many clients` indicates pool/connection pressure; volume errors indicate PVC/space.

**Fix:** Rotate the credential consistently, correct Secret key names, restart pods in controlled order, restore DB availability, reduce connection pool size or increase DB capacity after measurement. Do not print or paste passwords to logs.

**Verification:** PostgreSQL readiness and all app `/readyz` endpoints recover; order smoke test passes.

**Prevention:** secret rotation procedure, DB connection dashboards, pool sizing, backup/restore tests and PVC capacity alerts.

**Example incident record:** `INC-007 | All APIs not ready | Root cause: Secret rotated without restarting DB | Fix: reconcile DB and app credential safely | Prevention: rotation runbook with pre/post connection validation.`

### 24.8 Jenkins pipeline failure

**Symptom:** Pipeline fails in checkout, unit test, scan, Docker build, ECR push, signing or GitOps commit.  
**Possible causes:** missing credential, expired SSO, agent tool missing, dependency lock drift, quality gate failed, Docker permission, ECR tag already exists (immutability), GitOps SSH access missing.

**Diagnostic commands**
```bash
sudo journalctl -u jenkins --since "30 minutes ago" --no-pager
```
```bash
aws sts get-caller-identity
```
```bash
docker version
```
```bash
git ls-remote YOUR_GITOPS_REPO_SSH_URL HEAD
```
Review Jenkins console output for the first failing stage and exact exit code.

**Interpretation/root cause:** `AccessDenied`/expired token is AWS identity; `docker.sock` permission is agent isolation/permissions; tag already exists means immutable tag collision; host-key/SSH errors mean deploy-key setup; scanner fail should be treated as a real gate finding until triaged.

**Fix:** restore short-lived identity or credential, add missing tool to the build agent, fix test/scan finding, generate a unique immutable tag, or repair scoped GitOps deploy key. Avoid storing permanent admin credentials.

**Verification:** rerun the same commit and verify ECR digest, SBOM, signature and GitOps commit.

**Prevention:** agent image as code, credential expiry alerts, unique build tags, Jenkins shared library and CI smoke tests.

**Example incident record:** `INC-008 | Publish stage failed | Root cause: ECR repository immutable tag collision | Fix: add build number to tag | Prevention: assert unique tag before image push.`

### 24.9 Argo CD OutOfSync / Degraded

**Symptom:** Argo CD Application shows OutOfSync, SyncFailed or Degraded.  
**Possible causes:** GitOps YAML invalid, repository auth expired, missing namespace/Secret, Helm render error, admission rejection, image tag missing, drift from manual kubectl changes.

**Diagnostic commands**
```bash
kubectl get applications -n argocd
```
```bash
kubectl describe application enterprise-platform -n argocd
```
```bash
kubectl logs deployment/argocd-repo-server -n argocd --tail=100
```
```bash
kubectl get events -n enterprise --sort-by=.lastTimestamp
```
```bash
helm template enterprise-platform ~/enterprise-devops-gitops/helm/enterprise-platform --namespace enterprise
```

**Interpretation/root cause:** repo-server logs reveal fetch/render failures; Kubernetes events show admission/Secret/image problems; live drift may be a manual edit. Inspect Argo CD diff before syncing.

**Fix:** repair repository credentials/path/branch/chart or missing prerequisite Secret; commit desired-state correction; use sync after reviewing diff. Avoid permanently disabling self-heal/prune to hide a broken GitOps flow.

**Verification:** app becomes Synced/Healthy; workloads Ready; smoke test passes.

**Prevention:** Helm lint/template and Kubernetes server-side dry run in CI; repository credential expiry checks; no manual production changes.

**Example incident record:** `INC-009 | Argo CD Degraded after image update | Root cause: tag absent in ECR | Fix: revert GitOps image tag to last-good immutable digest | Prevention: CI verifies image before commit.`

### 24.10 Deployment rollback

**Symptom:** New version causes elevated 5xx/latency or failing probes.  
**Possible causes:** code regression, config/schema incompatibility, dependency change, image mismatch, resource regression.

**Diagnostic commands**
```bash
kubectl rollout history deployment/api-gateway -n enterprise
```
```bash
kubectl describe deployment/api-gateway -n enterprise
```
```bash
kubectl logs deployment/api-gateway -n enterprise --since=10m
```

**Root cause:** identify the first bad rollout and compare image digest, GitOps commit, config and metrics with last known good. Ensure the database schema remains backwards-compatible.

**Fix – GitOps rollback (preferred):**
```bash
cd ~/enterprise-devops-gitops
```
```bash
git log --oneline -10
```
```bash
git revert BAD_GITOPS_COMMIT_SHA
```
```bash
git push origin main
```
Replace `BAD_GITOPS_COMMIT_SHA` with the actual bad GitOps commit. Argo CD reconciles the previous known-good image tags.

**Emergency manual rollback:**
```bash
kubectl rollout undo deployment/api-gateway -n enterprise
```
This creates temporary live drift. Immediately create a corresponding GitOps revert, otherwise Argo CD may reapply the bad desired state.

**Verification:** rollout complete, desired Git state matches cluster, smoke test passes and SLO indicators stabilize.

**Prevention:** canary/blue-green strategy, compatibility tests, health gate, immutable tags/digests and tested rollback steps.

**Example incident record:** `INC-010 | API Gateway 5xx after release | Root cause: incompatible path rewrite change | Fix: revert GitOps commit to prior image | Prevention: contract test for all gateway routes.`

### 24.11 Backup and restore

**Symptom:** Database loss, accidental deletion, corruption or failed upgrade.  
**Possible causes:** operator error, volume failure, application bug, malicious action, bad migration.

**Diagnostic commands**
```bash
kubectl get pvc -n enterprise
```
```bash
kubectl describe pvc postgres-data-postgres-0 -n enterprise
```
```bash
kubectl logs statefulset/postgres -n enterprise --tail=200
```

**Backup – logical pg_dump from EKS**
```bash
kubectl exec -n enterprise postgres-0 -- sh -c 'export PGPASSWORD="$POSTGRES_PASSWORD"; pg_dump -Fc -U "$POSTGRES_USER" "$POSTGRES_DB"' > enterprise_devops_$(date +%Y%m%d_%H%M%S).dump
```
The dump is saved on the laptop. Protect it as sensitive data; it contains user and order records. Encrypt it and store only in an approved private backup location.

**Restore – test against a separate, empty database first**
```bash
kubectl exec -i -n enterprise postgres-0 -- sh -c 'export PGPASSWORD="$POSTGRES_PASSWORD"; pg_restore --clean --if-exists -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < YOUR_BACKUP_FILE.dump
```
This can overwrite existing database objects/data; run it only against the intended restore target after review. In production restore to a separate database/cluster, validate integrity, then switch traffic deliberately.

**AWS snapshot backup:** For persistent production databases, define a scheduled backup policy and test snapshots/restore. EBS snapshots are chargeable and not an application-consistent PostgreSQL backup unless coordinated with the database; prefer database-native backup plus storage snapshot for layered recovery.

**Verification:** Query table counts, sample records and referential integrity; run the order flow in a restored test environment.

**Prevention:** scheduled encrypted backups, retention, restore drills, RPO/RTO targets and least-privilege deletion rights.

**Example incident record:** `INC-011 | Demo order data deleted | Root cause: lab PVC removed during cleanup | Fix: restored latest validated dump to new volume | Prevention: backup before teardown and explicit PVC deletion approval.`

### 24.12 Incident response and RCA

**Symptom:** Any alert with measurable user impact or risk to data/security.  
**Possible causes:** application defect, infrastructure outage, credential exposure, failed deployment, resource exhaustion, external dependency or operator error.

**Diagnostic commands:** begin with `kubectl get pods -A`, `kubectl get events -A --sort-by=.lastTimestamp`, the relevant service logs, Prometheus/Grafana alerts, Argo CD revision and AWS Health/CloudTrail for infrastructure changes.

**Interpretation/root cause:** distinguish trigger from root cause. Example: a pod restart is a symptom; an unbounded cache or invalid Secret is a cause. Record timeline and supporting evidence.

**Fix:** declare incident severity, assign Incident Commander and service owner, mitigate impact, communicate status, preserve evidence and restore from a known-good state. For suspected credential compromise, revoke/rotate credentials, review CloudTrail, restrict access and follow the organization’s security/legal process.

**Verification:** confirm customer impact is resolved, monitor SLOs, verify no continuing unauthorized access and document all actions.

**Prevention:** blameless post-incident review, action owners/dates, tests, alerts, runbook changes and a follow-up review.

**Example incident record:** `INC-012 | Elevated 5xx for 8 minutes | Timeline: deployment at 10:00, alert at 10:03, rollback at 10:07, SLO recovered at 10:08 | Root cause: missing upstream timeout handling | Prevention: integration test + dependency timeout metric.`

## 25. Production runbook template

Create one markdown runbook per service under `docs/runbooks/`.

**File:** `docs/runbooks/service-unavailable.md`.
```markdown
# Runbook: Service unavailable

## Ownership
- Service owner:
- On-call contact:
- Last reviewed:

## Impact and severity
- User-visible symptom:
- SLI/SLO affected:
- Severity criteria:

## Initial checks
1. Confirm Kubernetes context and region.
2. Check Argo CD Application and last sync revision.
3. Check pod status, events and recent logs.
4. Check readiness/liveness and service endpoints.
5. Check CPU, memory, latency, error rate and dependencies.

## Mitigation
- Safe temporary mitigation:
- Rollback reference:
- Data safety precautions:

## Recovery verification
- Readiness endpoint:
- End-to-end smoke test:
- Metrics to watch and observation duration:

## Escalation
- Escalate to:
- Conditions for escalation:

## Follow-up
- Incident ID:
- Root cause:
- Corrective actions / owners / due dates:
```

## 26. Cost optimization and guardrails

1. Use Docker Compose and kind for daily development; reserve EKS for a planned exercise.
2. Create one node first; scale only after observing scheduling pressure. Do not keep an EKS cluster up overnight unless actively needed.
3. Default `enable_nat_gateway=false` in the Part 2 Terraform file. Enable NAT only after cost review; for production, use private nodes and design controlled egress.
4. Create ALB only while practicing ingress. Delete the Ingress object and confirm the ALB is gone.
5. Keep observability single-replica and ephemeral for lab; production needs persistence, retention and HA, which cost more.
6. Apply ECR lifecycle rules to old image tags, keep required releases and retain SBOM/signature evidence separately.
7. Set CloudWatch log retention and avoid noisy debug logs.
8. Review Cost Explorer and Cost Anomaly Detection after each lab. Budget alarms notify; they do not shut down resources.
9. Tag resources with `Project=enterprise-devops-platform`, `Environment=dev`, `ManagedBy=Terraform`.
10. After lab completion, follow the Part 2 destroy sequence and verify load balancers, NAT gateways, Elastic IPs, EBS volumes and snapshots independently.

## 27. Final AWS cleanup checklist

**Where:** Ubuntu terminal and AWS Console. Confirm the correct context/account first.

**Command 1 – Verify AWS account**
```bash
aws sts get-caller-identity
```

**Command 2 – Verify Kubernetes context**
```bash
kubectl config current-context
```

**Command 3 – Remove Ingress before cluster destroy**
```bash
kubectl delete ingress enterprise-gateway -n enterprise --ignore-not-found
```

**Command 4 – Delete observability Helm releases**
```bash
helm uninstall monitoring -n observability
```
```bash
helm uninstall loki -n observability
```
Remove Alloy/Collector releases if installed. Delete `observability` namespace only after checking no shared tools run there.

**Command 5 – Remove application workloads**
```bash
kubectl delete application enterprise-platform -n argocd --ignore-not-found
```
```bash
kubectl delete namespace enterprise --ignore-not-found
```

**Command 6 – Use Part 2 Terraform destroy plan/apply**
Run `terraform plan -destroy`, inspect `terraform show`, then apply the saved plan. Never destroy shared account resources.

**Command 7 – Verify orphaned AWS resources**
Check EC2 Load Balancers, NAT Gateways, Elastic IPs, EBS Volumes/Snapshots, ECR repositories, CloudWatch log groups and S3 buckets. Remove only project-owned resources after confirming retention requirements.

## 28. Final project documentation

Create these files in the application repository before the interview:

- `README.md`: business problem, architecture, quick start, API endpoints, request flow, build/test commands, known limitations.
- `docs/architecture.md`: component diagram, trust boundaries, ports, data flow and dependency map.
- `docs/adr/0001-local-first-development.md`: why source is laptop-first and cloud is deployment target.
- `docs/adr/0002-gitops-deployment.md`: why Jenkins updates GitOps and Argo CD reconciles cluster state.
- `docs/security-model.md`: IAM, image scan, SBOM, signature verification, RBAC, NetworkPolicy, Secret handling and accepted limitations.
- `docs/observability.md`: metrics, dashboards, logs, traces, SLI/SLO and alert routing.
- `docs/runbooks/`: one runbook per critical symptom.
- `docs/evidence/`: sanitized screenshots and command outputs, no secrets, account IDs or public endpoint details unless intentionally public.

### Evidence checklist

Capture actual outputs, not fabricated screenshots:

- Local `docker compose ps` and smoke-test output.
- Passing unit tests and ESLint output.
- Jenkins pipeline stages and SonarQube quality gate.
- Trivy filesystem and image scan summaries.
- Checkov IaC report.
- SBOM file and image digest.
- Cosign verification output against the same digest.
- EKS pods/Services/Ingress state while cluster exists.
- Argo CD `Synced`/`Healthy` state.
- Grafana dashboard panels and one test alert.
- A documented troubleshooting exercise and rollback record.

Do not state a check passed unless you have the corresponding output. If an optional production-only feature (HA, IRSA/Pod Identity, ACM HTTPS, node autoscaling, external secret rotation) was not completed, list it as future work rather than claiming it is live.

## 29. Resume-ready project description

Use only claims supported by your completed evidence. Example wording after you have actually completed the project:

**Enterprise DevOps Platform – AWS EKS, Terraform, Jenkins and GitOps**

- Built a six-component Node.js microservices application with PostgreSQL and Docker Compose, using health/readiness endpoints, non-root images, graceful shutdown and automated unit/integration checks.
- Provisioned a two-AZ AWS VPC and Amazon EKS environment with Terraform; created immutable Amazon ECR repositories and deployed workloads through Helm and Argo CD GitOps.
- Implemented CI stages for linting, tests, SonarQube quality gates, Trivy vulnerability scanning, Checkov IaC checks, Syft SBOM generation and Cosign image signatures.
- Added Kubernetes RBAC, Secret references, resource requests/limits, Prometheus/Grafana metrics, Loki log aggregation and OpenTelemetry trace collection.
- Practiced production incident runbooks for pod crash loops, image-pull errors, scheduling failures, service/ingress connectivity, database faults, GitOps drift and rollback.

Do not claim production users, real payment processing, an SLA, cost savings, scale or uptime unless measured and independently demonstrable.

## 30. Interview questions to prepare using project evidence

1. Why keep local development separate from EC2? Explain feedback speed, cost, developer workflow and reproducibility.
2. What happens when a client creates an order? Explain gateway routing, DB transaction, stock lock, job enqueue, worker claim and notification.
3. Why use `FOR UPDATE SKIP LOCKED`? Explain concurrent worker job claiming and its limitations.
4. Why use immutable image tags and image digests? Explain avoiding tag mutation and promoting the exact artifact.
5. What is the difference between liveness, readiness and startup probes? Explain restart behavior versus traffic eligibility.
6. How do Terraform state locking and versioning reduce risk? Explain concurrent changes and recovery from accidental state deletion.
7. Why are EKS nodes placed in private subnets in production? Explain NAT/VPC endpoints and reduced direct exposure; describe the temporary public-subnet lab tradeoff honestly.
8. What does Argo CD do when someone manually edits a Deployment? Explain drift detection/self-heal and why Git is the desired-state source.
9. What is the difference between Trivy, Checkov, Syft and Cosign? Explain vulnerabilities, IaC misconfiguration, component inventory and artifact authenticity.
10. Why is a Kubernetes Secret not automatically equivalent to a managed secret vault? Explain base64 representation, access control, encryption at rest and rotation.
11. How do NetworkPolicies work, and why must the CNI enforce them? Explain selectors, ingress/egress and default-deny behavior.
12. What is the difference between an SLI, SLO and SLA? Give an example from gateway latency and success rate.
13. How do you diagnose `CrashLoopBackOff`? Start with previous logs, describe/events, exit code, probes, config and resource limits.
14. Why can HPA show desired replicas above one while pods remain Pending? Explain node capacity, requests, quota and scheduler constraints.
15. What is RPO versus RTO? Describe the backup and restore exercise and measured recovery evidence.
16. Why should Jenkins not deploy by directly applying manifests if Argo CD owns reconciliation? Explain drift and separation of CI artifact creation from CD desired state.
17. What would you improve before calling this production ready? Discuss HA, external secrets, private networking, IRSA/Pod Identity, managed database, backups, autoscaling, alert routing, disaster recovery and security review.

## 31. Part 3 completion checklist

- [ ] SonarQube scans the repository and Jenkins enforces the quality gate.
- [ ] Trivy scans source/dependencies/secrets and final container images.
- [ ] Checkov scans Terraform and rendered Kubernetes manifests.
- [ ] Syft produces SBOMs for immutable images.
- [ ] Cosign signs and verifies the exact ECR image digest.
- [ ] Kubernetes restricted Pod Security labels are tested against rendered pods.
- [ ] Application pods do not mount Kubernetes API tokens unnecessarily.
- [ ] RBAC permissions are verified with `kubectl auth can-i`.
- [ ] NetworkPolicies are only relied upon after confirming CNI enforcement and connectivity tests.
- [ ] Secrets are not in Git or image layers.
- [ ] CPU/memory requests and limits are set and measured.
- [ ] Prometheus/Grafana monitor cluster and application services.
- [ ] Loki receives container logs; Grafana can query them.
- [ ] OpenTelemetry spans arrive at the Collector; a trace backend is configured if visual trace search is required.
- [ ] SLI/SLO definitions and useful alerts exist.
- [ ] Load tests and HPA are tested safely.
- [ ] Runbooks cover all listed failure modes.
- [ ] Backup and restore has been tested against a separate restore target.
- [ ] Rollback and incident/RCA record are complete.
- [ ] AWS resources are cleaned up and billing has been checked.
- [ ] README, diagrams, ADRs, evidence and resume claims match actual implementation.

## Official documentation

- SonarQube Server Docker setup: <https://docs.sonarsource.com/sonarqube-server/latest/setup-and-upgrade/install-the-server/installing-docker/>
- SonarScanner CLI: <https://docs.sonarsource.com/sonarqube-server/latest/analyzing-source-code/scanners/sonarscanner/>
- Trivy installation and usage: <https://trivy.dev/docs/latest/getting-started/installation/> and <https://trivy.dev/docs/latest/getting-started/>
- Checkov installation: <https://www.checkov.io/2.Basics/Installing%20Checkov.html>
- Syft: <https://github.com/anchore/syft>
- Cosign container signing: <https://docs.sigstore.dev/cosign/signing/signing_with_containers/>
- Kubernetes Pod Security Standards: <https://kubernetes.io/docs/concepts/security/pod-security-standards/>
- Kubernetes RBAC: <https://kubernetes.io/docs/reference/access-authn-authz/rbac/>
- Kubernetes NetworkPolicies: <https://kubernetes.io/docs/concepts/services-networking/network-policies/>
- Prometheus: <https://prometheus.io/docs/introduction/overview/>
- kube-prometheus-stack charts: <https://github.com/prometheus-community/helm-charts>
- Grafana Loki: <https://grafana.com/docs/loki/latest/>
- Grafana Alloy: <https://grafana.com/docs/alloy/latest/>
- OpenTelemetry: <https://opentelemetry.io/docs/>
- OpenTelemetry Collector: <https://opentelemetry.io/docs/collector/>
- k6: <https://grafana.com/docs/k6/latest/>
- Kubernetes HPA: <https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/>

---

**Final handoff:** Complete the local workflow first, then run a short AWS integration window. Use actual evidence when describing the project in interviews, and destroy the AWS lab when the exercise is complete.
