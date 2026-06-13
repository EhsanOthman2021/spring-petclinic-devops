# Disaster Recovery (DR) Notes

Overview
- The project includes IaC (Terraform) and containerized application artifacts which enable reproducible infrastructure and deployments.

Backup strategy (recommended)
- Databases: schedule regular logical backups (pg_dump for Postgres, mysqldump for MySQL) and persist to offsite storage (object store or backup server).
- Persistent volumes: snapshot volumes (cloud provider snapshots) and replicate important data.

Recovery steps
1. Infrastructure recovery:
   - Recreate infrastructure from `terraform/` using `terraform init` + `terraform apply` (ensure state is available or restored).
2. Deploy application:
   - Use CI to rebuild and push images (or use pinned images from registry)
   - Apply Kubernetes manifests in `k8s/` to recreate services and deployments
3. Restore data:
   - Restore database backups into the new DB instance and re-run any required migrations

Rollbacks
- Use image tags and deployment rollbacks: keep previous image tags and use `kubectl rollout undo deployment/petclinic -n <ns>` to rollback.
- Use Terraform state snapshots to rollback infrastructure changes (keep state versioned/backed up).

Testing DR
- Regularly test restore procedures in a sandbox environment.
- Automate backup verification and restore rehearsals.
