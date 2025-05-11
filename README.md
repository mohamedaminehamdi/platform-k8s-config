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

