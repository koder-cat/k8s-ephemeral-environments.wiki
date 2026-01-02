# :keyboard: Useful Commands

This page provides a comprehensive reference of kubectl commands and scripts for debugging PR environments.

---

## :clipboard: Quick Reference Table

| Task | Command |
|------|---------|
| List all resources | `kubectl get all -n k8s-ee-pr-{N}` |
| Pod logs | `kubectl logs -n k8s-ee-pr-{N} <pod>` |
| Previous logs | `kubectl logs -n k8s-ee-pr-{N} <pod> --previous` |
| Follow logs | `kubectl logs -n k8s-ee-pr-{N} <pod> -f` |
| Describe pod | `kubectl describe pod -n k8s-ee-pr-{N} <pod>` |
| Events | `kubectl get events -n k8s-ee-pr-{N} --sort-by='.lastTimestamp'` |
| Exec into pod | `kubectl exec -it -n k8s-ee-pr-{N} <pod> -- sh` |
| Port forward | `kubectl port-forward -n k8s-ee-pr-{N} svc/<svc> 3000:80` |
| Resource usage | `kubectl top pods -n k8s-ee-pr-{N}` |

---

## :mag: Namespace Commands

### List PR Namespaces

```bash
# All PR namespaces
kubectl get ns | grep k8s-ee-pr

# With labels
kubectl get ns -l k8s-ee/managed=true --show-labels

# Check specific namespace
kubectl get ns k8s-ee-pr-{number} -o yaml
```

### Namespace Resource Summary

```bash
# All resources in namespace
kubectl get all -n k8s-ee-pr-{number}

# More detailed view
kubectl api-resources --verbs=list --namespaced -o name | \
  xargs -n 1 kubectl get --show-kind --ignore-not-found -n k8s-ee-pr-{number}
```

### Quota Usage

```bash
# View quota usage vs limits
kubectl describe resourcequota pr-quota -n k8s-ee-pr-{number}

# Just the numbers
kubectl get resourcequota pr-quota -n k8s-ee-pr-{number} -o jsonpath='{.status}'
```

---

## :package: Pod Commands

### Pod Status

```bash
# List all pods with status
kubectl get pods -n k8s-ee-pr-{number} -o wide

# Watch pods in real-time
kubectl get pods -n k8s-ee-pr-{number} -w

# Pods by label
kubectl get pods -n k8s-ee-pr-{number} -l app.kubernetes.io/name=app
kubectl get pods -n k8s-ee-pr-{number} -l cnpg.io/cluster  # PostgreSQL
kubectl get pods -n k8s-ee-pr-{number} -l app=mongodb       # MongoDB
```

### Pod Logs

```bash
# Current logs
kubectl logs -n k8s-ee-pr-{number} <pod-name>

# Previous crash logs
kubectl logs -n k8s-ee-pr-{number} <pod-name> --previous

# Follow logs
kubectl logs -n k8s-ee-pr-{number} <pod-name> -f

# Last N lines
kubectl logs -n k8s-ee-pr-{number} <pod-name> --tail=100

# Logs since time
kubectl logs -n k8s-ee-pr-{number} <pod-name> --since=1h

# All pods with label
kubectl logs -n k8s-ee-pr-{number} -l app.kubernetes.io/name=app

# Init container logs
kubectl logs -n k8s-ee-pr-{number} <pod-name> -c wait-for-postgresql
kubectl logs -n k8s-ee-pr-{number} <pod-name> -c wait-for-mongodb
```

### Pod Debugging

```bash
# Describe pod (shows events, conditions, resources)
kubectl describe pod -n k8s-ee-pr-{number} <pod-name>

# Get pod YAML
kubectl get pod -n k8s-ee-pr-{number} <pod-name> -o yaml

# Check resource usage
kubectl top pod -n k8s-ee-pr-{number}

# Execute command in pod
kubectl exec -it -n k8s-ee-pr-{number} <pod-name> -- sh
kubectl exec -it -n k8s-ee-pr-{number} <pod-name> -- /bin/bash

# Run specific command
kubectl exec -n k8s-ee-pr-{number} <pod-name> -- env | sort
kubectl exec -n k8s-ee-pr-{number} <pod-name> -- ls -la /app
```

---

## :elephant: PostgreSQL Commands

### Cluster Status

```bash
# Check CloudNativePG cluster
kubectl get clusters.postgresql.cnpg.io -n k8s-ee-pr-{number}

# Detailed cluster info
kubectl describe clusters.postgresql.cnpg.io -n k8s-ee-pr-{number}

# Cluster pods
kubectl get pods -n k8s-ee-pr-{number} -l cnpg.io/cluster
```

### Connect to PostgreSQL

