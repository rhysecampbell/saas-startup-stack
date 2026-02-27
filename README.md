# saas-startup-stack

A production-grade Kubernetes platform demonstrating EKS with Karpenter autoscaling and ArgoCD GitOps deployments.

## Project Structure

```
saas-startup-stack/
├── app/                 # Go REST API
├── infra/terraform/     # Infrastructure as Code
├── gitops/              # ArgoCD manifests
└── .github/workflows/   # CI pipelines
```

## Prerequisites

- AWS CLI configured
- Terraform >= 1.5.0
- kubectl

## Quick Start

```bash
cd infra/terraform
terraform init
terraform apply
```
