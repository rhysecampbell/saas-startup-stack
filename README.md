# saas-startup-stack

[![CI - Tenki Cloud](https://github.com/NanaGyamfiPrempeh30/saas-startup-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/NanaGyamfiPrempeh30/saas-startup-stack/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A production-grade Kubernetes platform demonstrating EKS with Karpenter autoscaling, ArgoCD GitOps deployments, and CI/CD pipeline benchmarking between Tenki Cloud and GitHub Actions.

![Architecture Diagram](docs/architecture-diagram.png)

## Project Overview

This project showcases a complete DevOps workflow:

- **Infrastructure as Code** - 86 AWS resources managed by Terraform
- **GitOps Deployments** - ArgoCD managing dev and prod environments
- **Intelligent Autoscaling** - Karpenter for node provisioning + HPA for pod scaling
- **Multi-Architecture Builds** - Container images supporting AMD64 and ARM64 (Graviton)
- **CI/CD Benchmarking** - Performance comparison between Tenki Cloud and GitHub Actions

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         GitHub Repository                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │
│  │ app/        │  │ infra/      │  │ gitops/     │                 │
│  │ (Go API)    │  │ (Terraform) │  │ (ArgoCD)    │                 │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                 │
└─────────┼────────────────┼────────────────┼─────────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Tenki Cloud Runners                              │
│         tenki-standard-medium-4c-8g (4 vCPU, 8GB RAM)              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Build & Test ──► Docker Multi-Arch ──► Push to GHCR         │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        AWS EKS Cluster                              │
│                    eks-karpenter-bench (eu-west-1)                  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                      Control Plane                            │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐              │  │
│  │  │ Karpenter  │  │  ArgoCD    │  │  Metrics   │              │  │
│  │  │            │  │  v2.9.3    │  │  Server    │              │  │
│  │  └────────────┘  └────────────┘  └────────────┘              │  │
│  └──────────────────────────────────────────────────────────────┘  │
│  ┌─────────────────────┐  ┌─────────────────────┐                  │
│  │   Dev Environment   │  │  Prod Environment   │                  │
│  │   1 replica         │  │  2-10 replicas (HPA)│                  │
│  │   ClusterIP         │  │  LoadBalancer       │                  │
│  └─────────────────────┘  └─────────────────────┘                  │
└─────────────────────────────────────────────────────────────────────┘
```

## Project Structure

```
saas-startup-stack/
├── app/                          # Go REST API application
│   ├── main.go                   # Application source code
│   ├── main_test.go              # Unit tests
│   ├── go.mod                    # Go module definition
│   └── Dockerfile                # Multi-arch Dockerfile
├── infra/
│   └── terraform/                # Infrastructure as Code
│       ├── main.tf               # Main Terraform configuration
│       ├── variables.tf          # Input variables
│       ├── outputs.tf            # Output values
│       ├── karpenter-config.tf   # Karpenter NodePool & EC2NodeClass
│       └── argocd.tf             # ArgoCD Helm installation
├── gitops/
│   ├── apps/
│   │   ├── dev/                  # Dev environment manifests
│   │   │   ├── namespace.yaml
│   │   │   ├── deployment.yaml
│   │   │   └── service.yaml
│   │   └── prod/                 # Prod environment manifests
│   │       ├── namespace.yaml
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       └── hpa.yaml
│   └── argocd/
│       ├── dev-application.yaml  # ArgoCD Application for dev
│       └── prod-application.yaml # ArgoCD Application for prod
├── .github/
│   └── workflows/
│       └── ci.yml                # CI pipeline (Tenki Cloud)
└── docs/
    └── architecture.png          # Architecture diagram
```

## Quick Start

### Prerequisites

- AWS CLI configured with appropriate credentials
- Terraform >= 1.5.0
- kubectl
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/NanaGyamfiPrempeh30/eks-karpenter-gitops-bench.git
cd eks-karpenter-gitops-bench
```

### 2. Deploy Infrastructure

```bash
cd infra/terraform
terraform init
terraform plan
terraform apply
```

### 3. Configure kubectl

```bash
aws eks update-kubeconfig --region eu-west-1 --name eks-karpenter-bench
```

### 4. Verify Deployment

```bash
kubectl get nodes
kubectl get pods -n karpenter
kubectl get pods -n argocd
```

### 5. Deploy Applications via GitOps

```bash
kubectl apply -f gitops/argocd/dev-application.yaml
kubectl apply -f gitops/argocd/prod-application.yaml
kubectl get applications -n argocd
```

### 6. Access the API

```bash
kubectl get svc -n gitops-bench-prod
curl http://<EXTERNAL-IP>/health
```

## CI/CD Benchmark Results

| Metric | GitHub Actions | Tenki Cloud |
|--------|---------------|-------------|
| Runner Specs | 2 vCPU, 7GB | 4 vCPU, 8GB |
| Build & Test | 25s | 24s |
| Docker Multi-Arch | 42s | 1m 43s |
| Cost per minute | $0.008 | $0.006 |

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /` | Root endpoint with API info |
| `GET /health` | Health check |
| `GET /live` | Liveness probe |
| `GET /ready` | Readiness probe |
| `GET /metrics` | Application metrics |

## License

MIT License - see the [LICENSE](LICENSE) file for details.
