# 🏃‍♂️ Recommended GitHub Actions Self-Hosted Runner Setup (Single VM, 4 Runners)

## Scenario

- **Expectation:** At any given time, 3–5 individuals may trigger the same workflow simultaneously.
- **Goal:** Run all concurrent jobs efficiently on a single virtual machine (VM).
- **Workflow Type:** Typical for API calls, scripting, light builds/tests (not heavy CI/CD pipelines).
- **This setup is tailored for 4 runners with cost estimates included.**

---

## ❌ Why OSS2.0, Kubernetes, and Helm Are Not Needed

### OSS2.0
- OSS2.0 is a GitHub-hosted runner platform designed for GitHub’s own infrastructure and is not generally necessary (or available) for self-hosted scenarios.
- For a small team or project with modest concurrency (like this guide), **GitHub’s official self-hosted runner software** is all you need.

### Kubernetes & Helm
- **Kubernetes** is a container orchestration system mainly used for large, dynamic, or highly variable workloads that require scaling runners up and down automatically.
- **Helm** acts as a package manager for Kubernetes, often used to install and manage runner controllers or operators.
- For a simple, predictable workload (like 3–5 concurrent jobs, 4 runners on one VM), Kubernetes and Helm add unnecessary complexity, operational overhead, and cost.
- **Single-VM runner management** (as shown below) is much easier to set up, maintain, and troubleshoot for small teams.

> **Summary:**  
> For most organizations and teams, a straightforward VM-based setup with multiple runners is simpler, cheaper, and easier than deploying and maintaining Kubernetes, Helm, or OSS2.0 solutions.  
> Use Kubernetes/Helm only if you need autoscaling, ephemeral runner pods, or have enterprise-scale needs.

---

## 💻 VM Specifications

| Resource   | Recommended Value | Notes                                            |
|------------|------------------|--------------------------------------------------|
| vCPUs      | 8                | 2 vCPUs per runner (4 x 2 = 8)                   |
| RAM        | 16 GB            | 3–4 GB per runner, plus buffer for OS            |
| Disk       | 100 GB SSD       | Fast storage for checkouts and temporary files   |
| Network    | 100 Mbps+        | For API calls and downloads                      |
| OS         | Ubuntu 22.04 LTS | Stable, well-supported, and widely used          |

> **Note:** This setup provides ample resources for 4 concurrent jobs; scale up if jobs become more resource intensive.

---

## 💸 Potential Cost Estimates (Monthly)

**Actual cost depends on cloud provider, region, and reserved/spot vs. on-demand pricing.**

| Provider         | Example Instance Type        | Monthly Cost (approx.) |
|------------------|-----------------------------|------------------------|
| AWS EC2          | m6a.2xlarge (8 vCPU/32 GB)  | ~$300                  |
| Azure            | D8as_v5 (8 vCPU/32 GB)      | ~$280                  |
| Google Cloud     | n2-standard-8 (8 vCPU/32 GB)| ~$320                  |
| DigitalOcean     | 8 vCPU/16 GB, 160 GB SSD    | $120                   |
| Hetzner Dedicated| AX41 (8 vCPU/64 GB/512 GB)  | ~$45                   |

- **Storage:** 100 GB SSD usually ~$10/month extra with most providers.
- **Self-hosted runners:** You only pay for the VM, not per run.  
- **GitHub-hosted runners:** Not applicable here, but would scale with usage.

---

## 🧰 Pre-requisites

- Outbound HTTPS access to GitHub servers.
- Sudo/root access for installing dependencies.
- (Recommended) Dedicated non-root user (e.g., `github-runner`).
- GitHub repository or organization admin access to register runners.

---

## ⚙️ Setup Instructions

### 1. Provision and Prepare the VM

```sh
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y curl jq git
```

### 2. (Optional) Create a Dedicated User

```sh
sudo adduser github-runner
sudo usermod -aG sudo github-runner
# Switch to github-runner for the rest of the setup
sudo su - github-runner
```

### 3. Download and Configure Multiple Runners

#### Download the Runner Software

```sh
mkdir actions-runner && cd actions-runner
curl -o actions-runner-linux-x64.tar.gz -L https://github.com/actions/runner/releases/latest/download/actions-runner-linux-x64.tar.gz
tar xzf actions-runner-linux-x64.tar.gz
```

#### Register 4 Runners (One Directory per Runner)

Replace `ORG/REPO` and `YOUR_RUNNER_TOKEN` with your actual organization/repo and registration token from GitHub UI.

```sh
for i in {1..4}; do
  mkdir runner$i
  cp -r * runner$i/
  cd runner$i
  ./config.sh --url https://github.com/ORG/REPO --token YOUR_RUNNER_TOKEN --name $(hostname)-$i --unattended --labels self-hosted,linux,X64
  cd ..
done
```

#### Install Each Runner as a Service

```sh
for i in {1..4}; do
  cd runner$i
  sudo ./svc.sh install
  sudo ./svc.sh start
  cd ..
done
```

---

## 🏷️ Assigning Runners

- Assign runners to your repository (or a runner group for multiple repos).
- (Optional) Use custom labels to target these runners in your workflow YAML:

```yaml
runs-on: [self-hosted, linux, X64]
```

---

## 📊 Monitoring and Scaling

- Monitor with `htop`/`top`.
- Check GitHub Actions UI for queued jobs.
- If the VM approaches 80%+ CPU or high memory usage, consider scaling up.

---

## 🔒 Security Tips

- Restrict SSH/admin access.
- Keep OS and runner software up to date.
- Use the VM only for GitHub Actions runners.

---

## 📁 Example Directory Layout

```
/home/github-runner/
  actions-runner/
    runner1/
    runner2/
    runner3/
    runner4/
```

---

## 🧩 Example Workflow YAML

```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, X64]
    steps:
      - uses: actions/checkout@v4
      # ... your steps here ...
```

---

## 📝 References

- [Running multiple self-hosted runners per machine](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners-on-your-machine#installing-and-using-multiple-self-hosted-runners-on-the-same-machine)
- [About self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners#supported-platforms)
- [Adding self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/adding-self-hosted-runners)
- [Runner security best practices](https://docs.github.com/en/actions/hosting-your-own-runners/using-self-hosted-runners-in-a-workflow#self-hosted-runner-security-with-github-actions)

---

## ✅ Summary Table

| # Runners | vCPUs | RAM  | Disk  | Suitable For                       |
|-----------|-------|------|-------|------------------------------------|
| 4         | 8     | 16GB | 100GB | API calls, scripting, light builds |

---

**This setup gives you 4 concurrent jobs on one VM, balancing performance and resource efficiency, with easy management and predictable cost.  
No Kubernetes, Helm, or OSS2.0 required for efficient operation at this scale.**