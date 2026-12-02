# CloudDevOpsProject

## Project Overview

CloudDevOpsProject is a complete DevOps implementation for a microservices-based application using Infrastructure as Code, configuration management, CI/CD, Kubernetes, GitOps, container security scanning, and monitoring-ready deployment practices.

The project demonstrates an end-to-end workflow using:

- Terraform
- Ansible
- Jenkins
- Docker
- Trivy
- Kubernetes
- ECR-compatible container registry
- Traefik Ingress Controller
- ArgoCD
- MySQL
- Floci local AWS emulator

> **Environment Note:**
> This project is implemented using **Floci**, a local AWS emulator. It simulates AWS services locally for development and educational purposes. It is not deployed to real AWS infrastructure.

---

# Architecture

The overall workflow is:

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins CI Pipeline
    |
    +--> Build Docker Image
    |
    +--> Trivy Security Scan
    |
    +--> Push Image to ECR-Compatible Registry
    |
    +--> Update Kubernetes Manifest
    |
    +--> Push Manifest Changes to GitHub
    |
    v
ArgoCD
    |
    v
Kubernetes / K3s Cluster
    |
    +--> Frontend
    +--> Authentication Service
    +--> Roadmap Service
    +--> MySQL
    |
    v
Traefik Ingress
    |
    v
Application Access
```

---

# Application Components

The application consists of three main microservices and a MySQL database.

## Frontend Service

Technology:

```text
Node.js
```

Container port:

```text
3000
```

Main environment variables include:

```text
AUTH_SERVICE_URL
ROADMAP_SERVICE_URL
SESSION_SECRET
```

---

## Authentication Service

Technology:

```text
Python / Flask
```

Container port:

```text
5000
```

Health endpoint:

```text
/health
```

Database configuration uses:

```text
DB_HOST
DB_PORT
DB_NAME
DB_USER
DB_PASSWORD
```

The service creates and uses the users table inside MySQL.

---

## Roadmap Service

Technology:

```text
Java / Spring Boot
```

Container port:

```text
8080
```

Main API endpoint:

```text
/api/roadmap
```

---

## Database

Database engine:

```text
MySQL 8.0
```

The Kubernetes deployment uses a StatefulSet and persistent storage.

---

# Repository Structure

```text
CloudDevOpsProject/
│
├── ansible/
│
├── argocd/
│   └── application.yaml
│
├── auth-service/
│
├── frontend/
│
├── roadmap-service/
│
├── k8s/
│   ├── auth/
│   ├── frontend/
│   ├── mysql/
│   ├── roadmap/
│   ├── configmap.yaml
│   ├── ingress.yaml
│   ├── namespace.yaml
│   ├── secret.yaml
│   └── storageclass.yaml
│
├── terraform/
│
├── vars/
│   └── microservicePipeline.groovy
│
└── README.md
```

---

# Infrastructure Provisioning with Terraform

Terraform is used to provision the required simulated AWS infrastructure.

The Terraform implementation includes:

- VPC
- Public subnets
- Private subnets
- Internet Gateway
- NAT Gateway
- Network ACL configuration
- Jenkins EC2 instance
- Security Group
- ECR repositories
- EKS cluster
- Node group definitions
- S3 backend for Terraform state

---

## Network Design

VPC CIDR:

```text
10.0.0.0/16
```

Public subnets:

```text
10.0.1.0/24
10.0.2.0/24
```

Private subnets:

```text
10.0.11.0/24
10.0.12.0/24
```

Availability Zones:

```text
us-east-1a
us-east-1b
```

---

## Terraform State

Terraform state is stored in the simulated S3 backend:

```text
clouddevopsproject-tfstate
```

---

## ECR Repositories

Separate repositories are used for:

```text
clouddevopsproject-auth-service
clouddevopsproject-frontend
clouddevopsproject-roadmap-service
```

---

# Jenkins Infrastructure

Jenkins runs inside a Floci-provisioned EC2 environment.

Jenkins is exposed locally through:

```text
http://<VM-IP>:30000
```

The Jenkins server is provisioned and configured using Terraform and Ansible.

---

# Configuration Management with Ansible

Ansible is used to configure the Jenkins EC2 environment.

The configuration installs and manages:

- Java
- Jenkins
- Docker
- Git
- Trivy

Ansible roles are used to keep the configuration modular and maintainable.

A dynamic inventory is used to target the Jenkins EC2 instance.

---

# Jenkins CI Pipeline

Each microservice has its own CI pipeline.

The common pipeline logic is maintained in:

```text
vars/microservicePipeline.groovy
```

This acts as the Jenkins Shared Library pipeline implementation.

The CI pipeline performs the following stages:

```text
Build
  |
  v
