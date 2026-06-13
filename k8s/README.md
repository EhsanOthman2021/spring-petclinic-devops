# Kubernetes Deployment

## Overview

This directory contains Kubernetes manifests for deploying the Spring PetClinic application in development and production environments.

## Directory Layout

```text
k8s/
├── dev/
├── prod/
├── ingress/
├── db.yml
└── petclinic.yml
```

## Deployment Environments

### Development

* Namespace: `dev`
* URL: `http://dev.petclinic.local`

Deploy development manifests:

```bash
kubectl apply -f k8s/dev/
kubectl apply -f k8s/ingress/petclinic-ingress.yml
```

### Production

* Namespace: `prod`
* URL: `http://prod.petclinic.local`

Deploy production manifests:

```bash
kubectl apply -f k8s/prod/
kubectl apply -f k8s/ingress/petclinic-ingress.yml
```

## Ingress

Traefik is used as the ingress controller to expose the application externally.

Apply ingress manifest:

```bash
kubectl apply -f k8s/ingress/petclinic-ingress.yml
```

## Database

A PostgreSQL instance is provisioned from `db.yml`.

Apply database manifest:

```bash
kubectl apply -f k8s/db.yml -n dev
kubectl apply -f k8s/db.yml -n prod
```

## Verification

Check cluster resources:

```bash
kubectl get all -n dev
kubectl get all -n prod
```

Check service endpoints:

```bash
kubectl get svc -n dev
kubectl get svc -n prod
```

Check deployment rollouts:

```bash
kubectl rollout status deployment/petclinic -n dev
kubectl rollout status deployment/petclinic -n prod
```

## Secrets and ConfigMaps

This project uses Kubernetes Secrets and ConfigMaps for:

* database credentials
* application properties
* registry credentials

View secrets:

```bash
kubectl get secrets -n dev
kubectl get secrets -n prod
```

View config maps:

```bash
kubectl get configmap -n dev
kubectl get configmap -n prod
```

## Cleanup

Remove resources:

```bash
kubectl delete -f k8s/dev/ -n dev
kubectl delete -f k8s/prod/ -n prod
kubectl delete -f k8s/ingress/petclinic-ingress.yml
kubectl delete -f k8s/db.yml -n dev
kubectl delete -f k8s/db.yml -n prod
```
