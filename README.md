# Production Monitoring & Alerting Stack with Prometheus, Grafana & Alertmanager

[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)](https://grafana.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io/)

## Overview
A full observability stack deployed on Kubernetes that monitors a live application, visualizes metrics in real-time dashboards, and triggers automated alerts when service health degrades.

## Architecture
┌──────────────────────────────────────────────────────────────────┐

│                     Kubernetes Cluster                            │

│                                                                    │

│  ┌────────────────┐         ┌──────────────────┐                  │

│  │  devops-app      │ scrape  │   Prometheus       │                  │

│  │  (target)        │◀────────│   - Scrapes /metrics│                  │

│  │  /metrics:3000   │  15s    │   - Stores time-series│                │

│  └────────────────┘ interval │   - Evaluates alert rules│             │

│                               └─────────┬──────────┘                  │

│                                         │                              │

│                          ┌──────────────┼──────────────┐               │

│                          ▼                              ▼               │

│                ┌──────────────────┐         ┌──────────────────┐       │

│                │     Grafana        │         │   Alertmanager     │       │

│                │  - Dashboards       │         │   - Groups alerts   │       │

│                │  - Visualizations   │         │   - Routes to webhook│      │

│                └──────────────────┘         └──────────────────┘       │

│                          │                              │               │

└──────────────────────────┼──────────────────────────────┼───────────────┘

▼                              ▼

┌─────────────────┐           ┌──────────────────┐

│  SRE / DevOps     │           │  Notification      │

│  views dashboard  │           │  (Slack/Email)     │

└─────────────────┘           └──────────────────┘

## Components

| Component | Role | Port |
|-----------|------|------|
| Prometheus | Metrics collection & alert evaluation | 30090 |
| Grafana | Dashboard visualization | 30030 |
| Alertmanager | Alert routing & notification | 30093 |

## Tech Stack
- **Metrics:** Prometheus
- **Visualization:** Grafana
- **Alerting:** Alertmanager
- **Orchestration:** Kubernetes (Minikube)
- **Config:** ConfigMaps for Prometheus rules

## Key Features
- ✅ Real-time metrics scraping every 15 seconds
- ✅ Custom alert rules (AppDown, HighMemory)
- ✅ Pre-built Grafana dashboards (Dashboard ID 3662)
- ✅ Webhook-based alert routing
- ✅ Full Kubernetes-native deployment

## Alert Rules Configured

```yaml
- alert: AppDown
  expr: up{job="devops-app"} == 0
  for: 30s
  severity: critical

- alert: HighMemory
  expr: process_resident_memory_bytes > 100000000
  for: 1m
  severity: warning
```

## Project Structure
monitoring-project/

├── prometheus-config.yaml      # Prometheus scrape config + alert rules

├── prometheus-deployment.yaml  # Prometheus K8s deployment

├── grafana-deployment.yaml     # Grafana K8s deployment

└── alertmanager.yaml           # Alertmanager config + deployment
## How to Run Locally

```bash
# 1. Clone repo
git clone https://github.com/SiddharthTol/monitoring-project.git
cd monitoring-project

# 2. Create namespace and deploy
kubectl create namespace monitoring
kubectl apply -f .

# 3. Access services
kubectl port-forward -n monitoring svc/grafana-service 3000:3000
kubectl port-forward -n monitoring svc/prometheus-service 9090:9090

# 4. Login to Grafana
# URL: http://localhost:3000
# User: admin / Password: admin123
```

## Incident Simulation
```bash
# Trigger AppDown alert
kubectl scale deployment devops-app --replicas=0

# Check fired alerts
curl http://localhost:9090/api/v1/alerts

# Resolve
kubectl scale deployment devops-app --replicas=2
```

## Author
**Siddharth Kumar Singh** | [LinkedIn](https://www.linkedin.com/in/siddharth-kumar-singh-49b468243/) | [GitHub](https://github.com/SiddharthTol)
