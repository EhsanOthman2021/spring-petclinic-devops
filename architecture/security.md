# Security Considerations

Implemented items
- Image scanning: Trivy is integrated into both GitLab CI (`trivy-scan` job) and Jenkins (`Trivy Scan` stage).
- Secrets in CI: pipeline uses CI variables and protected credentials (no hard-coded secrets in repo). The Ansible job reads `SSH_PRIVATE_KEY` from a CI variable.
- Kubernetes Secrets: deploy jobs create `gitlab-registry-secret` for image pulls.

Recommendations / Next steps
- Add dependency scanning (Dependabot or Snyk) to detect vulnerable libraries.
- Move secret storage for production to a secrets manager (HashiCorp Vault, cloud KMS/SSM) and fetch at runtime.
- Enable TLS for ingress and automate certs with `cert-manager` using a `ClusterIssuer`.
- Harden Kubernetes with RBAC and network policies.
- Use image signing (e.g., cosign) and vulnerability gating to prevent bad images in production.

CI security notes
- Ensure `SSH_PRIVATE_KEY` and registry tokens are protected and rotated regularly.
- Restrict `terraform-apply` and `deploy-prod` to protected branches and manual approvals.

## Security Controls

- Trivy filesystem scanning during CI
- Trivy image scanning before deployment
- Kubernetes Secrets for sensitive configuration
- Private container registry authentication
- Readiness and liveness probes
- RBAC-ready Kubernetes architecture