Security Scan
  |
  v
Push Image
  |
  v
Delete Local Image
  |
  v
Update Kubernetes Manifest
  |
  v
Push Manifest Changes to GitHub
```

---

## Pipeline Stages

### Build

Builds the Docker image for the selected microservice.

---

### Scan

Uses Trivy to scan container images.

Trivy currently reports detected vulnerabilities without automatically failing the pipeline.

---

### Push

Pushes the Docker image to the Floci ECR-compatible registry.

Registry address:

```text
floci-aws-ecr-registry:5000
```

---

### Delete Local Image

Removes the locally built image after it has been pushed.

This reduces Docker disk usage on the Jenkins environment.

---

### Update Manifests

Updates the corresponding Kubernetes Deployment manifest with the new image tag.

---

### Push Manifests

Pushes the manifest update back to GitHub.

Jenkins uses a GitHub Personal Access Token stored securely as a Jenkins credential.

---

# Kubernetes Deployment

The application runs in the namespace:

```text
ivolve
```

The Kubernetes configuration includes:

- Namespace
- ConfigMap
- Secret
- Deployment for each microservice
- Service for each microservice
- MySQL StatefulSet
- MySQL headless Service
- PersistentVolume
- PersistentVolumeClaim
- StorageClass
- Ingress

---

# Kubernetes Services

The main services are:

```text
frontend
auth-service
roadmap-service
mysql
```

---

# MySQL Persistent Storage

A local PersistentVolume is used for MySQL.

Example storage path:

```text
/data/mysql
```

Storage class:

```text
ivolve-storage
```

PersistentVolume reclaim policy:

```text
Retain
```

> **Important:**
> The current MySQL volume uses a `hostPath`-based PersistentVolume. This is suitable for this local lab environment but should not be used as a production storage solution.

---

# Traefik Ingress Controller

Traefik is used as the Kubernetes Ingress Controller.

It was installed using Helm.

Example installation:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
```

```bash
helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace
```

The application Ingress uses:

```yaml
ingressClassName: traefik
```

Traffic flow:

```text
Client
  |
  v
Traefik LoadBalancer Service
  |
  v
Traefik Pod
  |
  v
Ingress Rules
  |
  v
Frontend Service
  |
  v
Frontend Pod
```

---

# ArgoCD GitOps Deployment

ArgoCD is used for Continuous Deployment.

Jenkins handles CI, while ArgoCD handles synchronization from GitHub to Kubernetes.

The workflow is:

```text
Developer
   |
   v
GitHub
   |
   v
Jenkins
   |
   +--> Build
   +--> Scan
   +--> Push Image
   +--> Update Manifest
   +--> Push Manifest
   |
   v
GitHub
   |
   v
ArgoCD
   |
   v
Kubernetes
```

---

# ArgoCD Application

The ArgoCD Application is defined in:

```text
argocd/application.yaml
```

Repository:

```text
https://github.com/mariam2996/CloudDevOpsProject.git
```

Branch:

```text
main
```

Manifest path:

```text
k8s
```

Destination namespace:

```text
ivolve
```

Automatic synchronization configuration:

```yaml
syncPolicy:
  automated:
    selfHeal: true
    prune: false
```

---

## Why prune is disabled

`prune` is intentionally disabled because the application currently manages a MySQL PersistentVolume.

With:

```yaml
prune: true
```

removing a resource manifest from Git could cause ArgoCD to automatically delete the Kubernetes resource.

For this lab, the safer configuration is:

```yaml
prune: false
```

while still enabling:

```yaml
selfHeal: true
```

This allows ArgoCD to restore manual configuration changes back to the Git-defined state.

---

# ArgoCD Verification

Check the Application:

```bash
kubectl get applications -n argocd
```

Expected state:

```text
Synced
Healthy
```

Check ArgoCD Pods:

