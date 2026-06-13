# Setup Steps

Prerequisites
- Docker installed (for building images)
- Kubernetes cluster access (kubectl configured)
- GitLab CI runner or Jenkins agent with Docker access
- Terraform and Ansible installed for infra automation (if applying)

Quick local setup

1. Build the application jar:

```bash
cd app
./mvnw clean package
```

2. Build and run Docker image:

```bash
cd app
docker build -t petclinic:local .
docker run -p 8080:8080 petclinic:local
```

3. Deploy to a Kubernetes dev cluster (must have `kubectl` configured):

```bash
kubectl apply -f k8s/dev/
kubectl apply -f k8s/ingress/petclinic-ingress.yml
```

CI prerequisites
- Configure GitLab project variables: `GITLAB_REGISTRY_USER`, `GITLAB_REGISTRY_TOKEN`, `SSH_PRIVATE_KEY` (protected/masked)
- Ensure GitLab runner has Docker access (for `docker build`/push) or use a dedicated Docker-enabled agent

Terraform / Ansible
- Terraform: set environment variables required by provider (see `terraform/README.md`)
- Ansible: populate `ansible/inventory.ini` and ensure the CI `SSH_PRIVATE_KEY` can access hosts
