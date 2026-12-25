# Multi-Server High Availability DevOps Infrastructure with CI/CD and Monitoring

**Instructor implementation guide \| AWS EC2 \| Ubuntu 24.04 LTS \|
kubeadm \| containerd \| Jenkins \| Prometheus**

> **Lab status and scope:** This is a hands-on reference architecture,
> not a claim that a small, single-region EC2 lab is equivalent to a
> fully resilient production platform. Follow the production notes
> before using the design for business-critical workloads. Cloud prices
> and software versions change; verify them in your AWS account and the
> official documentation before deployment.

## Document conventions

-   **Run on:** identifies the machine where a command is executed.
-   Replace values such as `<AWS_ACCOUNT_ID>`, `<REGION>`, `<NLB_DNS>`,
    `<DOCKERHUB_USER>`, and `<GITHUB_REPOSITORY_URL>` with your own
    values. Do not type the angle brackets.
-   Private IPs below are the planned addresses. Reserve them in EC2
    subnet configuration; do not rely on auto-assigned private
    addresses.
-   Commands are written for `amd64` Ubuntu 24.04 LTS unless stated
    otherwise.
-   The guide pins Kubernetes to the `v1.34` minor package repository as
    an example supported release line. Before a real build, select a
    currently supported minor from the Kubernetes release page and use
    the same minor on every node. Do not mix minor versions casually.
-   The current official Jenkins Linux instructions require Java 21 or
    later; this guide uses OpenJDK 21.
-   Use current stable patch versions from official repositories. Avoid
    copying old tutorial commands that use deprecated `apt-key`,
    Docker's legacy `dockershim`, or unpinned `latest` application
    images.

------------------------------------------------------------------------

# 1. Project overview

## 1.1 Objectives

Build and operate a small multi-server platform that demonstrates:

1.  A Kubernetes cluster bootstrapped with `kubeadm`.
2.  Three control-plane nodes with stacked etcd quorum.
3.  Two worker nodes running containerized workloads.
4.  An internal AWS Network Load Balancer (NLB) for the Kubernetes API
    endpoint.
5.  An independent application ingress path using NGINX Ingress.
6.  A standalone Jenkins controller that checks out source from GitHub,
    builds a container image, pushes it to Docker Hub, and deploys it to
    Kubernetes.
7.  Prometheus metrics collection, Grafana dashboards, and Alertmanager
    notifications.
8.  Operational validation through node failures, pod rescheduling,
    alert testing, and cleanup.

## 1.2 Business use case

Assume a company runs an internal customer portal. Developers merge code
into GitHub. Jenkins tests and packages the application, publishes a
versioned image to Docker Hub, and updates the Kubernetes Deployment.
Kubernetes keeps the requested number of replicas running. NGINX Ingress
routes HTTP traffic to the application Service. Prometheus collects
cluster and application metrics; Grafana displays operational health;
Alertmanager routes actionable alerts.

The same pattern is used for internal portals, APIs, SaaS services, and
microservice platforms. A real production implementation would add
managed secrets, a private image registry, image signing/scanning,
GitOps or deployment approvals, centralized logs, backups, disaster
recovery, and a formal security review.

## 1.3 Why multiple servers?

-   **Three control planes:** Each runs the API server, scheduler,
    controller manager, and one etcd member. Three etcd members tolerate
    one member failure while retaining quorum (2 of 3).
-   **Two workers:** Application pods can be spread across two machines.
    A worker failure does not necessarily stop the service if enough
    replicas remain and the other worker has capacity.
-   **Separate Jenkins host:** CI build activity and Jenkins
    administration are isolated from the Kubernetes control plane. This
    is separation of duties, not Jenkins HA.
-   **Separate load balancers:** The API NLB is a stable TCP endpoint
    for kubelets and administrators. The application NLB is an
    independent ingress endpoint for HTTP/HTTPS.

## 1.4 What is and is not highly available?

  ---------------------------------------------------------------------------------
  Layer                   Lab design                        Failure tolerance /
                                                            limitation
  ----------------------- --------------------------------- -----------------------
  Kubernetes API          Internal NLB across 3             Can route to healthy
                          control-plane targets             API servers. NLB itself
                                                            is AWS-managed, but
                                                            configuration and AZ
                                                            coverage matter.

  etcd                    3 stacked members                 Can tolerate one member
                                                            failure; two
                                                            simultaneous member
                                                            failures lose quorum.

  Worker capacity         2 workers                         One worker can fail
                                                            only if remaining
                                                            worker has enough spare
                                                            CPU/memory and
                                                            storage/network access.

  Sample application      2 replicas with topology spread   Can continue if one
                                                            worker fails, assuming
                                                            both replicas were
                                                            placed separately and
                                                            remaining capacity
                                                            exists.

  Ingress                 NGINX controller replicas on      Two controller pods do
                          workers + application NLB         not guarantee
                                                            independent node
                                                            placement unless
                                                            topology constraints
                                                            are met. NLB targets
                                                            must be healthy.

  Jenkins                 One EC2 instance                  **Not HA.** Jenkins
                                                            downtime pauses
                                                            deployments, not
                                                            already-running app
                                                            pods. Back up
                                                            `$JENKINS_HOME`.

  Monitoring              One                               **Not independent of
                          Prometheus/Grafana/Alertmanager   the cluster.**
                          release in cluster                Cluster-wide failure
                                                            can remove monitoring.
                                                            Production should use
                                                            an external monitoring
                                                            plane.

  Application data        Stateless sample                  No persistent
                                                            application data.
                                                            EBS-backed single-node
                                                            volumes are not
                                                            automatically multi-AZ
                                                            shared storage.
  ---------------------------------------------------------------------------------

## 1.5 Architecture summary

-   One VPC: `10.0.0.0/16`.
-   Three private subnets in three Availability Zones:
    -   AZ-a: `10.0.1.0/24`
    -   AZ-b: `10.0.2.0/24`
    -   AZ-c: `10.0.3.0/24`
-   Public subnets in each AZ for internet-facing NLB and optional NAT
    gateways; private subnets host EC2 servers.
-   Internal NLB listener TCP/6443 -\> target group TCP/6443 -\> three
    control-plane EC2 instances.
-   Internet-facing application NLB listener TCP/80 and TCP/443 -\>
    target group(s) -\> worker NodePorts used by NGINX Ingress.
-   Jenkins is private; administrators reach it through VPN, a bastion,
    or AWS Systems Manager Session Manager. Do not expose SSH or Jenkins
    UI to the entire internet.
-   Nodes communicate using private IPs. Use a private DNS zone or
    `/etc/hosts` only for a small disposable lab.

------------------------------------------------------------------------

# 2. Architecture diagram

## 2.1 Logical architecture

``` mermaid
flowchart TB
  Dev[Developer] --> GH[GitHub repository]
  GH -->|Webhook or SCM polling| J[Jenkins EC2<br/>jenkins-01]
  J -->|Build and test| IMG[Docker image]
  IMG --> DH[Docker Hub]
  J -->|Kubernetes API via private NLB| APINLB[Internal AWS NLB<br/>TCP 6443]
  APINLB --> CP1[k8s-cp-01<br/>API + etcd]
  APINLB --> CP2[k8s-cp-02<br/>API + etcd]
  APINLB --> CP3[k8s-cp-03<br/>API + etcd]

  subgraph VPC["AWS VPC 10.0.0.0/16"]
    subgraph Control["Three AZs - control plane"]
      CP1
      CP2
      CP3
    end
    subgraph Workers["Worker tier"]
      W1[k8s-worker-01]
      W2[k8s-worker-02]
      W1 --- W2
    end
    CP1 --- W1
    CP2 --- W2
    CP3 --- W1
    subgraph K8s["Kubernetes workloads"]
      ING[NGINX Ingress Controller]
      APP1[Sample app pod 1]
      APP2[Sample app pod 2]
      SVC[ClusterIP Service]
      PROM[Prometheus]
      GRAF[Grafana]
      AM[Alertmanager]
      NODE[Node Exporter + kube-state-metrics]
      ING --> SVC
      SVC --> APP1
      SVC --> APP2
      PROM --> NODE
      PROM --> AM
      PROM --> GRAF
    end
    W1 --> K8s
    W2 --> K8s
    APPNLB[Application AWS NLB<br/>80/443 -> worker NodePorts]
    APPNLB --> ING
    J
  end
  User[Browser / API client] --> APPNLB
  AM --> Notify[Email / webhook receiver]
```

## 2.2 Request and deployment flows

**Application request:** Browser -\> application NLB -\> worker NodePort
-\> NGINX Ingress Controller -\> Kubernetes Service -\> one ready
application pod.

**CI/CD:** GitHub commit -\> Jenkins checkout -\> unit test -\> Docker
build -\> Docker Hub push -\> Jenkins authenticates to Kubernetes API
through API NLB -\> Deployment image update -\> scheduler places pods
-\> readiness probe passes -\> Service endpoints update.

**Monitoring:** Prometheus scrapes kube-state-metrics, node-exporter,
application metrics, and Kubernetes component targets. Alert rules
evaluate time series. Alertmanager groups and routes firing alerts.
Grafana queries Prometheus for dashboards.

**Control plane:** `kubectl`, kubelets, and Jenkins connect to the
stable API NLB DNS name on TCP/6443. The NLB forwards traffic to healthy
control-plane targets.

------------------------------------------------------------------------

# 3. Infrastructure requirements

## 3.1 AWS resource inventory

  --------------------------------------------------------------------------
  Resource                         Count Suggested          Purpose
                                         configuration      
  ---------------- --------------------- ------------------ ----------------
  VPC                                  1 `10.0.0.0/16`      Private network
                                                            boundary

  Public subnets                       3 One per AZ         NLB nodes; NAT
                                                            if used

  Private subnets                      3 One per AZ         EC2 servers

  Internet Gateway                     1 Attached to VPC    Public NLB / NAT
                                                            egress

  NAT Gateway                       1--3 Optional           Private-node
                                                            outbound
                                                            internet

  Route tables                        2+ Public and private Routing

  EC2                                  3 `t3.medium`        Kubernetes API +
  control-plane                          minimum lab;       etcd
                                         `t3.large`         
                                         preferred          

  EC2 workers                          2 `t3.large` lab; 4  Workloads
                                         vCPU/8--16 GiB     
                                         preferred          

  EC2 Jenkins                          1 `t3.medium`        CI/CD
                                         minimum;           
                                         `t3.large` for     
                                         builds             

  EBS volumes                          6 gp3, 30--50 GiB    OS/container
                                         each               images/logs

  Internal NLB                         1 TCP/6443           Kubernetes API
                                                            HA endpoint

  Application NLB                      1 TCP/80, TCP/443    Application
                                                            entry point

  Target groups                       2+ API 6443; ingress  NLB routing
                                         NodePorts          

  Security groups                Several Least privilege    Traffic
                                                            filtering

  Elastic IPs                   Optional For NAT gateways   Stable NAT
                                                            egress

  Route 53 records              Optional Private/public DNS Friendly names

  CloudWatch /               Recommended Standard           AWS-side
  CloudTrail                             monitoring/audit   visibility
  --------------------------------------------------------------------------

