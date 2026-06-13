# Project Overview — Spring PetClinic DevOps

This document summarizes what this repository implements from the course's "Project Requirements & Expectations". It focuses only on features and practices that are present in the codebase.

## Project purpose
Spring PetClinic is a sample Java Spring Boot application used here to demonstrate a production-like DevOps workflow: build, test, containerize, deploy, provision infrastructure, and monitor the application across development and production environments.

## Implemented requirements (mapping to the guideline)

- Dockerize Your Application
  - Implemented: `app/Dockerfile` (multi-stage build).
  - Image build/push is integrated in CI: `.gitlab-ci.yml` (`build-image`, `push-image`) and `Jenkinsfile` (build & push stages).

- Deploy the Application in Multiple Environments (Dev & Prod)
  - Kubernetes manifests available in `k8s/` with separate `dev/` and `prod/` folders and `k8s/ingress/petclinic-ingress.yml` hosts configured for `dev.petclinic.local` and `prod.petclinic.local`.
  - CI/CD deploy stages: GitLab jobs `deploy-dev` (automatic for `dev`) and `deploy-prod` (manual for `main`) in `.gitlab-ci.yml`.

- Run Tests on the Application
  - Unit tests are present and executed via Maven Wrapper: `./mvnw test` (used in CI `unit-tests` and in `Jenkinsfile` stage `Unit Tests`).

- Container Orchestration with Kubernetes
  - YAML manifests: `k8s/petclinic.yml`, `k8s/db.yml`, `k8s/dev/`, `k8s/prod/` and ingress in `k8s/ingress/`.
  - The repo contains instructions and scripts to apply these manifests (`k8s/README.md`).

- Automate Deployment (CI/CD Pipeline)
  - GitLab CI pipeline: `.gitlab-ci.yml` implements stages for testing, security scan, build, push, infra plan/apply, ansible, and deploy.
  - Jenkins pipeline: `Jenkinsfile` implements build, tests, Trivy scan, push and deploy stages.
  - Pipelines perform build → test → image → push → deploy flows. Production deployments require manual approval (configured in pipelines).

- Create IaC (Infrastructure as Code) Templates
  - Terraform configuration present in `terraform/` (init/plan/apply used by GitLab CI job `terraform-plan` / `terraform-apply`).

- Monitor the Application
  - Monitoring manifests and configuration are in `monitoring/` (Prometheus, Grafana, Alertmanager). See `monitoring/README.md`.

- Think About Security (DevSecOps)
  - Image scanning: Trivy integrated in GitLab CI (`trivy-scan`) and Jenkinsfile (`Trivy Scan`).
  - Secrets: CI creates Kubernetes image-pull secrets as part of deploy stages (see `.gitlab-ci.yml`).
  - Secure CI practices: pipeline uses CI variables/credentials (no plaintext secrets in repo). Ansible CI job is configured to read `SSH_PRIVATE_KEY` from a protected CI variable.

## Quick commands (local dev)

Build and run app locally with Maven and Docker:

```bash
# build jar
cd app
./mvnw clean package

# build docker image
docker build -t petclinic:local .

docker run -p 8080:8080 petclinic:local
```

Apply development Kubernetes manifests (cluster required):

```bash
kubectl apply -f k8s/dev/
kubectl apply -f k8s/ingress/petclinic-ingress.yml
```

Run tests:

```bash
cd app
./mvnw test
```

## Where to look for artifacts

- Application: `app/`
- Dockerfile: `app/Dockerfile`
- Kubernetes manifests: `k8s/`
- CI pipelines: `.gitlab-ci.yml` and `Jenkinsfile`
- Terraform: `terraform/`
- Monitoring: `monitoring/`
- Security scan examples: `.gitlab-ci.yml` (`trivy-scan`) and `Jenkinsfile` (`Trivy Scan`)
- Ansible automation: `ansible/` (playbook and inventory)

---

This overview intentionally documents only features present in the repository (per request). If you want, I can expand this into a `docs/` folder with separate pages (Architecture, CI/CD, Security, DR plan) next.