# PaySecure – Kubernetes Manifests

This repository contains Kubernetes manifests used to deploy
the PaySecure payment application on Amazon EKS.

## Components
- Deployments and Services
- Ingress (ALB / NGINX)
- ConfigMaps and Secrets (externalized)
- Horizontal Pod Autoscaler (HPA)
- Health probes and rolling updates

## Deployment Strategy
- Zero-downtime rolling deployments
- GitOps-based deployment workflow
- Environment-specific configurations

## Security
- Kubernetes RBAC
- Non-root containers
- Secrets managed outside source control