**Availability Zones:** Verify that the selected instance type is
available in all three chosen AZs in the selected region. For a training
lab, all three subnets must be in the same VPC and region.

## 3.2 Instance sizing

The following is a lab starting point, not a production sizing exercise.

  -----------------------------------------------------------------------------
  Host                  Lab size                Suggested disk Notes
  --------------------- ---------------- --------------------- ----------------
  `k8s-cp-01..03`       `t3.medium` (2         40 GiB gp3 each Tight once
                        vCPU, 4 GiB)                           monitoring is
                                                               installed; use 8
                                                               GiB RAM for
                                                               serious labs.

  `k8s-worker-01..02`   `t3.large` (2          50 GiB gp3 each 4 GiB worker
                        vCPU, 8 GiB)                           nodes are too
                                                               small for app +
                                                               ingress +
                                                               monitoring.

  `jenkins-01`          `t3.medium` (2              50 GiB gp3 Builds may need
                        vCPU, 4 GiB)                           more RAM/disk;
                                                               use `t3.large`
                                                               for class
                                                               cohorts.
  -----------------------------------------------------------------------------

A more comfortable instructor environment is 3 x 4-vCPU/8-GiB control
planes, 2 x 4-vCPU/16-GiB workers, and Jenkins 2--4 vCPU/8 GiB. Select
an EC2 family based on region availability, CPU architecture, workload,
and budget. T-family instances are burstable; sustained CPU loads may
incur surplus-credit charges or throttling depending on credit mode.

## 3.3 Cost estimate and cost controls

**Do not treat any number in this section as a quote.** AWS prices vary
by region, date, instance family, purchase option, tenancy, data
transfer, and usage. Use the AWS Pricing Calculator for the exact region
and configuration before launching.

A simple always-on estimate for the six-node lab plus Jenkins:

-   3 x `t3.medium` control plane
-   2 x `t3.large` workers
-   1 x `t3.medium` Jenkins
-   290 GiB total gp3 storage (3 x 40 + 2 x 50 + 1 x 50)
-   Two NLBs, their hours and capacity-unit/LCU charges
-   NAT gateway hours and processed data if used
-   Public IPv4 addresses, snapshots, CloudWatch, data transfer, and
    taxes

Illustrative compute arithmetic using the public AWS US-East-1 reference
prices visible on AWS's T3 page (not India pricing): `t3.medium`
\$0.0418/hour and `t3.large` \$0.0835/hour. At 730 hours:
`4 x medium + 2 x large` = approximately `$365/month` compute. This is
only a reference calculation; it excludes EBS, load balancers, NAT,
IPv4, transfer, snapshots, taxes, and region price differences. **Check
ap-south-1 (Mumbai) rates directly.**

Cost-saving actions: 1. Build the lab only for scheduled class hours.
Stop EC2 instances when idle; stopped EC2 compute is not billed, but EBS
volumes, snapshots, Elastic IP/public IPv4 allocations, NLBs, NAT
gateways, and some other resources may continue to incur charges. 2.
Delete NLBs and NAT gateways when not in use. 3. Use one NAT gateway for
a short lab if you accept a single-AZ egress dependency. Production
should design resilient egress per AZ or use VPC endpoints where
suitable. 4. Avoid an internet-facing bastion; use Systems Manager
Session Manager where possible. 5. Set AWS Budgets and billing alerts
before deployment. 6. Set EBS volume sizes deliberately and remove
unused snapshots. 7. Use a local workstation / single EC2 instance for a
cheaper non-HA Kubernetes exercise.

**Low-cost learning alternative:** One `t3.large` EC2 instance running a
single-node kubeadm cluster or a local multipass/VirtualBox cluster is
useful for learning commands, but it does not teach genuine multi-node
HA. A three-control-plane/two-worker lab should be launched only for the
specific training window. Do not label a one-node lab as HA.

## 3.4 Networking and addressing

VPC: `10.0.0.0/16`

  AZ     Private subnet   Server IPs
  ------ ---------------- --------------------------
  AZ-a   `10.0.1.0/24`    CP1 `.11`, worker1 `.21`
  AZ-b   `10.0.2.0/24`    CP2 `.11`, worker2 `.21`
  AZ-c   `10.0.3.0/24`    CP3 `.11`, Jenkins `.31`

Reserve the IP addresses through EC2 network interface/private IP
configuration. The table is an address plan, not a substitute for
configuring the ENIs.

Kubernetes values: - API endpoint: `<INTERNAL_API_NLB_DNS>:6443` - API
server port: `6443/TCP` - Pod CIDR: `10.244.0.0/16` - Service CIDR:
`10.96.0.0/12` - Flannel default network: `10.244.0.0/16` - Ingress
NodePorts used below: `30080/TCP` and `30443/TCP`

Do not overlap VPC, Pod, Service, office VPN, or peered-network CIDRs.

## 3.5 Security group matrix

Create separate security groups and use SG-to-SG references rather than
opening node ports to the world.

  -----------------------------------------------------------------------
  Source            Destination       Protocol/port     Reason
  ----------------- ----------------- ----------------- -----------------
  Admin VPN /       Jenkins SG        TCP/22 or SSM     Admin access
  trusted admin IP                    only; TCP/8080    
                                      via VPN           

  Admin VPN /       Control-plane SG  TCP/22 or SSM     SSH
  trusted admin IP                    only              administration

  Jenkins SG        API NLB SG /      TCP/6443          Kubernetes API
                    control-plane SG                    

  API NLB SG        Control-plane SG  TCP/6443          API forwarding

  Control-plane SG  Control-plane SG  TCP/2379-2380     etcd peer/client

  Control-plane SG  Control-plane     TCP/10250         Kubelet
                    SG + worker SG                      

  Control-plane SG  Control-plane SG  TCP/10257, 10259  Controller
                                                        manager /
                                                        scheduler
                                                        (normally local;
                                                        restrict as
                                                        appropriate)

  Worker SG         Control-plane SG  TCP/6443          kubelet API
                                                        client

  Worker SG         Worker SG         UDP/8472          Flannel VXLAN
                                                        backend

  Worker SG         Worker SG         TCP/10250         kubelet / metrics
                                                        access

  Application NLB   Worker SG         TCP/30080,        Ingress NodePorts
  SG                                  TCP/30443         

  Internet /        Application NLB   TCP/80, TCP/443   Web traffic
  approved client                                       
  ranges                                                

  Nodes             Internet via NAT  TCP/443, DNS, NTP Package/image
                    / endpoints                         downloads

  Prometheus pods   Nodes and API     Chart-dependent   Metrics
                                      scrape ports      
  -----------------------------------------------------------------------

Kubernetes commonly uses TCP/6443, TCP/2379-2380, TCP/10250, TCP/10257,
TCP/10259, worker TCP/10256, and NodePort TCP/UDP 30000-32767. Flannel
VXLAN normally requires UDP/8472 between nodes. Confirm the exact CNI
backend and ports for the selected release.

**Important:** AWS security groups are stateful. Network ACLs are
stateless and need return-path ephemeral ports. Do not create broad
`0.0.0.0/0` inbound rules for etcd, kubelet, SSH, Jenkins, or NodePorts.

## 3.6 AWS load balancer configuration

### API NLB

Create an **internal** Network Load Balancer in the three public/private
routing zones as appropriate for your design (internal NLB subnets
should be private). Configure:

-   Listener: TCP/6443
-   Target group: TCP, target type `instance` or `ip`, port 6443
-   Register: `k8s-cp-01`, `k8s-cp-02`, `k8s-cp-03`
-   Health check: TCP/6443 initially; use a carefully designed HTTPS
    health check only if its path and certificate behavior are
    confirmed.
-   Cross-zone load balancing: enable for consistent distribution across
    healthy AZ targets, understanding the related data-transfer/LCU
    implications.
-   Preserve a stable DNS endpoint. Use the NLB DNS name in `kubeadm`
    configuration.

A TCP health check proves that the port accepts connections, not that
every API operation succeeds. Monitor API readiness separately.

### Application NLB

Create a separate internet-facing NLB (or internal NLB for internal-only
applications):

-   Listener TCP/80 -\> worker target group TCP/30080
-   Listener TCP/443 -\> worker target group TCP/30443
-   Target type `instance`; register both worker EC2 instances.
-   Health checks should target the ingress controller's configured
    health endpoint/NodePort. For the simple lab, TCP checks can be used
    but are weaker than HTTP readiness checks.
-   Enable cross-zone balancing if desired.
-   Configure DNS and TLS. For production, terminate TLS at the NLB with
    a TLS listener and ACM certificate, or use a TCP pass-through design
    with TLS at NGINX; choose one and document certificate ownership.
    The sample below assumes TLS termination at NGINX and TCP/443
    pass-through.

**Ingress controller dependency:** Configure NGINX Ingress as a
DaemonSet or Deployment that exposes the fixed NodePorts 30080/30443 on
worker nodes. The guide uses a Helm-installed controller with
`hostNetwork: false` and NodePort Service. Confirm that the chart's
Service ports are set to the selected NodePorts before creating the
target group.

------------------------------------------------------------------------

# 4. Server preparation

## 4.1 SSH and administration

Preferred administration: 1. Attach an IAM instance profile with the
minimum Systems Manager permissions. 2. Ensure SSM Agent is installed
and the instance can reach Systems Manager endpoints through NAT or VPC
endpoints. 3. Use Session Manager for shell access. 4. If SSH is used,
restrict TCP/22 to a trusted VPN or fixed admin IP and use an Ed25519
key pair.

Example SSH from an administrator workstation:

``` bash
chmod 400 devops-lab.pem
ssh -i devops-lab.pem ubuntu@<PUBLIC_BASTION_OR_ALLOWED_IP>
```

Private nodes should not have public IP addresses. Connect through SSM,
VPN, or a hardened bastion. Never copy private keys into GitHub or
Jenkins job logs.

## 4.2 Common preparation on all six Kubernetes nodes

Run the following on **CP1, CP2, CP3, worker1, worker2**. Run the first
command block after connecting as the `ubuntu` user.

``` bash
sudo hostnamectl set-hostname <HOSTNAME>
sudo apt-get update
sudo apt-get install -y ca-certificates curl gpg apt-transport-https \
  software-properties-common chrony jq net-tools socat conntrack ipset
sudo systemctl enable --now chrony
timedatectl status
```

Replace `<HOSTNAME>` with the exact hostname from the IP table.
`hostnamectl` sets the persistent host name. `chrony` maintains clock
synchronization, which is important for TLS certificates, logs, and
distributed systems.

