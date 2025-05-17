# Platform Kubernetes Configuration

This repository contains Kubernetes configurations for the Platform application using Kustomize for environment-specific deployments. It is designed to work with **ArgoCD** for GitOps-based continuous deployment.

## Repository Structure

```bash
├── apps/                  # App-specific manifests
│   ├── backend/
│   │   ├── base/          # Shared Deployment, Service YAML
│   │   └── overlays/      # Env-specific patches
│   │       ├── staging/   # Staging environment config
│   │       └── prod/      # Production config
│   └── frontend/
│       ├── base/
│       └── overlays/
│           ├── staging/
│           └── prod/
├── infrastructure/        # Cluster-wide resources
│   ├── base/              # Namespaces, network policies
│   ├── cert-manager/      # TLS certificate configuration
│   └── overlays/
│       ├── staging/
│       └── prod/
├── argocd/                # ArgoCD application definitions
└── clusters/              # Environment entry points for ArgoCD
    ├── staging/           # Kustomization pointing to overlays/staging
    └── prod/              # Points to overlays/prod
```

## Components

### Backend (platform-backend)

- **Base**: Common deployment, service, and ingress configuration
- **Staging**: Single replica, moderate resources (128Mi-256Mi), info logging
- **Prod**: Single replica, higher resources (512Mi-1Gi), production logging

### Frontend (platform-frontend)

- **Base**: Common deployment, service, and ingress configuration
- **Staging**: Single replica, moderate resources (64Mi-128Mi), staging environment
- **Prod**: Single replica, higher resources (256Mi-512Mi), production environment

### Infrastructure

- **Namespaces**: `platform-staging` and `platform-prod`
- **Network Policies**: Security policies for inter-pod communication
- **Cert-Manager**: TLS certificates managed via Terraform ClusterIssuers

## Deployment

### Using ArgoCD UI

1. Access ArgoCD at `https://argocd.example.com`
2. Create a new application with:
   - **Repository**: `https://github.com/1devspace/platform-k8s-config.git`
   - **Path**: `clusters/staging` or `clusters/prod`
   - **Namespace**: `platform-staging` or `platform-prod`

### Using Kustomize directly

```bash
# Deploy to staging
kubectl apply -k clusters/staging/

# Deploy to production
kubectl apply -k clusters/prod/
```

## Environment Differences

| Feature | Staging | Production |
|---------|---------|------------|
| Replicas | 1 | 1 |
| Backend Memory | 128Mi-256Mi | 512Mi-1Gi |
| Frontend Memory | 64Mi-128Mi | 256Mi-512Mi |
| Log Level | info | info |
| Domain | dev.example.com, api.dev.example.com | app.example.com, api.example.com |

## Secrets Management

Secrets are managed via AWS Secrets Manager and synced using the CSI Secrets Store Driver:

- **Staging**: `platform-staging-backend`, `platform-staging-frontend`
- **Prod**: `platform/prod/backend`, `platform/prod/frontend`

ServiceAccounts use IAM Roles for Service Accounts (IRSA) to access secrets.

## Prerequisites

- EKS cluster (managed by `platform-kube-infra` Terraform)
- NGINX Ingress Controller
- cert-manager with ClusterIssuers
- CSI Secrets Store Driver with AWS Provider
- ExternalDNS for automatic DNS management

## Current Domain Configuration

| Environment | Service | URL |
|-------------|---------|-----|
| Production | Frontend | https://app.example.com |
| Production | Backend API | https://api.example.com |
| Staging | Frontend | https://dev.example.com |
| Staging | Backend API | https://api.dev.example.com |
| - | ArgoCD | https://argocd.example.com |

## ECR Repositories

| Repository | URL | Tags |
|------------|-----|------|
| Backend | `123456789012.dkr.ecr.us-west-2.amazonaws.com/platform-backend` | `staging-latest`, `prod-latest` |
| Frontend | `123456789012.dkr.ecr.us-west-2.amazonaws.com/platform-frontend` | `staging-latest`, `prod-latest` |
