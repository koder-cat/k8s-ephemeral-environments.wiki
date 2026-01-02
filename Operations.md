# Operations

This section contains operational runbooks and procedures for managing the k8s-ephemeral-environments platform.

---

## Overview

The platform runs on a single k3s node with self-hosted GitHub Actions runners. Operations are largely automated, but this documentation provides guidance for manual intervention when needed.

### Platform Architecture

| Component | Location | Purpose |
|-----------|----------|---------|
| k3s Cluster | VPS (genilda) | Kubernetes runtime |
| Traefik | kube-system | Ingress controller |
| ARC | arc-systems/arc-runners | GitHub Actions runners |
| Observability | observability namespace | Prometheus, Loki, Grafana |
| Platform Jobs | platform namespace | Cleanup and preserve expiry |

### Quick Access

| Resource | URL |
|----------|-----|
| Grafana | https://grafana.k8s-ee.genesluna.dev |
| VPS SSH | `ssh ubuntu@168.138.151.63` |
| GitHub Runners | https://github.com/organizations/koder-cat/settings/actions/runners |

---

## Runbook Index

### Infrastructure Operations

| Runbook | Description | When to Use |
|---------|-------------|-------------|
| [[VPS Access]] | SSH access and server management | Connecting to the VPS, adding team members |
| [[K3s Operations]] | Kubernetes cluster management | Cluster troubleshooting, maintenance |
| [[Cluster Recovery]] | Disaster recovery procedures | Major failures, reinstallation |

### Platform Components

| Runbook | Description | When to Use |
|---------|-------------|-------------|
| [[ARC Runner Management]] | GitHub Actions runners | Runner issues, scaling, updates |
| [[Cleanup Job]] | Orphaned namespace cleanup | Cleanup failures, manual intervention |
| [[Preserve Environment]] | Environment preservation | Preserve feature issues |

### Observability

| Runbook | Description | When to Use |
|---------|-------------|-------------|
| [[Grafana Dashboards]] | Dashboard management | Adding/updating dashboards |

---

## Common Operations Quick Reference

### Check Cluster Health

```bash
# Node status
kubectl get nodes

# All pods across namespaces
kubectl get pods -A

# Recent events
kubectl get events -A --sort-by='.lastTimestamp' | head -20
```

### View PR Environments

```bash
# List all PR namespaces
kubectl get namespaces -l k8s-ee/type=ephemeral

# Check specific PR environment
kubectl get all -n k8s-ee-pr-<number>
```

### Check Logs

```bash
# k3s service logs
sudo journalctl -u k3s -f

# Pod logs
kubectl logs -n <namespace> <pod-name>

# All pods in namespace
kubectl logs -n <namespace> -l app=<app-label>
```

---

## Alert Response

When alerts fire, use the appropriate runbook:

| Alert | Runbook |
|-------|---------|
| `CleanupJobFailed` | [[Cleanup Job]] |
| `PreserveExpiryJobFailed` | [[Preserve Environment]] |
| `K3sNodeNotReady` | [[K3s Operations]] |
| `RunnerNotRegistered` | [[ARC Runner Management]] |

---

## Escalation Path

1. **Check runbooks** - Most issues have documented procedures
2. **Review logs** - Use Grafana or kubectl for investigation
3. **Check GitHub Status** - https://www.githubstatus.com/
4. **Check Oracle Cloud Status** - https://ocistatus.oraclecloud.com/

---

## Related Pages

- [[Home]]
- [[Architecture]]
- [[Troubleshooting]]