Configure host resolution on all nodes:

``` bash
sudo tee -a /etc/hosts >/dev/null <<'EOF'
10.0.1.11 k8s-cp-01
10.0.2.11 k8s-cp-02
10.0.3.11 k8s-cp-03
10.0.1.21 k8s-worker-01
10.0.2.21 k8s-worker-02
10.0.3.31 jenkins-01
EOF
```

For production, use private Route 53 DNS rather than hand-maintained
`/etc/hosts`. Confirm:

``` bash
hostnamectl
getent hosts k8s-cp-01 k8s-cp-02 k8s-cp-03
timedatectl
```

Expected: the configured hostname is displayed, each hostname resolves
to the private IP in the plan, and `System clock synchronized: yes`
appears after time sync completes.

## 4.3 Disable swap and load kernel modules

Run on all Kubernetes nodes:

``` bash
sudo swapoff -a
sudo sed -i.bak '/\sswap\s/s/^/#/' /etc/fstab

cat <<'EOF' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<'EOF' | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
swapon --show
lsmod | grep -E 'overlay|br_netfilter'
```

Expected: `swapon --show` returns no active swap devices; `lsmod` lists
both modules. Kubernetes kubelet normally expects swap disabled unless
the cluster is deliberately configured for supported swap behavior.

## 4.4 Verify host resources and connectivity

Run on all nodes:

``` bash
free -h
df -h /
ip -br address
ip route
curl -I https://registry.k8s.io
```

Check that the correct private IP is assigned, disk is not full, and
outbound access to required registries/package repositories is
available. If nodes have no direct internet access, configure NAT or the
required VPC endpoints/mirrors.

## 4.5 Jenkins host preparation

Run on **jenkins-01 only**:

``` bash
sudo hostnamectl set-hostname jenkins-01
sudo apt-get update
sudo apt-get install -y fontconfig openjdk-21-jre git curl wget unzip jq
java -version
git --version
```

Expected Java output should report OpenJDK 21. Jenkins is a separate
host and does not join the Kubernetes cluster.

------------------------------------------------------------------------

# 5. Kubernetes cluster setup

## 5.1 Version strategy

Kubernetes packages are published per minor version through
`pkgs.k8s.io`. Select a currently supported minor and use the same minor
repository on all five nodes. The commands below use `v1.34` as the
example repository path. If the current support matrix has moved,
replace `v1.34` consistently with the chosen supported minor. Do not
blindly use `stable` for a multi-node class because nodes may install
different minor versions on different days.

Official install reference:
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

## 5.2 Install containerd on all Kubernetes nodes

This guide uses Ubuntu's `containerd` package where available. If the
Ubuntu repository's version is unsuitable, use the official containerd
packages/binaries and pin the selected version consistently.

``` bash
sudo apt-get update
sudo apt-get install -y containerd
containerd --version
```

Generate a default configuration:

``` bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
```

Set the systemd cgroup driver and ensure the CRI plugin is enabled.
Inspect the config before editing:

``` bash
sudo grep -n 'SystemdCgroup\|disabled_plugins' /etc/containerd/config.toml
```

For containerd 1.x, the runc options are usually under
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]`.
For containerd 2.x, the plugin configuration path may be different. Use
the matching official configuration documentation and verify the exact
path for the installed major version. For the common containerd 1.x
layout:

``` bash
sudo sed -i \
  's/SystemdCgroup = false/SystemdCgroup = true/' \
  /etc/containerd/config.toml
```

If `disabled_plugins` includes `"cri"`, remove that entry. Do not remove
unrelated plugin settings.

``` bash
sudo systemctl enable --now containerd
sudo systemctl restart containerd
sudo systemctl status containerd --no-pager
sudo ctr plugins ls | grep -i cri
```

Expected: containerd is `active (running)` and the CRI plugin is `ok`.
If `cri` is disabled or not listed, kubelet will fail to connect to the
runtime.

Create a CRI socket reference used later: - containerd socket:
`unix:///run/containerd/containerd.sock`

## 5.3 Install kubeadm, kubelet, kubectl

Run on all five Kubernetes nodes. The repository keyring and source list
use the official per-minor package repository:

``` bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable kubelet
kubeadm version
kubelet --version
kubectl version --client
```

Expected: all nodes show the same Kubernetes minor version. `kubelet`
may restart repeatedly before `kubeadm init`/`join`; that is expected on
an uninitialized node. Package holds prevent an unattended minor-version
upgrade. During planned upgrades, unhold, upgrade in the documented
order, and hold again.

## 5.4 Configure API NLB before initializing the cluster

Create the internal API NLB and target group as described in Section
3.6. Register CP1, CP2, and CP3 on port 6443. It is normal for health
checks to fail before API servers are initialized.

On **CP1**, test DNS and network path:

``` bash
nc -zv -w 2 <INTERNAL_API_NLB_DNS> 6443
```

A connection refusal before API initialization can be expected. A
timeout indicates routing, security-group, NACL, target, or NLB
configuration problems. Resolve timeouts before continuing.

## 5.5 Create kubeadm configuration and initialize CP1

On **CP1 (`10.0.1.11`)**, create `/root/kubeadm-config.yaml`. Replace
`<INTERNAL_API_NLB_DNS>` with the NLB DNS name. Do not use a made-up IP
or a public NLB address.

``` yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.34.0
controlPlaneEndpoint: "<INTERNAL_API_NLB_DNS>:6443"
networking:
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
apiServer:
  certSANs:
    - "<INTERNAL_API_NLB_DNS>"
    - "10.0.1.11"
    - "10.0.2.11"
    - "10.0.3.11"
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
```

**Version note:** `kubeadm.k8s.io/v1beta4` is supported by newer kubeadm
releases. If the selected Kubernetes minor's kubeadm does not support
this API version, use the configuration API documented for that exact
release (`kubeadm config print init-defaults` and official kubeadm API
docs). The `kubernetesVersion` patch must be available in the selected
repository. Verify available versions using `apt-cache madison kubeadm`
and choose a matching Kubernetes patch. The following command assumes
the configured version is installed/available:

``` bash
sudo kubeadm config images pull --config /root/kubeadm-config.yaml
sudo kubeadm init --config /root/kubeadm-config.yaml --upload-certs
```

`kubeadm init` pulls control-plane images, creates the CA and
certificates, bootstraps the first API server and local etcd member, and
prints join commands. Save the output securely. The `--upload-certs` key
expires after a limited period (normally two hours); do not publish it
in notes, source control, or chat.

Expected final output includes: -
`Your Kubernetes control-plane has initialized successfully!` -
Instructions to configure `kubectl`. - A
`kubeadm join ... --control-plane --certificate-key ...` command. - A
worker `kubeadm join ...` command.

Store join commands in a protected password manager or encrypted admin
notes. Do not put bootstrap tokens in GitHub.

Configure kubectl on CP1:

``` bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
kubectl get nodes
```

Expected: CP1 is `NotReady` until the CNI is installed.

## 5.6 Install Flannel CNI

Run from **CP1**:

``` bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

This applies the published Flannel manifest. The cluster Pod CIDR must
match the manifest's default `10.244.0.0/16`. If you changed the Pod
CIDR, download the release manifest, change its network CIDR, inspect
it, then apply it.

Verify:

``` bash
kubectl get pods -n kube-flannel -o wide
kubectl get nodes -o wide
```

Expected: Flannel pods become `Running`, and CP1 eventually becomes
`Ready`. Flannel's VXLAN backend commonly requires UDP/8472 between all
nodes. If the node remains `NotReady`, inspect `kubectl describe node`,
Flannel pod logs, and security groups.

## 5.7 Join CP2 and CP3 as control planes

Run the exact control-plane join command printed by `kubeadm init` on
**CP2**, then repeat on **CP3**. Example structure only:

``` bash
sudo kubeadm join <INTERNAL_API_NLB_DNS>:6443 \
  --token <BOOTSTRAP_TOKEN> \
  --discovery-token-ca-cert-hash sha256:<CA_CERT_HASH> \
  --control-plane \
  --certificate-key <CERTIFICATE_KEY>
```

Use the real token, hash, and certificate key generated by your cluster.
Do not reuse placeholders literally. Join one control-plane node at a
time and wait for it to become healthy before joining the next.

On CP1:

``` bash
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get pods -n kube-flannel -o wide
```

Expected: three control-plane nodes eventually show `Ready`. Each should
have an etcd pod. Check etcd health using the static pod and kubeadm's
documented procedures; do not delete etcd data directories to fix
membership problems.

## 5.8 Join worker nodes

Run the worker join command from `kubeadm init` on **worker1** and
**worker2**:

``` bash
sudo kubeadm join <INTERNAL_API_NLB_DNS>:6443 \
  --token <BOOTSTRAP_TOKEN> \
  --discovery-token-ca-cert-hash sha256:<CA_CERT_HASH>
```

On CP1:

``` bash
kubectl get nodes -o wide
```

Expected: five nodes, all `Ready`. If the bootstrap token expired,
create a new one on CP1:

``` bash
sudo kubeadm token create --print-join-command
```

This prints a new worker join command. To add a control-plane node
later, upload certificates again with
`kubeadm init phase upload-certs --upload-certs` and use the newly
printed certificate key.

## 5.9 Validate cluster health

Run on CP1:

``` bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl get componentstatuses 2>/dev/null || true
kubectl get --raw='/readyz?verbose'
```

`componentstatuses` is deprecated/removed in recent Kubernetes versions;
use API readiness, node readiness, control-plane pods, and etcd health
checks instead.

Useful etcd pod inspection:

``` bash
kubectl -n kube-system get pods -l component=etcd -o wide
kubectl -n kube-system logs etcd-k8s-cp-01 --tail=50
```

Pod names are normally `etcd-<hostname>`. Use the actual pod name
returned by `kubectl get pods`.

## 5.10 Install Helm

Run on CP1 (or a secured admin workstation with kubeconfig). Use the
official Helm installation procedure and verify the binary
checksum/signature for the selected release.

Example package-manager installation on Ubuntu is convenient for a lab,
but production build automation should pin and verify an exact Helm
release:

``` bash
sudo snap install helm --classic
helm version
```

If Snap is not approved in your environment, install a verified binary
from the official Helm release distribution. Do not download an
arbitrary third-party binary.

## 5.11 Install NGINX Ingress Controller with fixed NodePorts

For this design, the application NLB forwards to worker NodePorts 30080
and 30443. Use the official ingress-nginx Helm chart and pin a chart
version after checking its compatibility matrix.

``` bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
kubectl create namespace ingress-nginx
```

Create `ingress-nginx-values.yaml`:

``` yaml
controller:
  replicaCount: 2
  ingressClassResource:
    name: nginx
    enabled: true
    default: true
  ingressClass: nginx
  service:
    type: NodePort
    nodePorts:
      http: 30080
      https: 30443
  admissionWebhooks:
    enabled: true
  metrics:
    enabled: true
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          topologyKey: kubernetes.io/hostname
          labelSelector:
            matchLabels:
              app.kubernetes.io/component: controller
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi
```

Install using a chart version selected from the chart's current release
page:

``` bash
helm search repo ingress-nginx/ingress-nginx --versions | head
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --version <CHART_VERSION> \
  -f ingress-nginx-values.yaml