```bash
# Get password
PG_PASSWORD=$(kubectl get secret k8s-ee-pr-{number}-postgresql-app -n k8s-ee-pr-{number} \
  -o jsonpath='{.data.password}' | base64 -d)

# Connect via psql in cluster pod
kubectl exec -n k8s-ee-pr-{number} -it $(kubectl get pods -n k8s-ee-pr-{number} \
  -l cnpg.io/cluster -o name | head -1) -- psql -U postgres -d app

# Run specific query
kubectl exec -n k8s-ee-pr-{number} -it $(kubectl get pods -n k8s-ee-pr-{number} \
  -l cnpg.io/cluster -o name | head -1) -- psql -U postgres -d app -c '\dt'

# Test connection with temporary pod
kubectl run psql --rm -it --image=postgres:16 -n k8s-ee-pr-{number} -- \
  psql "postgresql://app:${PG_PASSWORD}@k8s-ee-pr-{number}-postgresql-rw:5432/app"
```

### PostgreSQL Queries

```bash
# List tables
kubectl exec -n k8s-ee-pr-{number} -it $(kubectl get pods -n k8s-ee-pr-{number} \
  -l cnpg.io/cluster -o name | head -1) -- psql -U postgres -d app -c '\dt'

# Describe table
kubectl exec -n k8s-ee-pr-{number} -it $(kubectl get pods -n k8s-ee-pr-{number} \
  -l cnpg.io/cluster -o name | head -1) -- psql -U postgres -d app -c '\d test_records'

# Check grants
kubectl exec -n k8s-ee-pr-{number} -it $(kubectl get pods -n k8s-ee-pr-{number} \
  -l cnpg.io/cluster -o name | head -1) -- psql -U postgres -d app -c '\dp'

# Check migrations
kubectl exec -n k8s-ee-pr-{number} -it $(kubectl get pods -n k8s-ee-pr-{number} \
  -l cnpg.io/cluster -o name | head -1) -- psql -U postgres -d app -c \
  'SELECT * FROM drizzle.__drizzle_migrations ORDER BY created_at DESC LIMIT 5;'
```

---

## :leaves: MongoDB Commands

### MongoDB Status

```bash
# Check MongoDB community resource
kubectl get mongodbcommunity -n k8s-ee-pr-{number}

# MongoDB pods
kubectl get pods -n k8s-ee-pr-{number} -l app=mongodb

# MongoDB operator logs
kubectl logs -n mongodb-operator-system -l app.kubernetes.io/name=mongodb-kubernetes-operator --tail=50
```

### Connect to MongoDB

```bash
# Get connection string
kubectl get secret -n k8s-ee-pr-{number} app-mongodb-admin-app \
  -o jsonpath='{.data.connectionString\.standard}' | base64 -d

# Connect via mongosh
kubectl exec -n k8s-ee-pr-{number} -it app-mongodb-0 -- \
  mongosh --eval "db.adminCommand('ping')"

# Query audit events
kubectl exec -n k8s-ee-pr-{number} -it app-mongodb-0 -- \
  mongosh app --eval "db.audit_events.find().limit(5).pretty()"
```

---

## :tomato: Redis Commands

### Redis Status

```bash
# Redis pods
kubectl get pods -n k8s-ee-pr-{number} -l app=redis

# Redis service
kubectl get svc -n k8s-ee-pr-{number} | grep redis
```

### Connect to Redis

```bash
# Test ping
kubectl run redis-test --rm -it --image=redis:7-alpine -n k8s-ee-pr-{number} -- \
  redis-cli -h app-redis ping

# Get all keys
kubectl run redis-test --rm -it --image=redis:7-alpine -n k8s-ee-pr-{number} -- \
  redis-cli -h app-redis KEYS "*"

# Check memory usage
kubectl run redis-test --rm -it --image=redis:7-alpine -n k8s-ee-pr-{number} -- \
  redis-cli -h app-redis INFO memory
```

---

## :globe_with_meridians: Network Commands

### Services and Endpoints

```bash
# List services
kubectl get svc -n k8s-ee-pr-{number}

# Check endpoints (empty = no healthy pods)
kubectl get endpoints -n k8s-ee-pr-{number}

# Service details
kubectl describe svc -n k8s-ee-pr-{number} <service-name>
```

### Ingress

```bash
# List ingress
kubectl get ingress -n k8s-ee-pr-{number}

# Ingress details
kubectl describe ingress -n k8s-ee-pr-{number}

# Traefik logs
kubectl logs -n kube-system -l app.kubernetes.io/name=traefik --tail=50
```

### Network Policies

```bash
# List network policies
kubectl get networkpolicies -n k8s-ee-pr-{number}

# Policy details
kubectl describe networkpolicy -n k8s-ee-pr-{number}
```

### Connectivity Testing

