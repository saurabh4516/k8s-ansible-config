# CloudCart - Ansible Configuration Management

## Project Overview

CloudCart is a local Kubernetes-based e-commerce application supported by
Ansible automation, GitOps deployment, and Prometheus/Grafana monitoring.

This repository contains Ansible roles and playbooks for:
- Kubernetes worker node preparation
- Operating system security hardening
- Containerd installation and configuration
- Prometheus Node Exporter installation
- Prometheus scrape configuration
- Alertmanager Slack notification configuration

## Architecture Diagram

```mermaid
flowchart TB
    DEV[Developer] --> GIT[GitHub Repositories]
    GIT --> ARGO[ArgoCD GitOps]
    ARGO --> K8S[Kubernetes Cluster]

    subgraph K8S[Kubernetes Cluster]
        FRONT[Frontend]
        PRODUCT[Product Service]
        CUSTOMER[Customer Service]
        ORDER[Order Service]
        DB[(PostgreSQL)]
    end

    FRONT --> PRODUCT
    FRONT --> CUSTOMER
    FRONT --> ORDER
    PRODUCT --> DB
    CUSTOMER --> DB
    ORDER --> DB

    subgraph MON[Monitoring]
        PROM[Prometheus]
        GRAF[Grafana]
        ALERT[Alertmanager]
        NODE[Node Exporter]
    end

    NODE --> PROM
    PROM --> GRAF
    PROM --> ALERT
    ALERT --> SLACK[Slack Notifications]

    ANSIBLE[Ansible Controller] --> WORKERS[Kubernetes Worker Nodes]
    ANSIBLE --> HARD[OS Hardening]
    ANSIBLE --> EXPORTER[Node Exporter Setup]
    ANSIBLE --> CONFIG[Monitoring Configuration]
    EXPORTER --> WORKERS
    CONFIG --> WORKERS
    HARD --> WORKERS
```

## GitOps Workflow Diagram

```mermaid
flowchart TD
    A[Developer Updates Application or Configuration] --> B[Push Changes to GitHub]
    B --> C[ArgoCD Detects Repository Changes]
    C --> D[Compare Git Desired State with Cluster]
    D --> E[Automatic Synchronization]
    E --> F[Deploy Kubernetes Resources]
    F --> G[Check Application Health]
    G --> H{Healthy?}
    H -->|Yes| I[Application Synced and Healthy]
    H -->|No| J[Investigate Deployment]
    I --> K[Continuous Drift Detection]
    K --> D
```

## Ansible Repository Structure

```text
k8s-ansible-config/
├── ansible.cfg
├── requirements.yml
├── inventory/
│   └── aws_ec2.yml
├── playbooks/
│   └── site.yml
└── roles/
    ├── node-setup/
    ├── os-hardening/
    ├── node-exporter/
    ├── prometheus-config/
    └── alertmanager-config/
```

## Ansible Roles

| Role | Responsibility |
|---|---|
| node-setup | Install required packages, configure kernel modules and sysctl |
| os-hardening | Configure automatic security updates and SSH root-login restrictions |
| node-exporter | Install and manage Prometheus Node Exporter |
| prometheus-config | Generate worker-node scrape configuration |
| alertmanager-config | Generate Alertmanager Slack notification configuration |

## Prerequisites

- Ansible Core
- Python 3
- Required Ansible collections
- Linux-based target hosts using systemd
- SSH access and sudo privileges for target hosts
- Prometheus and Alertmanager monitoring components

Install the required collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Inventory Configuration

The dynamic inventory file is located at:

`inventory/aws_ec2.yml`

It is configured to discover running EC2 instances in the `ap-south-1`
region with the CloudCart project and worker role tags.

AWS inventory is optional for this local demonstration. No AWS
infrastructure is created by this repository.

## Secret Management

Alertmanager reads the Slack webhook URL from the environment variable:

`CLOUDCART_SLACK_WEBHOOK_URL`

Set the variable securely in the Ansible execution environment.
Never commit webhook URLs, passwords, access keys, or other secrets
to Git.

The configuration tasks suppress secret-bearing output using `no_log`.

## Playbook Validation

Run a syntax check before applying the playbook:

```bash
ansible-playbook --syntax-check -i localhost, playbooks/site.yml
```

Do not run the playbook against production or cloud hosts without
reviewing the inventory, SSH access, variables, firewall rules,
and target configuration.

## Monitoring Guide

CloudCart uses Prometheus, Grafana, Alertmanager and Node Exporter.

### Prometheus

Prometheus collects application and infrastructure metrics.

Local access:

```bash
kubectl port-forward svc/cloudcart-monitoring-prometheus-server 9090:80 -n monitoring
```

Open: http://localhost:9090

Check scrape targets at:

http://localhost:9090/targets

### Grafana

Grafana provides dashboards for monitoring CloudCart services.

Local access:

```bash
kubectl port-forward svc/cloudcart-grafana 3000:80 -n monitoring
```

Open: http://localhost:3000

Use the configured Grafana credentials. Do not commit passwords to this repository.

### Alertmanager

Alertmanager handles Prometheus alerts and sends notifications to the
configured Slack receiver.

Find the Alertmanager service:

```bash
kubectl get services -n monitoring | grep alertmanager
```

### Node Exporter

Node Exporter exposes operating system and hardware metrics, typically
on TCP port 9100.

Prometheus uses the generated scrape configuration to collect these metrics.

### Important Metrics

- CPU and memory usage
- HTTP request rate
- HTTP error rate
- Kubernetes pod restarts
- Node Exporter system metrics
- Service availability

### Monitoring Troubleshooting

Check monitoring pods:

```bash
kubectl get pods -n monitoring
```

Check services:

```bash
kubectl get services -n monitoring
```

Check Prometheus targets:

```bash
kubectl port-forward svc/cloudcart-monitoring-prometheus-server 9090:80 -n monitoring
```

Check recent events:

```bash
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

## Deployment Scope and Safety

This repository provides Ansible automation for configuring existing
worker nodes. It does not provision AWS infrastructure or create
billable cloud resources.

The AWS dynamic inventory is optional and should only be used when
authorized target instances are available.

The CloudCart application, Kubernetes, ArgoCD, Prometheus and Grafana
were demonstrated in a local Docker Desktop Kubernetes environment.

## Project Status

The local CloudCart application, Kubernetes deployments, Helm releases,
ArgoCD GitOps synchronization, HPA autoscaling and monitoring stack
have been configured and tested.

Ansible configuration and documentation are maintained in this repository.