kubectl get pods -n ingress-nginx -o wide
kubectl get svc -n ingress-nginx
```

Verify that the Service reports NodePorts 30080 and 30443. Register both
worker instances in the application NLB target groups. NodePort
forwarding is available on nodes, but only open the ports from the
application NLB security group. The controller pods should be spread
across worker nodes; with only two workers, verify placement explicitly.

------------------------------------------------------------------------

# 6. Jenkins CI/CD setup

## 6.1 Install Jenkins on its own server

Run on **jenkins-01**. Jenkins LTS instructions and Java requirements
can change; use the current official Debian/Ubuntu repository
instructions.

``` bash
sudo apt-get update
sudo apt-get install -y fontconfig openjdk-21-jre curl
java -version
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list >/dev/null
sudo apt-get update
sudo apt-get install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

If the Jenkins signing-key URL changes, follow the current official
Jenkins Linux page rather than disabling signature verification.

Read the initial unlock password on the Jenkins server:

``` bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open `http://<JENKINS_PRIVATE_IP>:8080` only through VPN, SSM port
forwarding, or a trusted internal route. Complete the setup wizard,
install suggested plugins, and create a named administrator account. Do
not leave the initial admin account/password in use.

## 6.2 Install Docker Engine and CLI for image builds

A Jenkins controller should ideally not run arbitrary builds with
privileged Docker access. Production recommendation: use ephemeral
isolated build agents or rootless BuildKit/kaniko and a separate
deployment agent. For this teaching lab, install Docker Engine on
Jenkins and explicitly understand the risk: membership in the `docker`
group is effectively root-level access.

Follow Docker's official Ubuntu repository instructions. After adding
Docker's signing key and apt repository, install:

``` bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
docker version
```

Do not add untrusted users to the `docker` group. For the lab, Jenkins'
service account needs Docker access:

``` bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

A service restart is required for the new supplementary group to apply.
Validate with a controlled Jenkins job. If using a remote build agent,
install Docker/BuildKit on the agent instead and keep the controller
isolated.

## 6.3 Install kubectl on Jenkins

Use the same Kubernetes minor client version as the cluster:

``` bash
K8S_MINOR=v1.34
curl -fsSLo kubectl https://dl.k8s.io/release/${K8S_MINOR}.0/bin/linux/amd64/kubectl
curl -fsSLo kubectl.sha256 https://dl.k8s.io/release/${K8S_MINOR}.0/bin/linux/amd64/kubectl.sha256
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
rm -f kubectl kubectl.sha256
```

For production, select a current patch release and verify the
checksum/signature against the official release metadata. The example
uses the `.0` patch for readability; choose a patch version compatible
with the API server.

## 6.4 Jenkins plugins

Install/verify: - Pipeline - Git - GitHub - Credentials Binding - Docker
Pipeline (optional; direct shell commands are used below) - SSH Agent
(only if a separate SSH-based agent is used) - Workspace Cleanup -
Timestamper - Configuration as Code (recommended for repeatable
controller configuration)

Avoid installing unmaintained plugins just because a tutorial lists
them. Keep Jenkins core and plugins updated.

## 6.5 GitHub and Docker Hub credentials

Create: 1. GitHub repository containing the sample application. 2.
GitHub webhook secret if using webhooks. 3. Docker Hub access token with
minimum repository permissions. 4. Jenkins credentials: - ID:
`dockerhub-creds`, kind: Username with password; username = Docker Hub
username; password = access token. - ID: `kubeconfig-deploy`, kind:
Secret file; file = a restricted kubeconfig described below. - ID:
`github-webhook-secret` only if the chosen webhook plugin/integration
requires it.

Never put credentials in a Jenkinsfile, GitHub repository, Dockerfile,
shell command literal, or build log. Use Jenkins Credentials and bind
them only for the relevant stage.

## 6.6 Create a restricted Kubernetes deployment identity

Do not give Jenkins the cluster-admin kubeconfig. Create a dedicated
namespace and service account on **CP1**:

``` bash
kubectl create namespace demo
kubectl -n demo create serviceaccount jenkins-deployer
```

Create `jenkins-rbac.yaml`:

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-deployer
  namespace: demo
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: ["policy"]
    resources: ["poddisruptionbudgets"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-deployer
  namespace: demo
subjects:
  - kind: ServiceAccount
    name: jenkins-deployer
    namespace: demo
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: jenkins-deployer
```

Apply and verify:

``` bash
kubectl apply -f jenkins-rbac.yaml
kubectl auth can-i patch deployments --as=system:serviceaccount:demo:jenkins-deployer -n demo
kubectl auth can-i create secrets --as=system:serviceaccount:demo:jenkins-deployer -n demo
```

Expected: deployment patch returns `yes`; secret creation returns `no`.
The pipeline does not need to create Secrets; provision them through a
separate secure administrative workflow.

**Create a short-lived, namespace-scoped kubeconfig.** Modern Kubernetes
versions support TokenRequest tokens; avoid legacy long-lived
service-account token Secrets.

On CP1, create a dedicated kubeconfig file using a short-lived token:

``` bash
kubectl -n demo create token jenkins-deployer --duration=8h
```

Create a kubeconfig using the API NLB DNS, CA certificate, and returned
token. One safe method is to create it on a secured admin workstation:

``` bash
kubectl config view --raw --minify
```

Use the cluster certificate authority data from the admin kubeconfig and
set: - server: `https://<INTERNAL_API_NLB_DNS>:6443` - user token: the
token returned above - namespace: `demo`

Save as `jenkins-demo.kubeconfig`, upload it to Jenkins as a Secret file
credential named `kubeconfig-deploy`, and protect it. Since the token
expires, rotate the credential before expiration or use a dedicated
short-lived token broker / external identity integration. Do not use a
copied admin.conf.

Check the actual permissions:

``` bash
KUBECONFIG=jenkins-demo.kubeconfig kubectl auth can-i patch deployments -n demo
KUBECONFIG=jenkins-demo.kubeconfig kubectl auth can-i create secrets -n demo
KUBECONFIG=jenkins-demo.kubeconfig kubectl auth can-i get nodes
```

Expected: `yes`, `no`, `no`. The role is intentionally namespaced.

## 6.7 Jenkins pipeline job

Create a Pipeline job named `sample-app-ci-cd`. Configure: - Definition:
Pipeline script from SCM - SCM: Git - Repository URL: your GitHub
repository - Credentials: GitHub credential if private - Branch:
`*/main` - Script path: `Jenkinsfile` - Webhook trigger: GitHub hook
trigger for GITScm polling, if using GitHub webhook.

The repository layout:

``` text
sample-app/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── Jenkinsfile
└── k8s/
    ├── configmap.yaml
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── pdb.yaml
    └── secret.example.yaml
```

The full file contents are in Section 7.

## 6.8 Complete Jenkinsfile

Save as `Jenkinsfile` at the repository root:

``` groovy
pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    IMAGE_REPO = 'DOCKERHUB_USER/devops-sample'
    K8S_NAMESPACE = 'demo'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        sh 'git rev-parse --short HEAD'
      }
    }

    stage('Validate source and manifests') {
      steps {
        sh '''
          set -eu
          python3 -m py_compile app.py
          test -s Dockerfile
          test -s k8s/deployment.yaml
          grep -q "kind: Deployment" k8s/deployment.yaml
        '''
      }
    }

    stage('Build image') {
      steps {
        script {
          env.IMAGE_TAG = sh(
            script: "git rev-parse --short=12 HEAD",
            returnStdout: true
          ).trim()
        }
        sh '''
          set -eu
          docker build --pull \
            -t ${IMAGE_REPO}:${IMAGE_TAG} \
            -t ${IMAGE_REPO}:build-${BUILD_NUMBER} .
        '''
      }
    }

    stage('Push image') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'dockerhub-creds',
          usernameVariable: 'DOCKERHUB_USER',
          passwordVariable: 'DOCKERHUB_TOKEN'
        )]) {
          sh '''
            set +x
            printf '%s' "$DOCKERHUB_TOKEN" | docker login \
              --username "$DOCKERHUB_USER" --password-stdin
            docker push ${IMAGE_REPO}:${IMAGE_TAG}
            docker logout
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        withCredentials([file(
          credentialsId: 'kubeconfig-deploy',
          variable: 'KUBECONFIG_FILE'
        )]) {
          sh '''
            set -eu
            export KUBECONFIG="$KUBECONFIG_FILE"

            kubectl apply -n ${K8S_NAMESPACE} -f k8s/configmap.yaml
            kubectl apply -n ${K8S_NAMESPACE} -f k8s/service.yaml
            kubectl apply -n ${K8S_NAMESPACE} -f k8s/pdb.yaml
            kubectl apply -n ${K8S_NAMESPACE} -f k8s/ingress.yaml

            kubectl set image deployment/devops-sample \
              app=${IMAGE_REPO}:${IMAGE_TAG} \
              -n ${K8S_NAMESPACE}

            kubectl apply -n ${K8S_NAMESPACE} -f k8s/deployment.yaml
            kubectl rollout status deployment/devops-sample \
              -n ${K8S_NAMESPACE} --timeout=180s
          '''
        }
      }
    }

    stage('Smoke test') {
      steps {
        withCredentials([file(
          credentialsId: 'kubeconfig-deploy',
          variable: 'KUBECONFIG_FILE'
        )]) {
          sh '''
            set -eu
            export KUBECONFIG="$KUBECONFIG_FILE"
            kubectl get pods -n ${K8S_NAMESPACE} -o wide
            kubectl get endpointslice -n ${K8S_NAMESPACE}
          '''
        }
      }
    }
  }

  post {
    always {
      sh 'docker image prune -f || true'
    }
    success {
      echo 'Build, push, and Kubernetes rollout completed.'
    }
    failure {
      echo 'Pipeline failed. Inspect the first failing stage and Kubernetes rollout events.'
    }
  }
}
```

**Before first run:** replace `DOCKERHUB_USER` in `IMAGE_REPO` with the
actual Docker Hub namespace. Create the Docker Hub repository. Confirm
the deployment name is `devops-sample`, container name is `app`,
namespace is `demo`, and Jenkins credentials IDs match exactly.

