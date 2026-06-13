# CI/CD Explanation

This project includes two pipeline examples: GitLab CI (`.gitlab-ci.yml`) and Jenkins (`Jenkinsfile`). Both demonstrate the core stages of a modern pipeline.

GitLab CI (`.gitlab-ci.yml`)
- Stages: `test`, `security`, `build`, `push`, `infra-plan`, `infra-apply`, `ansible`, `deploy`
- Key jobs:
  - `checkstyle` / `unit-tests` — run `mvnw` validations and tests
  - `trivy-scan` — filesystem image scan (allow failure)
  - `build-image` / `push-image` — build Docker image and push to configured registry
  - `terraform-plan` / `terraform-apply` — manage infra (manual apply for `main`)
  - `ansible-apply` — optional configuration/appliance job (manual)
  - `deploy-dev` / `deploy-prod` — apply k8s manifests and set image
- Secrets: uses GitLab CI variables for registry credentials and `SSH_PRIVATE_KEY` for Ansible

Jenkins (`Jenkinsfile`)
- Pipeline stages: Checkout, Unit Tests, Build Docker Image, Trivy Scan, Push Docker Image, Deploy to Dev, Verify Deployment
- Uses environment variables and Jenkins credentials for Docker login

Recommendations
- Use a dedicated Docker-enabled runner/agent for build stages
- Add timeouts and resource limits for long-running steps (e.g., `timeout` in Jenkins)
- Protect production deployment steps behind approval gates or branch protections
- Consider shifting secrets retrieval to a secrets manager (Vault) rather than CI variables for production
