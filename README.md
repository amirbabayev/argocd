# GitOps Continuous Delivery with Argo CD & Helm

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![GitOps](https://img.shields.io/badge/Workflow-GitOps-success?style=flat)

This repository demonstrates declarative Continuous Delivery (CD) workflows in Kubernetes using **Argo CD** and **Helm**. It serves as the single source of truth for application manifests and packaged Helm charts, enabling automated synchronization, drift detection, and self-healing deployments.

## Repository Structure

```text
.
├── HelmCharts/       # Packaged and versioned Helm charts (e.g., MyChart2)
├── demo-dev/         # Target environment manifests and Argo CD Application definitions
│   ├── app1/         # Kubernetes manifests for Application 1
│   ├── app2/         # Kubernetes manifests for Application 2
│   └── MyChart2/     # Helm-based application configuration for the dev environment
└── README.md