**Security improvement:** This teaching pipeline runs shell steps on the
Jenkins controller and gives the Jenkins account Docker socket access.
Production should use isolated ephemeral agents, image scanning, signed
images, immutable digest deployment, approval gates, and short-lived
workload identity. The pipeline uses a commit SHA tag, not `latest`.

------------------------------------------------------------------------

# 7. Sample application

## 7.1 Application behavior

A small Flask HTTP application returns a JSON health endpoint and a home
page showing the version, hostname, and environment. It is intentionally
stateless so that replicas can move between workers. The application
listens on port 8080.

## 7.2 `app.py`

``` python
import os
import socket
from flask import Flask, jsonify

app = Flask(__name__)

@app.get("/")
def home():
    return jsonify({
        "application": "DevOps Sample",
        "version": os.getenv("APP_VERSION", "dev"),
        "environment": os.getenv("APP_ENV", "lab"),
        "hostname": socket.gethostname()
    })

@app.get("/healthz")
def health():
    return jsonify({"status": "ok"}), 200

@app.get("/readyz")
def ready():
    return jsonify({"status": "ready"}), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

## 7.3 `requirements.txt`

``` text
Flask==3.1.1
gunicorn==23.0.0
```

Pin dependencies and update them through a tested dependency-update
process. The versions are illustrative pins; check current security
advisories before production use.

## 7.4 `Dockerfile`

``` dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN addgroup --system app && adduser --system --ingroup app app

COPY requirements.txt .
RUN pip install --no-cache-dir --no-compile -r requirements.txt

COPY app.py .

USER app
EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "--threads", "4", "--access-logfile", "-", "--error-logfile", "-", "app:app"]
```

## 7.5 `.dockerignore`

``` text
.git
.github
.venv
__pycache__
*.pyc
.env
*.pem
*.key
kubeconfig*
```

## 7.6 `k8s/configmap.yaml`

``` yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: devops-sample-config
  namespace: demo
data:
  APP_ENV: "training"
  APP_VERSION: "managed-by-cicd"
```

## 7.7 Secret example (do not commit real credentials)

`k8s/secret.example.yaml`:

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: devops-sample-secret
  namespace: demo
type: Opaque
stringData:
  DEMO_API_KEY: "REPLACE_WITH_A_RANDOM_NONPRODUCTION_VALUE"
```

This file is a placeholder only. Do not apply it with a real secret and
do not commit production credentials. The sample app does not need a
secret, so the Jenkins pipeline deliberately does not apply this
manifest. For a real service, create the Secret through a secure
administrative workflow or use AWS Secrets Manager with an
external-secrets integration. Kubernetes Secret values are
base64-encoded in API objects, not automatically encrypted at rest
unless encryption at rest is configured.

## 7.8 `k8s/deployment.yaml`

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: devops-sample
  namespace: demo
  labels:
    app: devops-sample
spec:
  replicas: 2
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: devops-sample
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: devops-sample
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: app
          image: DOCKERHUB_USER/devops-sample:initial
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: devops-sample-config
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 15
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: devops-sample
```

Replace `DOCKERHUB_USER` with the actual Docker Hub namespace before
applying. Jenkins updates the image to a commit-specific tag.
`ScheduleAnyway` encourages spreading without blocking scheduling if the
cluster is constrained. For strict production separation, use
`DoNotSchedule` and ensure adequate capacity and node labels.

## 7.9 `k8s/service.yaml`

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: devops-sample
  namespace: demo
spec:
  type: ClusterIP
  selector:
    app: devops-sample
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
```

## 7.10 `k8s/ingress.yaml`

``` yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: devops-sample
  namespace: demo
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  ingressClassName: nginx
  rules:
    - host: devops-sample.example.internal
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: devops-sample
                port:
                  number: 80
```

For a public service, use a real DNS name and TLS. This example is
HTTP-only for a controlled lab. Configure DNS to the application NLB. If
using an internal NLB, the DNS record must resolve inside the private
network.

## 7.11 `k8s/pdb.yaml`

``` yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: devops-sample-pdb
  namespace: demo
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: devops-sample
```

A PDB constrains voluntary disruptions such as node drain. It does not
prevent involuntary failures, and it does not create capacity. With two
replicas, `minAvailable: 1` allows one matching pod to be voluntarily
disrupted.

## 7.12 Initial deployment

Before running Jenkins for the first time, create the namespace and
apply the baseline resources from a secured admin shell on CP1:

``` bash
kubectl create namespace demo --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n demo -f k8s/configmap.yaml
kubectl apply -n demo -f k8s/service.yaml
kubectl apply -n demo -f k8s/pdb.yaml
kubectl apply -n demo -f k8s/ingress.yaml
```

Build and push an initial image manually if needed, then update the
placeholder image:

``` bash
docker build -t <DOCKERHUB_USER>/devops-sample:initial .
docker push <DOCKERHUB_USER>/devops-sample:initial
```

On CP1:

``` bash
sed "s/DOCKERHUB_USER/<DOCKERHUB_USER>/g" k8s/deployment.yaml | kubectl apply -f -
kubectl rollout status deployment/devops-sample -n demo
kubectl get pods -n demo -o wide
kubectl get svc,ingress,pdb -n demo
```

The `sed` replacement command assumes the file is on the admin machine
and the username contains no sed-special characters. Alternatively edit
the image field directly.

If Docker Hub repository is private, create a namespace-scoped
`imagePullSecret` using a Docker Hub access token and add
`imagePullSecrets` to the Pod spec. Do not place the token in Git.

## 7.13 Test the application

From CP1:

``` bash
kubectl port-forward -n demo svc/devops-sample 8080:80
```

From a second terminal:

``` bash
curl -i http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/healthz
```

To test through NLB, create a DNS record or use the NLB DNS with a Host
header:

``` bash
curl -i -H 'Host: devops-sample.example.internal' \
  http://<APPLICATION_NLB_DNS>/
```

Expected JSON contains `application`, `version`, `environment`, and
`hostname`. The hostname should vary across replicas when requests reach
different pods.

## 7.14 Persistent storage note

The sample is intentionally stateless; it does not need a
PersistentVolume. If teaching persistent storage, install the AWS EBS
CSI driver with the required IAM permissions and create a StorageClass
using EBS gp3. EBS volumes are AZ-scoped and typically attach to one
node at a time. A pod rescheduled into a different AZ may not be able to
mount an existing single-AZ volume. For multi-AZ shared filesystem
requirements, evaluate EFS CSI; for databases, use a managed database
service or a carefully designed stateful platform. Do not claim that a
generic PVC makes an application multi-AZ.

------------------------------------------------------------------------

# 8. Monitoring and alerting

## 8.1 Monitoring design

Install the Prometheus Community `kube-prometheus-stack` Helm chart. It
packages Prometheus Operator, Prometheus, Alertmanager, Grafana,
kube-state-metrics, node-exporter, dashboards, and common rules. This is
the simplest consistent training deployment.

Production note: this monitoring stack runs inside the cluster it
monitors. Use remote write to an external metrics platform, independent
alert routing, durable storage, and tested backups for production.

## 8.2 Install kube-prometheus-stack

Run on CP1 or an admin workstation with Helm and kubeconfig:

``` bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
```

Create `monitoring-values.yaml`:

``` yaml
grafana:
  enabled: true
  adminPassword: "CHANGE_ME_BEFORE_INSTALL"
  service:
    type: ClusterIP
  persistence:
    enabled: true
    size: 10Gi

prometheus:
  prometheusSpec:
    retention: 7d
    resources:
      requests:
        cpu: 500m
        memory: 1Gi
      limits:
        cpu: "2"
        memory: 4Gi
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 20Gi

alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 5Gi

nodeExporter:
  enabled: true

kubeStateMetrics:
  enabled: true
```

**Security:** Replace the Grafana password with a strong random value
and preferably inject it through a secret-management workflow. Do not
commit the populated values file. The chart's storage claims require a
default StorageClass. For AWS, install the AWS EBS CSI driver and
configure a gp3 StorageClass first, or use a temporary non-persistent
lab setup (not suitable for production).

Install a chart version selected from the official chart repository:

``` bash
helm search repo prometheus-community/kube-prometheus-stack --versions | head
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --version <CHART_VERSION> \
  -f monitoring-values.yaml
```

Verify:

``` bash
kubectl get pods -n monitoring -o wide
kubectl get svc -n monitoring
kubectl get pvc -n monitoring
```

Expected: Prometheus, Grafana, Alertmanager, kube-state-metrics, and
node-exporter pods become `Running`; PVCs become `Bound`. If PVCs remain
`Pending`, check whether a default StorageClass exists and whether the
EBS CSI driver and its IAM permissions are configured.

## 8.3 AWS EBS CSI prerequisite

For dynamic EBS provisioning on an EC2 kubeadm cluster, install the AWS
EBS CSI driver and configure its IAM permissions according to the
official driver guide. A kubeadm cluster does not automatically receive
the EKS cloud-provider integration. Do not copy an EKS-only installation
command into this self-managed cluster. The CSI controller needs AWS API
access and an appropriately scoped IAM role/credential mechanism. The
node plugin needs to operate on the EC2 worker nodes.

For a first lab without CSI, set chart persistence to disabled and
accept that monitoring data is ephemeral. This avoids blocking the
training but is not a durable monitoring design.

## 8.4 Access Grafana and Prometheus

Use port-forward for a private lab:

``` bash
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```

Open `http://127.0.0.1:3000`. Username is normally `admin`; retrieve the
password from the configured secret:

``` bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

Prometheus:

``` bash
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Open `http://127.0.0.1:9090`. Service names can vary by chart release;
inspect `kubectl get svc -n monitoring` and use the actual name.

Alertmanager:

``` bash
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093
```

Open `http://127.0.0.1:9093`.

Do not expose Grafana, Prometheus, or Alertmanager directly to the
public internet. Use VPN, SSO-protected reverse proxy, or private
access.

## 8.5 Dashboards and useful queries

The chart provisions Kubernetes dashboards. In Grafana, inspect the
dashboards for: - Kubernetes / Compute Resources / Cluster - Kubernetes
/ Compute Resources / Node (Pods) - Kubernetes / Compute Resources /
Namespace (Pods) - Node Exporter / Nodes - Kubernetes API server and
etcd dashboards where metrics are available

Useful PromQL examples:

``` promql
# CPU usage by node
sum by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))

# Memory available percentage by node
100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# Filesystem usage percentage
100 * (1 - node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay"} /
  node_filesystem_size_bytes{mountpoint="/",fstype!~"tmpfs|overlay"})

# Pods not ready
kube_pod_status_ready{condition="false"}

# Desired vs available replicas
kube_deployment_spec_replicas - kube_deployment_status_replicas_available

# Container restart increases over 15 minutes
increase(kube_pod_container_status_restarts_total[15m])
```

Metric labels differ between exporter/chart versions. Use Prometheus's
`/metrics` and query autocomplete to validate names and labels.

## 8.6 Alert rules

