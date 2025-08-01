

# EKS Monitoring with Prometheus & Grafana

![Architecture Diagram](./imgs/arch.png)

This project provides a simple, automated setup for monitoring AWS EKS clusters using Terraform, Helm, Prometheus, Grafana, and Alert Manager.

## Features
- Automated EKS cluster provisioning with Terraform
- One-command deployment of Prometheus, Grafana, and Alert Manager via Helm
- Real-time monitoring and alerting for Kubernetes workloads
- Modular, easy-to-extend infrastructure code

## Technologies
- **Terraform**: AWS infrastructure as code
- **Helm**: Kubernetes package management
- **Prometheus & Grafana**: Monitoring and dashboards
- **Alert Manager**: Proactive alerting
- **AWS EKS**: Managed Kubernetes

## Quick Start
1. Clone this repository
2. Configure your AWS credentials
3. Deploy infrastructure:
   ```sh
   cd eks-cluster/eks_nodegroup
   terraform init
   terraform apply
   ```
4. Deploy monitoring stack:
   ```sh
   ./kubectl.sh
   ```

## Project Structure
- `eks-cluster/eks_nodegroup/` – Terraform modules for EKS, VPC, IAM, monitoring, etc.
- `helm_values/` – Custom values for Prometheus and Grafana Helm charts
- `kubectl.sh` – Script to install and port-forward Prometheus & Grafana

## Access Dashboards
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (default admin password: `admin`)

## Customization
- Edit `helm_values/values_prom.yaml` and `helm_values/values_grafana.yaml` to adjust monitoring settings
- Update Terraform variables in `eks-cluster/eks_nodegroup/vars.tf` as needed

---
This setup is ideal for learning, demos, or as a starting point for production-grade EKS monitoring. Contributions and suggestions are welcome!

# EKS-Deployment-with-Terraform-Actions-and-prometheus-grafana-monitoring
