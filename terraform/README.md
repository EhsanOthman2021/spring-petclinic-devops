# Terraform

## Purpose

This directory contains Terraform configuration used to provision infrastructure resources in a Proxmox environment.

## Prerequisites

* Terraform installed
* Access to the Proxmox API
* Required credentials configured as environment variables or Terraform variable files

## Variables

Required variables:

* `TF_VAR_pm_api_url`
* `TF_VAR_pm_api_token_id`
* `TF_VAR_pm_api_token_secret`

Optional variables may be defined in a `.tfvars` file for environment-specific settings.

## Commands

Initialize the working directory:

```bash
cd terraform
terraform init
```

Validate configuration:

```bash
terraform validate
```

Create an execution plan:

```bash
terraform plan
```

Apply the plan:

```bash
terraform apply
```

## Notes

* Keep sensitive values out of source control.
* Use `.tfvars` files or environment variables for secrets.
* Confirm the Proxmox provider version if the environment changes.