Create `k8s/platform-alerts.yaml`:

``` yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: platform-training-alerts
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: node.rules
      rules:
        - alert: NodeNotReady
          expr: kube_node_status_condition{condition="Ready",status="true"} == 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Kubernetes node is not Ready"
            description: "Node {{ $labels.node }} has not been Ready for 5 minutes."

        - alert: NodeMemoryHigh
          expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) > 0.90
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "Node memory usage is above 90%"
            description: "Memory pressure detected on {{ $labels.instance }}."

        - alert: NodeDiskSpaceLow
          expr: (node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{mountpoint="/",fstype!~"tmpfs|overlay"}) < 0.10
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "Root filesystem has less than 10% free"
            description: "Check disk usage on {{ $labels.instance }}."

    - name: workload.rules
      rules:
        - alert: DeploymentReplicasUnavailable
          expr: kube_deployment_spec_replicas{namespace="demo"} > kube_deployment_status_replicas_available{namespace="demo"}
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Application replicas unavailable"
            description: "Deployment {{ $labels.deployment }} has fewer available replicas than desired."

        - alert: ContainerRestartBurst
          expr: increase(kube_pod_container_status_restarts_total{namespace="demo"}[15m]) > 3
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Container restart burst"
            description: "Container {{ $labels.container }} in pod {{ $labels.pod }} restarted repeatedly."
```

Apply:

``` bash
kubectl apply -f k8s/platform-alerts.yaml
kubectl get prometheusrules -n monitoring
```

If no alerts appear, check the PrometheusRule label selector. The
`release: monitoring` label must match the Helm release name or the
chart's configured rule selector.

## 8.7 Alertmanager receiver configuration

The chart can configure Alertmanager using `alertmanager.config` in Helm
values. Do not put SMTP passwords in a committed values file. A
conceptual receiver configuration:

``` yaml
alertmanager:
  config:
    global:
      resolve_timeout: 5m
    route:
      receiver: default
      group_by: ["alertname", "namespace"]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
    receivers:
      - name: default
        # Add a supported email, PagerDuty, Slack-compatible webhook,
        # or internal incident-management receiver using a Secret.
```

Configure the actual receiver using the current chart schema and a
Kubernetes Secret for credentials. Validate with:

``` bash
kubectl get secret -n monitoring
kubectl logs -n monitoring alertmanager-monitoring-kube-prometheus-alertmanager-0 --tail=100
```

Pod names vary by chart version. Inspect actual pods before reading
logs.

## 8.8 Test alert delivery

1.  Confirm Alertmanager UI is reachable privately.
2.  Confirm a test alert appears in Prometheus -\> Alerts.
3.  Create a temporary PrometheusRule with an always-true expression,
    such as `vector(1)`, and `for: 1m`.
4.  Wait for the alert to become firing.
5.  Confirm Alertmanager receives it and the receiver delivers it.
6.  Remove the temporary rule.
7.  Confirm the alert resolves.

Do not simulate disk exhaustion or memory exhaustion on shared or
production nodes. Use a temporary test rule.

------------------------------------------------------------------------

# 9. High availability and failure testing

Perform these tests only in a disposable lab with an approved
maintenance window. Record timestamps, observations, and recovery steps.

## 9.1 Baseline

From CP1:

``` bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get pods -n demo -o wide
kubectl get endpointslice -n demo
```

From a client:

``` bash
for i in $(seq 1 20); do
  curl -fsS -H 'Host: devops-sample.example.internal' \
    http://<APPLICATION_NLB_DNS>/ || echo FAIL
done
```

Expected: successful requests return JSON. With two replicas, hostnames
should show both pods over repeated requests, though
NLB/Ingress/connection behavior means perfect alternation is not
guaranteed.

## 9.2 Stop one worker node

Identify the EC2 instance for worker1. Use AWS EC2 console or CLI to
stop it, or simulate a graceful maintenance drain:

``` bash
kubectl drain k8s-worker-01 --ignore-daemonsets --delete-emptydir-data
```

Observe:

``` bash
kubectl get nodes
kubectl get pods -n demo -o wide -w
kubectl get pdb -n demo
```

Expected: - Worker1 becomes `NotReady` if stopped. - Pods that can be
rescheduled move to worker2 if capacity allows. - DaemonSet pods are not
evicted by drain. - With only one remaining worker, both app replicas
may run on the same worker; the service can recover but no longer has
host-level redundancy. - If the remaining worker lacks capacity, pods
remain Pending. A PDB may block a voluntary drain if it would violate
`minAvailable`.

Recovery: 1. Start the EC2 instance. 2. Wait for the node to become
`Ready`. 3. If it was cordoned, run `kubectl uncordon k8s-worker-01`. 4.
Verify pods, ingress, and application requests.

A stopped EC2 node is an involuntary failure; a drain is a voluntary
disruption. Teach both separately.

## 9.3 Stop one control-plane node

First verify etcd quorum and API access. Then stop CP2 (not CP1) through
EC2. Do not stop two control-plane/etcd members at once.

Test API via NLB:

``` bash
kubectl --server=https://<INTERNAL_API_NLB_DNS>:6443 get nodes
```

Expected: with one etcd member down, the remaining two of three retain
quorum and API operations should continue if the NLB routes to healthy
API servers. NLB target health should mark the stopped node unhealthy
after health-check thresholds.

Recovery: 1. Start CP2. 2. Check the node and static pods. 3. Confirm
etcd membership and health. 4. Verify `kubectl get nodes` and API
readiness.

Do not delete `/var/lib/etcd` or manually remove a member as a generic
fix. If etcd does not rejoin, follow the official etcd recovery and
kubeadm procedures.

## 9.4 Verify API availability during control-plane failure

Run a loop from Jenkins or an admin host while CP2 is stopped:

``` bash
while true; do
  date
  kubectl --server=https://<INTERNAL_API_NLB_DNS>:6443 get --raw='/readyz' || echo API_CHECK_FAILED
  sleep 2
done
```

Expected: brief transient failures may occur during health-check
convergence; the API should recover through another healthy
control-plane target. A test that only runs after the failure is not a
complete availability test---capture the interruption window.

## 9.5 Verify etcd quorum

On a control-plane node, use the etcdctl binary and TLS certificates
from the etcd static pod configuration. Exact paths and etcdctl version
should match the bundled etcd version. A typical command is:

``` bash
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint health
```

Run on each healthy control-plane node. Verify paths exist before use.
Expected: endpoint reports healthy. Do not copy etcd private keys off
the control plane.

## 9.6 Test pod self-healing

Delete one application pod:

``` bash
kubectl delete pod -n demo -l app=devops-sample --wait=false
kubectl get pods -n demo -w
```

Expected: Deployment creates replacement pod(s) to maintain desired
replicas. Kubernetes does not preserve the old container process; it
creates a new pod.

## 9.7 Test NLB and ingress

-   Confirm application NLB target group has both worker targets
    healthy.
-   Stop one worker and observe target health and application requests.
-   Confirm NGINX controller pods are distributed across nodes.
-   Verify DNS resolves to NLB addresses.
-   Check NGINX controller logs:

``` bash
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=100
```

If the controller is installed as a DaemonSet, use
`kubectl logs -l app.kubernetes.io/component=controller`.

**Do not infer app availability from NLB target health alone.** The
target health check can pass while a backend application is failing.
Pair it with HTTP smoke tests and Prometheus alerts.

------------------------------------------------------------------------

# 10. Troubleshooting reference

  ----------------------------------------------------------------------------------------------------------------------------------------------------
  Symptom                               Likely cause      Diagnostic commands                                     Recovery
  ------------------------------------- ----------------- ------------------------------------------------------- ------------------------------------
  Node stays `NotReady`                 CNI not           `kubectl describe node`;                                Verify Pod CIDR `10.244.0.0/16`,
                                        installed,        `kubectl get pods -n kube-flannel`;                     UDP/8472 between nodes, reapply
                                        Flannel crash,    `kubectl logs -n kube-flannel <pod>`                    matching Flannel release manifest.
                                        wrong Pod CIDR                                                            

  kubelet repeatedly restarts           Runtime socket    `systemctl status kubelet`;                             Enable containerd CRI, set systemd
                                        wrong, CRI        `journalctl -u kubelet -xe`; `crictl info`              cgroup, verify
                                        disabled, cgroup                                                          `/run/containerd/containerd.sock`.
                                        mismatch                                                                  

  `container runtime is not running`    containerd        `systemctl status containerd`; `ctr plugins ls`         Fix containerd config, restart
                                        service down or                                                           service, verify CRI plugin `ok`.
                                        CRI plugin                                                                
                                        disabled                                                                  

  `kubeadm join` times out              NLB, SG, NACL,    `nc -zv <NLB_DNS> 6443`; `getent hosts`; NLB target     Permit TCP/6443 from nodes, confirm
                                        routing or DNS    health                                                  target registration and private
                                        issue                                                                     routing.

  `x509: certificate is valid for...`   NLB DNS missing   `openssl s_client -connect <NLB_DNS>:6443 -showcerts`   Rebuild API certs using documented
                                        from API                                                                  kubeadm certificate
                                        certificate SANs                                                          renewal/reconfiguration procedure;
                                                                                                                  ensure NLB DNS is a SAN.

  Control-plane join fails              Certificate key   Review kubeadm output; `kubeadm token list`             Re-upload certs and generate a fresh
                                        expired or token                                                          join command.
                                        expired                                                                   

  etcd unhealthy                        Peer port         `df -h`; `timedatectl`; etcd pod logs;                  Restore network/time/disk; follow
                                        blocked, clock    `etcdctl endpoint health`                               etcd recovery guidance. Never delete
                                        skew, disk full,                                                          etcd data as first action.
                                        member failure                                                            

  Pod `ImagePullBackOff`                Wrong image/tag,  `kubectl describe pod`; `kubectl get events`            Verify Docker Hub repository/tag;
                                        private repo,                                                             add namespace-scoped imagePullSecret
                                        registry                                                                  if private.
                                        throttling                                                                

  Pod `Pending`                         Insufficient      `kubectl describe pod`; `kubectl get events`;           Add capacity, adjust requests, fix
                                        CPU/RAM, taints,  `kubectl describe pvc`                                  taints/affinity, configure
                                        PVC pending,                                                              CSI/StorageClass.
                                        topology rule                                                             

  `CrashLoopBackOff`                    App exits, bad    `kubectl logs <pod> --previous`; `kubectl describe pod` Fix app/config; ensure probes target
                                        config, failed                                                            correct path and port.
                                        liveness probe                                                            

  Ingress returns 404                   Host mismatch,    `kubectl get ingress -A`; `kubectl describe ingress`;   Send correct Host header; set
                                        ingress class     controller logs                                         `ingressClassName: nginx`; verify
                                        wrong, backend                                                            Service endpoints.
                                        Service missing                                                           

  NLB target unhealthy                  Wrong target      AWS target health; `kubectl get svc -n ingress-nginx`;  Match NodePorts 30080/30443, allow
                                        port, SG block,   `ss -lnt`                                               NLB SG to worker SG, verify
                                        controller not                                                            controller.
                                        listening                                                                 

  Jenkins cannot connect to API         Kubeconfig, DNS,  `kubectl --kubeconfig=... get pods -n demo`;            Renew token, fix CA/server endpoint
                                        SG, NLB endpoint, `nc -zv <NLB_DNS> 6443`                                 and network path.
                                        expired token                                                             

  Jenkins gets `Forbidden`              RBAC lacks        `kubectl auth can-i ...`; Jenkins console output        Add only the required namespaced
                                        resource/verb or                                                          permission; do not solve by granting
                                        wrong namespace                                                           cluster-admin.

  Jenkins Docker permission denied      Jenkins service   `id jenkins`; `systemctl status jenkins`; `docker info` Add group only for lab; restart
                                        not in docker                                                             Jenkins. Production use isolated
                                        group or service                                                          builder.
                                        not restarted                                                             

  PVC remains Pending                   No default        `kubectl get sc`; `kubectl describe pvc`; CSI logs      Install/configure AWS EBS CSI driver
                                        StorageClass or                                                           and StorageClass, or disable
                                        CSI driver/IAM                                                            persistence for ephemeral lab.
                                        missing                                                                   

  PrometheusRule ignored                Label selector    `kubectl get prometheusrules`; Prometheus UI rules      Match chart release label and
                                        mismatch or CRD                                                           confirm Prometheus Operator CRDs.
                                        not installed                                                             

  Monitoring pod OOMKilled              Node memory       `kubectl describe pod`; `kubectl top nodes`             Increase node size, lower
                                        pressure /                                                                retention/resources, add capacity.
                                        oversized                                                                 
                                        retention                                                                 

  `kubectl` unauthorized                Wrong kubeconfig  `kubectl config current-context`; `kubectl auth can-i`  Use correct identity and renew
                                        or expired token                                                          short-lived token.
  ----------------------------------------------------------------------------------------------------------------------------------------------------

