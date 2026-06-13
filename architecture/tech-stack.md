# Tech Stack

Application
- Java 21 (Spring Boot)
- Maven

Containerization
- Docker
- Container Registry: GitLab Registry (configured in `.gitlab-ci.yml`) or any registry

Orchestration
- Kubernetes (manifests in `k8s/`)
- Ingress with Traefik (manifests provided)

CI/CD
- GitLab CI (`.gitlab-ci.yml`) — primary pipeline
- Jenkins (`Jenkinsfile`) — optional pipeline present

Infrastructure as Code
- Terraform (`terraform/`)
- Ansible (`ansible/`) for configuration

Monitoring
- Prometheus
- Grafana
- Alertmanager

Security/Scans
- Trivy (image vulnerability scanning in CI)

Notes
- The repo includes sample manifests and pipeline examples intended for learning and demo environments.
