# Ansible Automation

## Overview

This directory contains Ansible automation for server configuration and software installation across the DevOps environment.

## Managed Hosts

* Kubernetes master node
* Kubernetes worker node
* GitLab server
* Jenkins server
* Monitoring server

## Inventory

The inventory file is `inventory.ini`.

## Run Playbook

Execute the playbook:

```bash
cd ansible
ansible-playbook -i inventory.ini playbook.yml
```

## Verify Connectivity

Test host connectivity:

```bash
cd ansible
ansible all -i inventory.ini -m ping
```

## Notes

* Keep SSH access configured for all managed hosts.
* Use vault or environment variables for sensitive credentials.

## CI Integration

The GitLab CI job `ansible-apply` uses a temporary SSH directory during the pipeline. To enable CI to connect to targets, set the following CI variable in your project settings:

- `SSH_PRIVATE_KEY` — the private key content (masked/protected variable).

What the job does:

- Writes `SSH_PRIVATE_KEY` into `.ci_ssh/id_rsa` with `600` permissions.
- Uses `ssh-keyscan` to populate `.ci_ssh/known_hosts` from the IP addresses listed in `inventory.ini`.
- Mounts `.ci_ssh` into the Ansible container as `/root/.ssh` (read-only) and passes `--private-key=/root/.ssh/id_rsa` to `ansible-playbook`.

If you prefer agent-based key forwarding or a different key management approach, update the CI job accordingly.