General diagnostic sequence:

``` bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp | tail -50
kubectl describe pod <POD> -n <NAMESPACE>
kubectl logs <POD> -n <NAMESPACE> --previous
sudo journalctl -u kubelet -n 100 --no-pager
sudo journalctl -u containerd -n 100 --no-pager
```

------------------------------------------------------------------------

# 11. Security best practices

## 11.1 SSH and host security

-   Prefer AWS Systems Manager Session Manager and private networking.
-   If SSH is required, use key-based access, restrict source IPs,
    disable password authentication, and avoid direct root SSH.
-   Patch Ubuntu regularly during a maintenance window.
-   Use separate admin identities; do not share private keys.
-   Enable CloudTrail and retain audit logs.

## 11.2 IAM

-   Attach instance profiles with least-privilege permissions.
-   Do not store AWS access keys on EC2 nodes or inside Jenkins.
-   Scope EBS CSI IAM permissions to the driver operations it requires.
-   Use separate IAM roles for infrastructure administration and CI/CD.
-   Require MFA for human administrators.

## 11.3 Kubernetes RBAC and API security

-   Do not distribute `/etc/kubernetes/admin.conf`.
-   Use dedicated service accounts and namespace-scoped Roles.
-   Use short-lived tokens and rotate credentials.
-   Restrict API NLB access to trusted private sources.
-   Enable audit logging and retain logs centrally.
-   Review Kubernetes security contexts, Pod Security Admission, and
    admission policies.
-   Apply NetworkPolicies with a CNI that enforces them; Flannel alone
    is not a NetworkPolicy enforcement engine. If policy enforcement is
    required, choose a CNI such as Calico or Cilium and follow its
    deployment requirements.

## 11.4 Secrets

-   Never commit real credentials, kubeconfigs, certificates, `.env`
    files, or private keys.
-   Enable Kubernetes API encryption at rest using a managed key and
    documented encryption provider configuration.
-   Prefer AWS Secrets Manager or another managed secret store.
-   Rotate Jenkins, Docker Hub, and webhook tokens.
-   Treat base64 as encoding, not encryption.

## 11.5 Network security

-   Keep worker and control-plane nodes private.
-   Limit etcd 2379-2380 to control-plane members.
-   Limit kubelet 10250 to trusted control-plane/monitoring sources.
-   Restrict NodePorts to the application NLB.
-   Use TLS for all external application traffic and administrative
    interfaces.
-   Keep Prometheus and Grafana private.

## 11.6 Container image security

-   Use minimal base images and non-root containers.
-   Pin dependencies and base image versions/digests.
-   Scan images for vulnerabilities before deployment.
-   Generate an SBOM and sign images for production.
-   Deploy immutable commit tags or image digests, not `latest`.
-   Do not embed secrets in image layers.

## 11.7 Jenkins security

-   Keep Jenkins private and behind VPN/SSO.
-   Use role-based authorization and least privilege.
-   Keep plugins minimal and patched.
-   Use isolated ephemeral agents for builds.
-   Avoid privileged Docker access on the controller in production.
-   Restrict who can edit Jenkinsfiles and credential access.
-   Mask credentials and avoid shell tracing (`set -x`) around secrets.
-   Back up `$JENKINS_HOME` and test restoration.

## 11.8 Backup and recovery

Back up: - etcd snapshots (consistent snapshots using etcdctl and the
correct TLS settings). - Kubernetes manifests and Helm values in version
control, excluding secrets. - Jenkins `$JENKINS_HOME`, credentials,
plugin state, and configuration. - Persistent application data using
application-consistent backups. - Encryption keys and certificates in a
secure, separately controlled store.

A backup is not proven until restoration is tested. Document RPO/RTO,
backup retention, encryption, and access controls. Do not store the only
etcd backup on the same control-plane disk.

------------------------------------------------------------------------

# 12. Cleanup and cost prevention

## 12.1 Orderly Kubernetes cleanup

If the cluster is disposable, first save any required manifests, logs,
dashboards, and screenshots.

From an admin host:

``` bash
helm uninstall monitoring -n monitoring || true
helm uninstall ingress-nginx -n ingress-nginx || true
kubectl delete namespace demo --wait=true
```

If using an EBS CSI driver, remove workloads and PVCs first. Delete PVCs
only after confirming that the underlying data is disposable. Check PV
reclaim policy before deleting claims.

On each Kubernetes node, if you need to reset kubeadm state:

``` bash
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d
sudo rm -rf "$HOME/.kube"
```

Do not manually delete `/var/lib/etcd` on a live cluster as a
troubleshooting step. For a fully disposable cluster after backups,
terminate the EC2 instances and delete attached resources through AWS.

## 12.2 AWS cleanup checklist

Delete in a controlled order: 1. Application DNS records if created. 2.
Application NLB and its listeners/target groups. 3. Internal API NLB and
its listeners/target groups. 4. Jenkins and Kubernetes EC2 instances. 5.
Unattached EBS volumes. 6. Unneeded snapshots and AMIs. 7. NAT gateways
(release associated Elastic IPs after deletion). 8. Unused Elastic
IPs/public IPv4 allocations. 9. Route tables, security groups, network
interfaces, and subnets. 10. Internet Gateway and VPC after dependencies
are removed. 11. CloudWatch log groups/alarms and test budgets if no
longer needed.

Use the AWS console or CLI to verify every resource is deleted.
Terminating EC2 does not necessarily delete separately configured EBS
volumes or snapshots.

Example CLI inventory commands (review output before deleting anything):

``` bash
aws ec2 describe-instances --region <REGION>
aws elbv2 describe-load-balancers --region <REGION>
aws ec2 describe-volumes --region <REGION>
aws ec2 describe-addresses --region <REGION>
aws ec2 describe-nat-gateways --region <REGION>
```

Never run broad destructive CLI commands copied from a tutorial without
checking account, region, resource IDs, and dependencies.

## 12.3 Cost verification

After cleanup, inspect: - EC2 running instances - EBS volumes and
snapshots - Load balancers and target groups - NAT gateways and Elastic
IPs - Public IPv4 charges - Data transfer - CloudWatch logs/metrics -
Route 53 hosted zones and queries - AWS Backup recovery points

Set an AWS Budget with email alerts before starting the next lab.

------------------------------------------------------------------------

# 13. Instructor guide

## 13.1 Recommended teaching sequence

  ------------------------------------------------------------------------------
  Session                       Duration Topics           Hands-on outcome
  ---------------- --------------------- ---------------- ----------------------
  1                           60--90 min Architecture,    Students explain
                                         VPC, AZs, SGs,   request and API paths
                                         NLB              

  2                               90 min EC2, Ubuntu,     Six hosts prepared and
                                         SSH/SSM, host    reachable
                                         prep             

  3                          90--120 min containerd,      Runtime and Kubernetes
                                         kubeadm, kubelet packages installed

  4                              120 min API NLB, kubeadm Three-node control
                                         init,            plane
                                         control-plane    
                                         join             

  5                           60--90 min Worker join,     Five-node Ready
                                         Flannel, cluster cluster
                                         validation       

  6                               90 min NGINX Ingress,   App reachable through
                                         NLB, sample      ingress
                                         application      

  7                              120 min Jenkins, GitHub, Pipeline builds and
                                         Docker Hub, RBAC deploys image

  8                          90--120 min Prometheus,      Metrics and test alert
                                         Grafana,         visible
                                         Alertmanager     

  9                               90 min Failure          Worker/control-plane
                                         injection and    failover observed
                                         recovery         

  10                              60 min Security,        Runbook and cleanup
                                         backups,         completed
                                         cleanup, review  
  ------------------------------------------------------------------------------

Total suggested classroom time: approximately 15--18 hours, excluding
cloud provisioning delays and troubleshooting. For working
professionals, split into 6 sessions of 2.5--3 hours with homework
between sessions.

## 13.2 Instructor demonstration checklist

Before class: - Confirm AWS budget alerts and lab window. - Confirm all
EC2 instances are in the correct VPC/subnets/AZs. - Confirm private
DNS/IP mapping. - Confirm API NLB targets and health checks. - Confirm
Kubernetes package minor is consistent. - Confirm Docker Hub repository
and GitHub repository. - Confirm Jenkins credentials IDs (not secret
values) match the Jenkinsfile. - Confirm ingress NodePorts match
application NLB target groups. - Confirm StorageClass/CSI choice before
enabling monitoring persistence. - Prepare a cleanup checklist and
assign one student to verify billing resources.

During class, ask learners to predict the result before each command.
Make them explain the output rather than simply copy commands.

## 13.3 Student assignments

### Assignment 1 --- Infrastructure design

