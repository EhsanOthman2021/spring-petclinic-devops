# Deploy: Dev & Prod

This project provides Kubernetes manifests for both dev and prod and GitLab CI jobs to automate deployments.

Dev Deployment (automatic from CI)
- GitLab CI job: `deploy-dev` (runs for `dev` branch).
- Steps performed by the job:
  - Create image-pull secret with GitLab registry credentials
  - Apply `k8s/db.yml`
  - Apply `k8s/petclinic.yml`
  - Update Deployment image to `latest-dev` tag and wait for rollout

Trigger manually (local):

```bash
kubectl apply -f k8s/db.yml -n dev
kubectl apply -f k8s/petclinic.yml -n dev
kubectl set image deployment/petclinic petclinic=10.10.10.103:5050/ehsan/spring-petclinic-devops/petclinic:latest-dev -n dev
kubectl rollout status deployment/petclinic -n dev
```

Production Deployment (manual gate)
- GitLab CI job: `deploy-prod` (manual, runs on `main` branch after approval).
- Steps: same as dev but uses `latest-prod` image tag and `prod` namespace.

Best practices
- Use separate configuration (ConfigMap/Secrets) per environment.
- Use image tags (immutable) and provenance (build metadata) rather than `latest` in production.
- Require manual approval or protected branch for production deploys.