```bash
kubectl get pods -n argocd
```

---

# Kubernetes Verification

Check cluster status:

```bash
kubectl get nodes
```

Check all Pods:

```bash
kubectl get pods -A
```

Check application Pods:

```bash
kubectl get pods -n ivolve
```

Expected running application components:

```text
frontend
auth-service
roadmap-service
mysql
```

---

# Floci Registry Configuration

The Floci container registry uses HTTP rather than HTTPS.

K3s therefore requires a registry mirror configuration.

Inside the K3s environment:

```text
/etc/rancher/k3s/registries.yaml
```

The following mirror is required:

```yaml
mirrors:
  "floci-aws-ecr-registry:5000":
    endpoint:
      - "http://floci-aws-ecr-registry:5000"
```

Without this configuration, Kubernetes may fail with:

```text
http: server gave HTTP response to HTTPS client
```

After modifying the registry configuration, K3s must be restarted for the setting to take effect.

> This registry configuration is specific to the local Floci lab environment.

---

# Local Floci Endpoints

Floci services are exposed locally.

Main AWS emulator endpoint:

```text
http://127.0.0.1:4566
```

Floci UI:

```text
http://localhost:4500
```

Floci API UI:

```text
http://localhost:4501
```

Kubernetes API forwarding:

```text
https://localhost:6500
```

---

# AWS CLI Environment

The AWS CLI is configured to communicate with Floci.

Typical environment variables:

```bash
export AWS_DEFAULT_REGION=us-east-1
export AWS_ENDPOINT_URL=http://127.0.0.1:4566
export AWS_PAGER=""
```

AWS credentials are required for the simulated IAM user used to access EKS.

Secrets must not be committed to GitHub.

---

# Resource Considerations

The full environment runs:

- Floci
- K3s
- Kubernetes system components
- Jenkins EC2 simulation
- ArgoCD
- Traefik
- Application microservices
- MySQL

This environment is resource intensive.

Low memory or disk space may cause:

```text
DiskPressure
Evicted Pods
API Server Timeouts
Probe Failures
Image Pull Failures
```

During testing, disk pressure was resolved by cleaning unused Docker resources and ensuring sufficient free disk space.

A practical local environment should provide enough CPU, RAM, and disk capacity for all components.

---

# Security Notes

The project demonstrates DevOps concepts in a local educational environment.

The following items should be improved before production use:

- Do not store Kubernetes secrets directly in Git.
- Use a production-grade secrets management solution.
- Use TLS-enabled private registries.
- Use managed or distributed persistent storage.
- Configure stricter Trivy pipeline failure thresholds.
- Use production Kubernetes worker nodes.
- Enable appropriate ArgoCD RBAC.
- Review Kubernetes resource requests and limits.
- Configure monitoring and alerting.

---

# End-to-End Deployment Flow

The final automation flow is:

```text
1. Developer pushes code to GitHub

2. Jenkins detects or runs the microservice pipeline

3. Jenkins builds the Docker image

4. Trivy scans the image

5. Jenkins pushes the image to the ECR-compatible registry

6. Jenkins updates the Kubernetes manifest with the new image tag

7. Jenkins pushes the manifest update to GitHub

8. ArgoCD detects the Git change

9. ArgoCD synchronizes the Kubernetes cluster

10. Kubernetes performs the deployment rollout

11. Traefik routes traffic to the frontend service
```

This provides a complete CI/CD and GitOps workflow.

---

# Current Project Status

The following components have been implemented and tested:

```text
Terraform Infrastructure        Completed
Ansible Jenkins Configuration   Completed
Docker Image Builds             Completed
Trivy Security Scanning         Completed
Jenkins CI Pipelines            Completed
Kubernetes Deployment           Completed
MySQL Persistent Storage        Completed
Traefik Ingress                 Completed
ArgoCD Installation             Completed
ArgoCD GitOps Application       Completed
Application Synchronization     Synced
```

---

# Repository

GitHub Repository:

```text
https://github.com/mariam2996/CloudDevOpsProject
```

---

# Notes

This project is designed as a DevOps final project and demonstrates the integration of Infrastructure as Code, configuration management, CI, container security, Kubernetes orchestration, ingress routing, and GitOps deployment in a complete automated workflow.