Draw the VPC, AZs, subnets, security groups, NLBs, and all six EC2
servers. Explain why the API NLB is separate from the application NLB.

### Assignment 2 --- Kubernetes bootstrap

Install containerd and kubeadm. Create the three control-plane nodes and
two workers. Submit `kubectl get nodes -o wide`, `kubectl get pods -A`,
and a short explanation of stacked etcd quorum.

### Assignment 3 --- Application deployment

Modify the Flask app to add `/version` and `/metrics` endpoints. Build
and push an image with a commit SHA tag. Deploy two replicas and expose
the app through Ingress.

### Assignment 4 --- CI/CD

Add a unit-test stage to Jenkins. Make the pipeline fail if a test
fails. Demonstrate that a GitHub commit results in a new Docker Hub
image and successful rollout.

### Assignment 5 --- Monitoring

Create a Grafana dashboard with node CPU, memory, disk, pod restarts,
and Deployment availability. Add an alert for a NotReady node and
demonstrate alert resolution.

### Assignment 6 --- Resilience

Stop one worker, record pod placement and request success, restore it,
then stop one control-plane node and verify API access through the NLB.
Explain the difference between voluntary drain and involuntary node
loss.

### Assignment 7 --- Security review

Demonstrate that Jenkins can patch the sample Deployment but cannot
create Secrets, list nodes, or access another namespace. Explain why
cluster-admin is inappropriate for CI.

### Assignment 8 --- Recovery runbook

Write a one-page runbook for `ImagePullBackOff`, `NodeNotReady`, API NLB
failure, and etcd member failure. Include commands, expected
observations, and rollback/recovery.

## 13.4 Interview questions

1.  What is the difference between a Kubernetes control plane and worker
    node?
2.  What components run on a control-plane node?
3.  Why does a three-member etcd cluster tolerate one member failure but
    not two?
4.  What is stacked etcd and how does it differ from external etcd?
5.  Why is a stable `controlPlaneEndpoint` required for kubeadm HA?
6.  What is the role of an AWS Network Load Balancer in this design?
7.  Why should the API NLB and application NLB be separate?
8.  What is containerd and what is the CRI?
9.  Why must the kubelet and container runtime use compatible cgroup
    drivers?
10. What does a CNI plugin do? What does Flannel provide?
11. Does Flannel enforce Kubernetes NetworkPolicy by itself?
12. What is the difference between ClusterIP, NodePort, and LoadBalancer
    Services?
13. How does an Ingress resource differ from an Ingress Controller?
14. What happens when a pod fails its readiness probe?
15. What is the difference between readiness and liveness probes?
16. How does a Deployment perform a rolling update?
17. What does a PodDisruptionBudget protect against, and what does it
    not protect against?
18. How does Jenkins authenticate to Kubernetes?
19. Why should Jenkins not use the admin kubeconfig?
20. What is the difference between a Docker image tag and digest?
21. What happens when a worker node becomes NotReady?
22. What is the difference between `kubectl drain` and stopping an EC2
    instance?
23. What are Prometheus, Grafana, and Alertmanager responsible for?
24. What is PromQL? Write a query for memory usage.
25. Why is in-cluster monitoring not sufficient for a total cluster
    outage?
26. How would you back up and restore etcd?
27. Why is an EBS volume not automatically multi-AZ storage?
28. How would you secure Kubernetes Secrets at rest?
29. What is the risk of giving Jenkins access to `/var/run/docker.sock`?
30. What additional controls would you add before production?

## 13.5 Expected learning outcomes

By completion, learners should be able to: - Design a multi-AZ VPC and
least-privilege security-group model. - Prepare Ubuntu hosts for
Kubernetes. - Configure containerd and kubeadm. - Bootstrap a
multi-control-plane Kubernetes cluster with stacked etcd. - Explain API
load balancing, quorum, and failure domains. - Deploy CNI, ingress,
Deployments, Services, and PDBs. - Build and publish container images
through Jenkins. - Configure namespace-scoped Kubernetes deployment
permissions. - Install and use Prometheus, Grafana, and Alertmanager. -
Diagnose common cluster, networking, CI/CD, and monitoring failures. -
Run basic HA tests and write a recovery runbook. - Clean up AWS
resources and verify cost exposure.

## 13.6 Assessment rubric

  ------------------------------------------------------------------------
  Area                                        Weight Evidence
  --------------------- ---------------------------- ---------------------
  AWS networking and                             15% VPC diagram, SG
  security                                           rules, NLB targets

  Kubernetes cluster                             20% Five Ready nodes, CNI
  build                                              healthy, API NLB

  Application                                    15% Two replicas,
  deployment                                         Service, Ingress,
                                                     probes

  CI/CD                                          20% GitHub -\> Jenkins
                                                     -\> Docker Hub -\>
                                                     Kubernetes

  Monitoring and                                 15% Dashboards, PromQL,
  alerting                                           firing/resolved alert

  Failure testing and                            10% Worker and
  runbook                                            control-plane test
                                                     evidence

  Cleanup and security                            5% No leaked
                                                     credentials,
                                                     resources removed
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# 14. Final preflight and consistency review

Use this checklist before the live class or final student submission.

## 14.1 Address and network consistency

-   [ ] VPC is `10.0.0.0/16`.
-   [ ] CP1 is `10.0.1.11`; CP2 is `10.0.2.11`; CP3 is `10.0.3.11`.
-   [ ] Worker1 is `10.0.1.21`; worker2 is `10.0.2.21`.
-   [ ] Jenkins is `10.0.3.31`.
-   [ ] Pod CIDR is `10.244.0.0/16` and matches Flannel.
-   [ ] Service CIDR is `10.96.0.0/12`.
-   [ ] API NLB forwards TCP/6443 to all three control-plane nodes.
-   [ ] Application NLB forwards TCP/30080 and TCP/30443 to worker
    nodes.
-   [ ] Flannel VXLAN UDP/8472 is allowed between Kubernetes nodes.
-   [ ] No overlapping VPC, pod, service, or connected-network CIDRs.

## 14.2 Dependency consistency

-   [ ] containerd is active and CRI plugin is healthy on all five
    Kubernetes nodes.
-   [ ] `SystemdCgroup = true` is set in the correct containerd config
    path for the installed major version.
-   [ ] kubeadm, kubelet, kubectl use a consistent supported Kubernetes
    minor.
-   [ ] kubeadm controlPlaneEndpoint uses the API NLB DNS name and port
    6443.
-   [ ] API NLB DNS name is included in API server certificate SANs.
-   [ ] Flannel is installed before expecting nodes to become Ready.
-   [ ] NGINX Ingress Service uses NodePorts 30080/30443, matching the
    application NLB.
-   [ ] `demo` namespace exists before applying namespaced manifests.
-   [ ] Jenkins RBAC is namespaced and does not permit Secret creation
    or cluster-wide node access.
-   [ ] Jenkins credential IDs match `dockerhub-creds` and
    `kubeconfig-deploy`.
-   [ ] Docker Hub image path matches the `IMAGE_REPO` environment
    variable.
-   [ ] Deployment name is `devops-sample`; container name is `app`.
-   [ ] ConfigMap is applied before the Deployment.
-   [ ] Ingress references Service `devops-sample` port 80.
-   [ ] PDB selector matches `app: devops-sample`.
-   [ ] PrometheusRule label selector matches Helm release name
    `monitoring`.
-   [ ] Monitoring persistence is enabled only after a functioning
    StorageClass/CSI driver exists.

## 14.3 HA claims review

-   [ ] Three etcd members are healthy before a control-plane failure
    test.
-   [ ] Only one control-plane node is stopped during the test.
-   [ ] Only one worker is stopped during the worker failure test.
-   [ ] Remaining worker has enough capacity for app replicas and
    ingress.
-   [ ] Application replicas are observed on separate workers before
    failure injection.
-   [ ] NLB health checks are not treated as proof of application
    correctness.
-   [ ] Jenkins and in-cluster monitoring are explicitly documented as
    single-instance / cluster-dependent in this lab.
-   [ ] Persistent storage is not described as multi-AZ unless the
    chosen storage architecture actually provides it.

## 14.4 Production-readiness gaps to close

Before production use, add: - A formal threat model and security
review. - Private registry, image scanning, SBOM, signing, and admission
policy. - External secrets management and encryption at rest. -
Centralized logs and audit logs. - Independent monitoring and alert
delivery. - Tested etcd, Jenkins, and application-data backups. -
Multi-AZ storage strategy appropriate to the application. - Capacity
planning, autoscaling, resource quotas, and NetworkPolicies. -
Kubernetes upgrade and certificate-rotation runbooks. -
Disaster-recovery region strategy and tested RPO/RTO. - Change
management, approvals, and rollback procedures.

------------------------------------------------------------------------

# 15. Official documentation and verification references

Use these primary sources when teaching and when checking
version-specific changes:

1.  Kubernetes kubeadm installation:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
2.  Kubernetes HA with kubeadm:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/
3.  Kubernetes HA topology:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/
4.  Kubernetes ports and protocols:
    https://kubernetes.io/docs/reference/networking/ports-and-protocols/
5.  Kubernetes cluster architecture:
    https://kubernetes.io/docs/concepts/architecture/
6.  containerd getting started:
    https://containerd.io/docs/main/getting-started/
7.  Flannel installation: https://github.com/flannel-io/flannel
8.  Helm installation: https://helm.sh/docs/intro/install/
9.  ingress-nginx chart:
    https://github.com/kubernetes/ingress-nginx/tree/main/charts/ingress-nginx
10. Jenkins Linux installation:
    https://www.jenkins.io/doc/book/installing/linux/
11. Jenkins Java requirements:
    https://www.jenkins.io/doc/administration/requirements/java/
12. Prometheus Community kube-prometheus-stack:
    https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack
13. AWS Network Load Balancer:
    https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html
14. AWS NLB target health checks:
    https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html
15. AWS EC2 pricing: https://aws.amazon.com/ec2/pricing/
16. AWS EBS pricing: https://aws.amazon.com/ebs/pricing/
17. AWS Pricing Calculator: https://calculator.aws/

**Version verification procedure before each cohort:** 1. Check
Kubernetes supported releases and select one supported minor. 2. Check
that the `pkgs.k8s.io` repository path exists for that minor. 3. Confirm
the kubeadm config API version supported by the installed kubeadm. 4.
Confirm the containerd major version and its correct `SystemdCgroup`
configuration path. 5. Select and pin Helm chart versions compatible
with the Kubernetes version. 6. Check ingress-nginx support status and
Kubernetes compatibility before choosing it; if the project is
deprecated or maintenance status changes, select a maintained ingress
controller. 7. Confirm Jenkins LTS and supported Java version. 8. Run
`helm lint`, `kubectl apply --dry-run=server`, and a pipeline test in a
disposable environment before class.

------------------------------------------------------------------------

**End of guide.**
