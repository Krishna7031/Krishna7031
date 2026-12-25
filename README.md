<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Sai Krishna, DevOps and DevSecOps engineer. I ship software to places the internet doesn't reach.">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/sai-krishna70310"><b>LinkedIn</b></a> ·
  <a href="https://www.linkedin.com/in/sai-krishna70310/recent-activity/articles/"><b>Newsletter</b></a> ·
  <a href="mailto:krishna70310@gmail.com"><b>Email</b></a>
</p>

At TechBridge, I rebuilt how security products are built, scanned and delivered to sites with **no `docker pull`, no `apt update` and no quick hotfix**. Whatever leaves the building has to work the first time.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/impact-dark.svg">
  <img src="assets/impact-light.svg" width="100%" alt="Build, scan and package in under 30 minutes, was 4 to 5 hours without scans. Product packages of 400 to 600 MB, was 2.5 to 3 GB. One CD pipeline for every product, was 90+ Jenkinsfiles. One script for offline installs, was 7 manual stages. 15 to 20 minutes to rebuild Jenkins, was 4 to 6 hours by hand.">
</picture>

<details>
<summary><b>How I got those numbers</b></summary>
<br>

| Result | What changed |
|---|---|
| **Faster builds** | Moved builds off a hand-kept VM and into Docker, ran scans in parallel, and skipped services that hadn't changed |
| **Smaller packages** | Replaced one oversized base image with multi-stage builds on slim and Alpine images |
| **Fewer pipelines** | Moved each product into one repository, with one CI per product and one CD shared by all |
| **Simpler installs** | Shipped prebuilt images with a guided installer that checks the server first and is safe to re-run |
| **Fast recovery** | Automated daily backups to a second server, with a one-command rebuild |

</details>

## How it ships

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <img src="assets/flow-light.svg" width="100%" alt="Commit to one repository per product. Scan secrets, images, code and runtime. Package in Docker through one shared CD. Cross the air gap. Install with one script and no internet.">
</picture>

- **Security in the pipeline.** Gitleaks, Trivy, SonarQube and OWASP ZAP feed one PDF report, a Teams summary and an AI-ready fix list. If a scanner breaks, the build says so.
- **Databases built for failure.** PostgreSQL in Docker, active-passive and active-active, with failover and split-brain recovery tested and written down.
- **A platform that looks after itself.** 11 Jenkins agents that restart on their own, with Jenkins and SonarQube locked behind Nginx.
- **Standards people follow.** One repository structure for every product, a containerized development guide, and a design for encrypted secrets.

**Next:** one installer for every product, driven by a single site file, with a setup guide that fits on one page.

## Open source

<a href="https://github.com/Krishna7031/airgap-docker">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Krishna7031/airgap-docker/main/docs/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/Krishna7031/airgap-docker/main/docs/assets/logo.svg" width="460" alt="airgap-docker">
  </picture>
</a>

Install Docker CE on an offline Ubuntu server with one verified bundle and one command. Every file is checksummed, releases are GPG-signed, and a failed install rolls back.

[![tests](https://github.com/Krishna7031/airgap-docker/actions/workflows/test.yml/badge.svg)](https://github.com/Krishna7031/airgap-docker/actions/workflows/test.yml)
[![release](https://img.shields.io/github/v/release/Krishna7031/airgap-docker?label=release&color=0d9488)](https://github.com/Krishna7031/airgap-docker/releases)

**[generalscaler-operator](https://github.com/Krishna7031/generalscaler-operator)** · A Kubernetes operator in Python that scales Deployments on Prometheus, Redis or Pub/Sub metrics.

## Writing

<a href="https://www.linkedin.com/in/sai-krishna70310/recent-activity/articles/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/newsletter-dark.svg">
    <img src="assets/newsletter-light.svg" width="100%" alt="DevOps Unplugged, my LinkedIn newsletter on real infrastructure work">
  </picture>
</a>

**Start with:** *PostgreSQL High Availability, Part I.* I built a two-node cluster, broke it on purpose, and learned why a standby database alone isn't enough.

## Toolkit

| Area | Tools |
|---|---|
| **Security** | Trivy · SonarQube · OWASP ZAP · Gitleaks |
| **Delivery** | Jenkins · GitHub Actions · Argo CD · Bash · Python · Groovy |
| **Containers** | Docker · BuildKit · Compose · Kubernetes · Helm |
| **Infrastructure** | Linux · Nginx · Proxmox · AWS · GCP · Terraform · Ansible |
| **Data and monitoring** | PostgreSQL · Prometheus · Grafana |

<p align="center">
  <br>
  <b>Shipping somewhere the internet doesn't reach?</b><br>
  <a href="https://www.linkedin.com/in/sai-krishna70310">Let's talk</a>
</p>
