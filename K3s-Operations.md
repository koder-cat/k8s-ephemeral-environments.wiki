# K3s Operations

This runbook documents k3s cluster operations for the ephemeral environments platform.

---

## Cluster Details

| Attribute | Value |
|-----------|-------|
| **k3s Version** | v1.33.6+k3s1 |
| **Node** | genilda (single-node) |
| **Architecture** | ARM64 |
| **Ingress** | Traefik (bundled) |
| **Storage** | Local Path Provisioner |

---

## kubectl Access

### On the VPS

```bash
# kubectl is pre-configured for ubuntu user
kubectl get nodes
kubectl get pods -A
```

### From Local Machine

| Step | Action |
|------|--------|
| 1 | Ensure port 6443 is open in Oracle Cloud security list |
| 2 | Copy kubeconfig from VPS |
| 3 | Update server address and use config |

```bash
# Copy kubeconfig
ssh ubuntu@168.138.151.63 "sudo cat /etc/rancher/k3s/k3s.yaml" | \
  sed 's/127.0.0.1/168.138.151.63/g' > ~/.kube/k3s-config

# Use the config
export KUBECONFIG=~/.kube/k3s-config
kubectl get nodes
```

---

## Common Commands

### Cluster Status

| Command | Purpose |
|---------|---------|
| `kubectl get nodes -o wide` | Node status with details |
| `kubectl get pods -A` | All pods across namespaces |
| `kubectl get pods -n kube-system` | System components |
| `kubectl get events -A --sort-by='.lastTimestamp'` | Recent events |

```bash
# Node status
kubectl get nodes -o wide

# All pods
kubectl get pods -A

# System components
kubectl get pods -n kube-system

# Events
kubectl get events -A --sort-by='.lastTimestamp'
```

### k3s Service Management

| Command | Purpose |
|---------|---------|
| `sudo systemctl status k3s` | Check k3s status |
| `sudo journalctl -u k3s -f` | View k3s logs |
| `sudo systemctl restart k3s` | Restart k3s |
| `sudo systemctl stop k3s` | Stop k3s (careful!) |

```bash
# Check k3s status
sudo systemctl status k3s

# View k3s logs
sudo journalctl -u k3s -f

# Restart k3s
sudo systemctl restart k3s
```

> **Warning:** Stopping k3s will disrupt all workloads. Only do this for maintenance.

### Resource Usage

```bash
# Node resources
kubectl top nodes

# Pod resources (requires metrics-server)
kubectl top pods -A

# Detailed node info
kubectl describe node genilda
```

### Storage

```bash
# List storage classes
kubectl get sc

# List PVCs
kubectl get pvc -A

# List PVs
kubectl get pv
```

### Ingress (Traefik)

```bash
# Traefik status
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik

# Ingress resources
kubectl get ingress -A

# Traefik IngressRoutes (CRD)
kubectl get ingressroute -A
```

---

## Troubleshooting

### k3s Won't Start

**Symptoms:**
- k3s service fails to start
- kubectl commands fail with connection errors

**Investigation:**

| Step | Action | Command |
|------|--------|---------|
| 1 | Check service status | `sudo systemctl status k3s` |
| 2 | Check logs | `sudo journalctl -u k3s --no-pager -n 100` |
| 3 | Check disk space | `df -h` |

**Resolution:**

```bash
# Manual restart
sudo systemctl restart k3s

# If port conflicts exist
sudo netstat -tlnp | grep -E '6443|10250'
```

---

### Pods Stuck in Pending

**Symptoms:**
- Pods remain in `Pending` state indefinitely

**Investigation:**

```bash
kubectl describe pod <pod-name> -n <namespace>
```

**Common Causes:**

| Cause | Resolution |
|-------|------------|
| Insufficient resources | Scale down other workloads or add resources |
| PVC not binding | Check `kubectl get pvc -A` and storage class |
| Image pull issues | Check pod events for image errors |

---

### Traefik Not Working

**Symptoms:**
- External traffic not reaching services
- Ingress URLs returning errors

**Investigation:**

```bash
# Check Traefik pods
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik
kubectl logs -n kube-system -l app.kubernetes.io/name=traefik

# Check service
kubectl get svc -n kube-system traefik
```

**Resolution:**

| Step | Action |
|------|--------|
| 1 | Verify ports 80/443 are open in Oracle Cloud firewall |
| 2 | Restart Traefik if pods are unhealthy |
| 3 | Check ingress resource configuration |

```bash
kubectl rollout restart deployment -n kube-system traefik
```

---

### Node NotReady

**Symptoms:**
- Node shows `NotReady` status
- Pods stuck in `Unknown` state

**Investigation:**

```bash
# Check kubelet
sudo systemctl status k3s

# Check node conditions
kubectl describe node genilda | grep -A5 Conditions
```

**Common Causes:**

| Cause | Indicator |
|-------|-----------|
| Disk pressure | DiskPressure condition is True |
| Memory pressure | MemoryPressure condition is True |
| Network issues | NetworkUnavailable condition is True |

**Resolution:**

```bash
# Restart k3s
sudo systemctl restart k3s

# Check conditions after restart
kubectl get nodes
```

---

## Maintenance

### Clean Up Old Images

```bash
sudo crictl rmi --prune
```

### Clean Up Old Logs

```bash
sudo journalctl --vacuum-time=3d
```

### Backup kubeconfig

```bash
sudo cp /etc/rancher/k3s/k3s.yaml /root/k3s-backup.yaml
```

---

## Uninstall k3s

> **Warning:** This will destroy all data! Only use for complete reinstallation.

```bash
/usr/local/bin/k3s-uninstall.sh
```

---

## Recovery After VPS Reboot

k3s is configured to start automatically. After reboot:

| Step | What Happens |
|------|--------------|
| 1 | k3s starts automatically (~30 seconds) |
| 2 | Core system pods start (kube-system) |
| 3 | Operators start (CNPG, MongoDB, MinIO) |
| 4 | Observability stack starts with dependency ordering |

### Startup Timeline

| Time After Boot | Expected State |
|-----------------|----------------|
| 30s | k3s service running, node Ready |
| 1-2 min | kube-system pods running |
| 2-3 min | Prometheus and Loki ready |
| 3-4 min | Grafana ready (after init containers complete) |

### Grafana Startup Dependencies

Grafana is configured with init containers that wait for its datasources before starting:

```
wait-for-prometheus → wait-for-loki → grafana starts
```

This prevents timeout errors and "Failed getting data source" issues that can occur when Grafana starts before Prometheus or Loki are ready.

### Verify Recovery

```bash
# Check node status
kubectl get nodes

# Check system pods
kubectl get pods -n kube-system

# Check observability (Grafana should show Init:0/2 → Running)
kubectl get pods -n observability

# Watch Grafana startup with init containers
kubectl get pods -n observability -l app.kubernetes.io/name=grafana -w
```

### Monitor Grafana Init Containers

```bash
# Check init container progress
kubectl logs -n observability -l app.kubernetes.io/name=grafana -c wait-for-prometheus
kubectl logs -n observability -l app.kubernetes.io/name=grafana -c wait-for-loki
```

> **Note:** If Grafana shows `Init:1/2` for extended periods, check if Loki is healthy:
> ```bash
> kubectl get pods -n observability -l app.kubernetes.io/name=loki
> ```

---

## Related Pages

- [[Operations]]
- [[VPS Access]]
- [[Cluster Recovery]]
