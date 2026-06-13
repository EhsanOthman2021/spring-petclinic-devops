# Spring PetClinic Application

## Overview

This directory contains the Spring PetClinic application code and build scripts. It demonstrates a working Spring Boot application with local, containerized, and Kubernetes deployments.

### Overview of the App

The Spring PetClinic application models a veterinary clinic and provides web pages and REST endpoints to manage:

- Owners and their pets
- Pet types
- Veterinarians and specialties
- Visits (appointments)

It is intentionally simple and suitable for demonstrations of testing, container builds, and deployments. Configuration files for different databases are available under `src/main/resources/`.

## Technology Stack

* Java 21
* Spring Boot
* Maven
* PostgreSQL
* Docker
* Kubernetes

## Prerequisites

* Java 21 or compatible JDK
* Docker
* Maven or use the included Maven wrapper
* Kubernetes CLI (`kubectl`) for cluster deployment

## Project Structure

```text
app/
├── src/
├── pom.xml
├── mvnw
├── mvnw.cmd
└── Dockerfile
```

## Build and Test

Build the application:

```bash
cd app
./mvnw clean package
```

Run tests:

```bash
./mvnw test
```

Validate the project:

```bash
./mvnw validate
```

## Run Locally

Start the application:

```bash
cd app
./mvnw spring-boot:run
```

Open the application at:

```text
http://localhost:8080
```

## Docker

Build the Docker image:

```bash
cd app
docker build -t petclinic .
```

Run the container:

```bash
docker run -p 8080:8080 petclinic
```

Then open:

```text
http://localhost:8080
```

## Kubernetes Deployment

The application is deployed using manifests from the root `k8s/` folder.

Deploy to development namespace:

```bash
kubectl apply -f ../k8s/dev/
kubectl apply -f ../k8s/ingress/petclinic-ingress.yml
```

## Configuration

Application properties are loaded from `src/main/resources/application.properties` and environment-specific files.

Database configuration files are available under `src/main/resources/` for H2, MySQL, and PostgreSQL.

## Health Checks

The application exposes Actuator endpoints used by Kubernetes probes:

* `/livez`
* `/readyz`

## CI/CD Integration

The application is integrated with the DevOps platform using:

* GitLab CI/CD
* Jenkins
* Docker Registry
* Kubernetes
* Prometheus
* Grafana

Typical pipeline stages:

1. Checkstyle validation
2. Unit testing
3. Security scanning
4. Docker build
5. Image push
6. Kubernetes deployment

## Environment URLs

* Development: `dev.petclinic.local`
* Production: `prod.petclinic.local`
