<h1 align="center">Hi, I'm Sai Krishna</h1>

<p align="center">
  <b>I ship security software to servers that will never touch the internet.</b><br/>
  DevOps and DevSecOps engineer at TechBridge, India
</p>

<p align="center">
  <a href="https://krishna7031.github.io">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sai-krishna70310">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sai-krishna70310/recent-activity/articles/">Newsletter</a> &nbsp;·&nbsp;
  <a href="mailto:krishna70310@gmail.com">Email</a>
</p>

When a client's network is sealed off, nothing can be downloaded later. Whatever they need has to be in the box, and it has to work the first time. I look after that whole journey, from a Git commit to a running product: pipelines, security scanning, images, databases, installers and recovery.

Here's what changed:

| | Before | Now |
|---|---|---|
| **Release build**<br/>~90% faster | 4–5 hours, unscanned | Under 30 minutes, four security scanners |
| **Product package**<br/>~80% smaller | 2.5–3 GB | 400–600 MB |
| **Jenkins recovery**<br/>over 90% faster | 4–6 hours by hand | 15–20 minutes, one command |
| **Client install** | 7 manual stages | One offline script |
| **Pipelines** | 90+ Jenkinsfiles | One CI per product, one shared CD |

## How it fits together

```mermaid
flowchart TB
    subgraph CI ["Jenkins CI, on 11 self-restarting agents"]
        direction LR
        A["One repository<br/>per product"] --> B["Multi-stage<br/>image builds"] --> C["Gitleaks, Trivy,<br/>SonarQube, ZAP"] --> R["PDF report,<br/>Teams alert"]
    end
    subgraph CD ["One shared CD for all products"]
        direction LR
        D["Collect images<br/>and config"] --> E["Offline package<br/>400–600 MB"]
    end
    subgraph SITE ["Client site, no internet"]
        direction LR
        F["Check the<br/>server"] --> G["Install Docker,<br/>load images"] --> H["Set up<br/>PostgreSQL"] --> I["Product<br/>running"]
    end
    CI --> CD --> SITE
    classDef box fill:none,stroke:#8b949e
    classDef group fill:none,stroke:#8b949e,stroke-dasharray:4
    class A,B,C,R,D,F,G,H box
    classDef key fill:none,stroke:#2f81f7,stroke-width:2px
    class CI,CD,SITE group
    class E,I key
```

## Problems I enjoyed solving

### Cutting a 3 GB package to 500 MB
Every service inherited one shared base image that carried the dependencies of all the others. Now each service has its own multi-stage build on a slim image, with cached layers and only the packages it needs at runtime. I also took the process manager out of the containers, because it kept them looking "healthy" after the app inside had crashed.

> The biggest win came from deleting something, not adding it.

### Installing where `apt` can't reach anything
The installer turns its bundled packages into a temporary local repository, so dependencies resolve just as they would online. It supports Ubuntu, RHEL-compatible and Amazon Linux, and can set up a 2–4 node PostgreSQL cluster too.

> It checks the whole server before it changes anything, and it's safe to run again. The engineer on site shouldn't have to be nervous.

### PostgreSQL that survives losing a node
I moved PostgreSQL from bare metal to Docker in two designs: active-passive with streaming replication, and active-active with AWS `pgactive`. Together they passed 59 documented checks. In the installer, a former primary refuses to start if another node has taken over.

> Why not Patroni? With only two nodes, etcd loses quorum when one fails, so automatic failover isn't safe. I chose the simpler design on purpose.

### A pipeline that can't pass by accident
Four scanners cover secrets, images, source code and the running application, inside containers with CPU, memory and process limits. Each build ends in one PDF report and a prioritized fix list, so developers know where to start.

> If a scanner breaks, the build is marked unstable. Missing results should never look like good news.

<details>
<summary><b>A few more: disaster recovery, privileged access, standards</b></summary>

<br/>

- **Disaster recovery.** Daily Jenkins backups, integrity-checked and copied to a second server every 6 hours. One script rebuilds everything from a fresh VM.
- **Privileged access platform.** Packaged the web application, native SSH/RDP/VNC session proxy and custom extensions into one image, with PostgreSQL beside it.
- **Networking.** Built bridge networking for all our products, replacing host networking.
- **Standards.** Wrote the company's one-repository-per-product standard and a 16-chapter guide that takes developers from Linux VMs to Docker.

</details>

## Open source

### [airgap-docker](https://github.com/Krishna7031/airgap-docker) &nbsp;[![tests](https://github.com/Krishna7031/airgap-docker/actions/workflows/test.yml/badge.svg)](https://github.com/Krishna7031/airgap-docker/actions/workflows/test.yml)
I built this for anyone who has to install Docker on an Ubuntu server with no internet. You get one verified bundle, with checksums on every file, GPG-signed releases, reproducible archives and automatic rollback. It has 54 unit tests, and CI runs a real install with the network switched off.

```bash
make bundle          # on a machine with internet
sudo ./install.sh    # on the server without it
```

### [generalscaler-operator](https://github.com/Krishna7031/generalscaler-operator)
A Kubernetes operator in Python that scales Deployments on Prometheus, Redis or Pub/Sub metrics. It can cap replicas to an hourly budget, and uses cooldowns and rate limits to prevent sudden swings.

## What I'm working on now

- **One installer for every product.** A single site file replaces the per-product scripts. Target: about 200 install questions down to 25, and a one-page installation guide.
- **Shift-left delivery.** A design that gives developers security feedback in about 15 minutes, before code is merged, with checks a branch can't switch off.

## Writing

I write **[DevOps Unplugged](https://www.linkedin.com/in/sai-krishna70310/recent-activity/articles/)**, a LinkedIn newsletter about real infrastructure work, including the parts that broke. *PostgreSQL High Availability, Part I* is a good place to start.

## Say hello

If you're shipping software to places the internet can't reach, or just stuck on a stubborn pipeline, I'd be glad to compare notes. Find me on **[LinkedIn](https://www.linkedin.com/in/sai-krishna70310)** or at **[krishna70310@gmail.com](mailto:krishna70310@gmail.com)**.
