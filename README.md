# Spring PetClinic DevOps Platform

## Overview

This repository contains a full DevOps platform for the Spring PetClinic sample application. It demonstrates end-to-end automation for build, test, deployment, infrastructure provisioning, and monitoring.

### Overview of the App

Spring PetClinic is a sample Java Spring Boot application that demonstrates core CRUD operations for a veterinary clinic: managing owners, pets, visits, and vets. It is intended for learning and demo purposes and is used here to show CI/CD, containerization, Kubernetes deployments, and monitoring.

- Language: Java (Spring Boot)
- Packaging: Jar, containerized with Docker
- Database: Configurable (H2 for quick dev, PostgreSQL/MySQL for production)
- Typical runtime URL: http://localhost:8080 (or cluster ingress host)

Use the `app/` folder to build, test, and containerize the application; deploy manifests live in `k8s/`.

## Contents

* `app/` - Spring PetClinic application source, Dockerfile, and Maven wrapper.
* `k8s/` - Kubernetes manifests for development and production environments.
* `terraform/` - Terraform configuration for infrastructure provisioning.
* `ansible/` - Ansible automation for server configuration and node setup.
* `monitoring/` - Prometheus, Grafana, and Alertmanager manifests.
* `docker-compose.yml` / `docker-compose-prod.yml` - local and production compose definitions.

## Key Features

* GitLab CI/CD and Jenkins pipelines
* Docker image build and push
* Kubernetes deployment with ingress and PostgreSQL
* Infrastructure as Code using Terraform and Ansible
* Monitoring and alerting via Prometheus, Grafana, and Alertmanager
* Local and production deployment support

## Quick Start

Prerequisites:

* Docker
* Kubernetes CLI (`kubectl`)
* Maven or Maven Wrapper
* Terraform
* Ansible

Basic flow:

```bash
# Build and test the application
cd app
./mvnw clean package

# Deploy Kubernetes manifests for development
kubectl apply -f ../k8s/dev/
kubectl apply -f ../k8s/ingress/petclinic-ingress.yml
```

## Architecture

### Infrastructure

| VM    | Purpose                        |
| ----- | ------------------------------ |
| VM101 | Kubernetes Master              |
| VM102 | Kubernetes Worker              |
| VM103 | GitLab & Container Registry    |
| VM104 | Jenkins                        |
| VM105 | Monitoring Stack               |
| VM106 | Terraform & Ansible Automation |

### CI/CD Workflow

1. Developer pushes code to GitLab.
2. GitLab CI runs static analysis, tests, security scanning, Docker build, and image push.
3. Kubernetes deployment is updated from the registry.
4. Jenkins manages production deployment.
5. Prometheus collects metrics and Grafana visualizes dashboards.
6. Alertmanager routes alerts for critical issues.

## Environments

### Development

* Namespace: `dev`
* URL: `dev.petclinic.local`

### Production

* Namespace: `prod`
* URL: `prod.petclinic.local`

## Monitoring

* Prometheus for metrics collection
* Grafana for dashboards
* Alertmanager for incident notification

## Infrastructure as Code

* `terraform/` manages Proxmox resources and environment provisioning.
* `ansible/` configures nodes, installs dependencies, and prepares the cluster.

## Project Structure

* `app/` - application source and build artifacts
* `k8s/` - Kubernetes manifests and deployment definitions
* `terraform/` - infrastructure provisioning code
* `ansible/` - automation playbooks and inventory
* `monitoring/` - observability services and rules

## License

This project is provided under the terms of the existing repository license.

## Author

Ehsan Othman
