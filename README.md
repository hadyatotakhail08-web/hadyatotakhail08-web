# Hi, I'm Hadya 👋

Aspiring Cloud / DevOps / Platform Engineer — self-taught, and I design, build, break, and recover my own production platform instead of collecting certificates.

## Why cloud and infrastructure

I spent three years teaching, and what I loved most wasn't the lessons — it was designing the systems around them: progress trackers, data pipelines, feedback loops. When I found cloud engineering, I recognised the same thing with better tools: instead of designing a system for tracking student progress, I get to design **the platform itself** — the servers, the network rules, the security boundaries — from a blank text file.

Cloud, DevOps and Platform engineering are all views of the same job: making systems that work and keep working. My project below touches all three, because I built it end to end — the infrastructure it runs on, the automation that ships it, and the platform that keeps it alive.

## The project: one app, a whole platform designed around it

Instead of tutorials, I designed and built a complete cloud platform for one realistic app — an expense-tracking API, **live in production**: https://app.thehimma.com/health

Every part of the platform is my design, in code:

| Repo | What it is |
| --- | --- |
| [expense-tracker](https://github.com/hadyatotakhail08-web/expense-tracker) | The app + Kubernetes (k3s) + GitOps with ArgoCD + a hand-written Helm chart + CI/CD + real incident write-ups |
| [expense-tracker-infra](https://github.com/hadyatotakhail08-web/expense-tracker-infra) | **The platform, designed in Terraform**: server, network rules, least-privilege permissions, dev/prod environments, budget alerting, drift detection |
| [expense-tracker-ansible](https://github.com/hadyatotakhail08-web/expense-tracker-ansible) | Server automation from the platform's earlier era, proven idempotent and self-healing |

Design decisions I made and why (the creative part):

- **Git is the single source of truth for the cluster.** ArgoCD watches the repo: manual changes in the cluster get reverted automatically, and a git commit applies itself. I proved both directions in production.
- **One writer per concern.** ArgoCD owns the manifests; the CI pipeline only rolls out images. When both tried to manage the same Deployment, they fought — and the fix became a design rule.
- **SSH open only to my IP, HTTPS open to the world, HTTP only for redirects** — security as architecture, not an afterthought
- **Terraform state in S3 with locking** — so two runs can never build conflicting infrastructure
- **Dev and prod as the same code with different values** — a change is proven in dev before it can touch production
- **Manual approval gate on every deploy** — a one-line change turns it into a team workflow
- **A $10/month budget with email alerts** — the platform is designed to be cheap to run, and I pay for it myself
- **Everything verified by breaking it**: probe-kill tests, a pod deleted mid-traffic with zero dropped requests, alert emails timed end to end — a design you haven't tested is a guess

## The headline: I destroyed production on purpose

The platform's final exam was a disaster-recovery drill: `terraform destroy` on the entire AWS stack, then time the rebuild. **~23 minutes from destroy-complete to a fully recovered, live, HTTPS-serving app** — one `terraform apply`, one ArgoCD Application manifest, and git rebuilt the rest. Mid-drill, my internet dropped during the destroy, and I recovered the orphaned Terraform state lock using the crash-recovery flow I'd only ever read about.

Full story in the [main repo](https://github.com/hadyatotakhail08-web/expense-tracker).

## How I learn

Tutorials didn't stick for me — I'd "know" a topic until I needed it. So every phase of my project ends with a write-up: **what I did, why I did it, and which part of the design it belongs to**. And I keep a proper record of my mistakes:

- My own firewall rule locked me out when my home IP changed overnight — a correct design with an unplanned consequence
- Docker silently served old code for days because a named volume shadowed the app — the design looked right and wasn't
- nginx reported "running" while serving nothing — the check that proved it (`ss -tlnp`) is now part of how I verify every design
- CI and ArgoCD fought over the same resource until I made one the sole owner — overlapping authority is a bug, not a feature
- A forgotten dev instance billed me for a month — now the cost design includes a monthly check, not just an alert

Every mistake became a commit, a config fix, and a design rule I keep.

## What I work with

AWS (EC2, IAM, S3, Secrets Manager, Budgets) · Terraform · Kubernetes (k3s) · Helm · ArgoCD · Linux (Ubuntu, systemd, nginx) · Docker & Docker Compose · GitHub Actions (incl. self-hosted runners) · Ansible · Prometheus · Grafana · Alertmanager · Python · Git

## Currently working on

- Re-homing the Prometheus/Grafana/Alertmanager stack onto the Kubernetes cluster
- Multi-arch container builds in CI
- A second real service on the Helm chart, to prove the platform story
- AWS Solutions Architect Associate (exam prep)

## Get in touch

- 📫 [hadyatotakhail@icloud.com](mailto:hadyatotakhail@icloud.com)
- 💼 Open to junior Cloud / DevOps / Platform roles in London
