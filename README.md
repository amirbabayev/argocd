# GitOps Continuous Delivery with Argo CD & Helm

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![GitOps](https://img.shields.io/badge/Workflow-GitOps-success?style=flat)

This repository demonstrates declarative Continuous Delivery workflows in Kubernetes using **Argo CD** and **Helm**. It serves as the single source of truth for application manifests and packaged Helm charts, enabling automated synchronization, drift detection, and self-healing deployments.

## Repository Structure

```text
.
├── HelmCharts/       # Packaged and versioned Helm charts (e.g., MyChart2)
├── demo-dev/         # Target environment manifests and Argo CD Application definitions
│   ├── app1/         # Kubernetes manifests for Application 1
│   ├── app2/         # Kubernetes manifests for Application 2
│   └── MyChart2/     # Helm-based application configuration for the dev environment
└── README.md

```

## Key Concepts Implemented

* **GitOps Workflow:** Declarative infrastructure and application state stored in Git, automatically reconciled against the live Kubernetes cluster state.
* **Multi-Source Deployment:** Managing both raw Kubernetes YAML manifests (`app1`, `app2`) and parameterized **Helm Charts** (`MyChart2`) within a single repository.
* **Automated Sync & Self-Healing:** Configured Argo CD applications to monitor repository changes and automatically revert manual configuration drift in the cluster.
* **Environment Isolation:** Structured configurations under `demo-dev` to separate development workloads and streamline promotion across environments.

## Prerequisites

* A running Kubernetes cluster (`minikube`, `kind`, `k3s`, or managed cloud cluster)
* `kubectl` configured to communicate with the cluster
* Argo CD installed in the cluster (`argocd` namespace)
* `helm` CLI (v3+) for packaging or testing charts locally

## Quick Start

1. **Install Argo CD in your Kubernetes cluster:**
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)

```


2. **Expose the Argo CD API Server (local port-forward):**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443

```


3. **Retrieve the initial admin password:**
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

```


4. **Deploy an application from this repository:**
Connect this repository in the Argo CD UI or CLI and point an Application resource to `demo-dev` (for raw manifests) or `HelmCharts` (for Helm releases).

---
## Deployment Preview

### Applications Overview (App-of-Apps Pattern)
![Argo CD Applications Dashboard](docs/argocd-dashboard.png)

### Application Resource Tree
![Argo CD Resource Tree](docs/argocd-resource-tree.png)


*Maintained by [Amir Babayev](https://www.google.com/search?q=https://github.com/amirbabayev) as part of hands-on Cloud & DevOps engineering practice.*

