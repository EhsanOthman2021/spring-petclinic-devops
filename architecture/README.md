## Architecture Documentation

This folder contains concise architecture and operational documentation for the Spring PetClinic DevOps project. Use these files to understand the system, reproduce environments, and operate the service.

Quick links

- `tech-stack.md` — technology stack and core components
- `setup-steps.md` — prerequisites and how to bootstrap a developer environment
- `deploy.md` — deploy steps for dev and prod (manual and CI-driven)
- `cicd.md` — CI/CD pipelines (GitLab CI and Jenkins) and pipeline flow
- `monitoring.md` — Prometheus/Grafana/Alertmanager deployment and checks
- `security.md` — security controls, scans, and recommended improvements
- `dr.md` — disaster recovery guidance and backup recommendations
- `architecture-diagram.svg` — visual architecture diagram (open in browser)

How to use these docs

1. Read `tech-stack.md` to understand the components used.
2. Follow `setup-steps.md` to prepare your environment.
3. Review `cicd.md` and `deploy.md` to see how builds and deployments are automated.
4. Open `architecture-diagram.svg` for a visual overview.

Infrastructure at a glance

This sample deployment separates concerns across VMs and services for clarity (example mapping used in the project):

- VM101: Kubernetes master
- VM102: Kubernetes worker
- VM103: GitLab + Container Registry
- VM104: Jenkins
- VM105: Monitoring stack (Prometheus/Grafana)
- VM106: Terraform & Ansible automation host

## Project Resources & Access Links

### Source Code Repository

| Service | URL |
|----------|-----|
| GitHub Repository | https://github.com/EhsanOthman2021/spring-petclinic-devops.git |

### Application

| Environment | URL |
|-------------|-----|
| Development Environment (Internal DNS) | http://dev.petclinic.local/ |
| Production Environment (Internal DNS) | http://prod.petclinic.local/ |

### CI/CD Platform

| Service | URL |
|----------|-----|
| GitLab | http://51.158.200.135:8083/ |
| Jenkins | http://51.158.200.135:8084/ |

### Monitoring & Observability

| Service | URL |
|----------|-----|
| Prometheus | http://51.158.200.135:30090/ |
| Grafana | http://51.158.200.135:31270/ |

### Collaboration & Notifications

| Service | URL |
|----------|-----|
| Slack Workspace | https://app.slack.com/client/T0B9UH0L2TS/C0B8JQJFH2T |

Contact / Ownership

If you need changes or additions to these docs, open an issue or create a PR against this repository. The author/maintainer is listed in the root README.

License

Content follows the repository license.