```bash
# Test DNS resolution
kubectl run debug --rm -it --image=busybox -n k8s-ee-pr-{number} -- \
  nslookup k8s-ee-pr-{number}-postgresql-rw

# Test HTTP endpoint
kubectl run debug --rm -it --image=busybox -n k8s-ee-pr-{number} -- \
  wget -qO- --timeout=5 http://k8s-ee-pr-{number}-demo-app:80/api/health

# Test PostgreSQL connectivity
kubectl run debug --rm -it --image=postgres:16 -n k8s-ee-pr-{number} -- \
  pg_isready -h k8s-ee-pr-{number}-postgresql-rw -p 5432 -U app
```

---

## :bar_chart: Observability Commands

### Prometheus

```bash
# Port-forward Prometheus
kubectl port-forward -n observability svc/prometheus-kube-prometheus-prometheus 9090:9090

# Check ServiceMonitors
kubectl get servicemonitor -n k8s-ee-pr-{number}

# Check PrometheusRules
kubectl get prometheusrule -n observability
```

### Grafana

```bash
# Port-forward Grafana
kubectl port-forward -n observability svc/prometheus-grafana 3000:80

# Get Grafana admin password
kubectl get secret -n observability prometheus-grafana -o jsonpath='{.data.admin-password}' | base64 -d
```

### Alertmanager

```bash
# Port-forward Alertmanager
kubectl port-forward -n observability svc/prometheus-kube-prometheus-alertmanager 9093:9093
```

### Loki

```bash
# Port-forward Loki
kubectl port-forward -n observability svc/loki 3100:3100

# Query logs via Loki API
curl -G -s "http://localhost:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={namespace="k8s-ee-pr-42"}' | jq
```

---

## :page_facing_up: Events

```bash
# Recent events in namespace
kubectl get events -n k8s-ee-pr-{number} --sort-by='.lastTimestamp'

# Last 10 events
kubectl get events -n k8s-ee-pr-{number} --sort-by='.lastTimestamp' | tail -10

# Events for specific pod
kubectl get events -n k8s-ee-pr-{number} --field-selector involvedObject.name=<pod-name>

# Warning events only
kubectl get events -n k8s-ee-pr-{number} --field-selector type=Warning
```

---

## :wrench: Helm Commands

```bash
# List releases in namespace
helm list -n k8s-ee-pr-{number}

# Release status
helm status app -n k8s-ee-pr-{number}

# Get values
helm get values app -n k8s-ee-pr-{number}

# Get manifest
helm get manifest app -n k8s-ee-pr-{number}

# Release history
helm history app -n k8s-ee-pr-{number}
```

---

## :memo: Health Check Script

Copy this script for a comprehensive namespace health check:

```bash
#!/bin/bash
# Usage: ./health-check.sh k8s-ee-pr-42

NS=${1:-k8s-ee-pr-42}

echo "=========================================="
echo "Health Check for $NS"
echo "=========================================="

echo -e "\n=== Namespace ==="
kubectl get ns $NS 2>/dev/null || { echo "NAMESPACE NOT FOUND!"; exit 1; }

echo -e "\n=== Pods ==="
kubectl get pods -n $NS -o wide

echo -e "\n=== Pod Resource Usage ==="
kubectl top pods -n $NS 2>/dev/null || echo "Metrics not available"

echo -e "\n=== Services ==="
kubectl get svc -n $NS

echo -e "\n=== Endpoints ==="
kubectl get endpoints -n $NS

echo -e "\n=== PostgreSQL Cluster ==="
kubectl get clusters.postgresql.cnpg.io -n $NS 2>/dev/null || echo "No PostgreSQL cluster"

echo -e "\n=== MongoDB ==="
kubectl get mongodbcommunity -n $NS 2>/dev/null || echo "No MongoDB"

echo -e "\n=== Ingress ==="
kubectl get ingress -n $NS

echo -e "\n=== ResourceQuota Usage ==="
kubectl describe resourcequota pr-quota -n $NS 2>/dev/null | grep -A20 "Used" || echo "No quota"

echo -e "\n=== Network Policies ==="
kubectl get networkpolicies -n $NS

echo -e "\n=== Recent Events (last 10) ==="
kubectl get events -n $NS --sort-by='.lastTimestamp' | tail -10

echo -e "\n=== Pod Logs (last 20 lines from app) ==="
APP_POD=$(kubectl get pods -n $NS -l app.kubernetes.io/name=app -o name 2>/dev/null | head -1)
if [ -n "$APP_POD" ]; then
  kubectl logs -n $NS $APP_POD --tail=20
else
  echo "No app pod found"
fi

echo -e "\n=========================================="
echo "Health Check Complete"
echo "=========================================="
```

---

## :link: Related Pages

- [[Troubleshooting]] - Main troubleshooting hub
- [[Quick-Diagnosis]] - Visual diagnosis flowchart
- [[Namespace-Issues]] - Namespace and quota problems
- [[Deployment-Failures]] - Pod-level issues
- [[Database-Issues]] - Database connectivity
- [[Network-Issues]] - Network and ingress
