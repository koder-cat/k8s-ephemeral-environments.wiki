# :mag: Quick Diagnosis

This page provides a visual flowchart to quickly identify and diagnose issues with your PR environment. Follow the steps below to pinpoint the problem category.

---

## :dart: Master Diagnosis Flowchart

```
                        ┌─────────────────────────────┐
                        │     PR Environment Issue    │
                        └─────────────┬───────────────┘
                                      │
                                      ▼
                    ┌─────────────────────────────────────┐
                    │   Is your organization authorized?  │
                    │   Check GitHub Actions logs for     │
                    │   "not authorized" error            │
                    └─────────────┬───────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
              ┌─────────┐               ┌─────────────┐
              │   NO    │               │     YES     │
              └────┬────┘               └──────┬──────┘
                   │                           │
                   ▼                           ▼
        ┌──────────────────┐     ┌─────────────────────────────┐
        │ Request access   │     │   Does namespace exist?     │
        │ See: [[Access    │     │   kubectl get ns | grep     │
        │ Control]]        │     │   k8s-ee-pr-{number}        │
        └──────────────────┘     └─────────────┬───────────────┘
                                               │
                                 ┌─────────────┴─────────────┐
                                 │                           │
                                 ▼                           ▼
                           ┌─────────┐               ┌─────────────┐
                           │   NO    │               │     YES     │
                           └────┬────┘               └──────┬──────┘
                                │                           │
                                ▼                           ▼
                    ┌──────────────────┐     ┌─────────────────────────────┐
                    │ [[Namespace      │     │     Are pods running?       │
                    │ Issues]]         │     │     kubectl get pods -n     │
                    │                  │     │     k8s-ee-pr-{number}      │
                    └──────────────────┘     └─────────────┬───────────────┘
                                                           │
                                             ┌─────────────┴─────────────┐
                                             │                           │
                                             ▼                           ▼
                                       ┌─────────┐               ┌─────────────┐
                                       │   NO    │               │     YES     │
                                       └────┬────┘               └──────┬──────┘
                                            │                           │
                                            ▼                           ▼
                                ┌──────────────────┐     ┌─────────────────────────────┐
                                │ [[Deployment     │     │   Is app accessible via     │
                                │ Failures]]       │     │   preview URL?              │
                                │                  │     │   curl https://k8s-ee-pr-   │
                                └──────────────────┘     │   {num}.k8s-ee.genesluna.dev│
                                                         └─────────────┬───────────────┘
                                                                       │
                                                         ┌─────────────┴─────────────┐
                                                         │                           │
                                                         ▼                           ▼
                                                   ┌─────────┐               ┌─────────────┐
                                                   │   NO    │               │     YES     │
                                                   └────┬────┘               └──────┬──────┘
                                                        │                           │
                                                        ▼                           ▼
                                            ┌──────────────────┐     ┌─────────────────────────────┐
                                            │ [[Network        │     │   Is database working?      │
                                            │ Issues]]         │     │   Check /api/health/db      │
                                            │                  │     │   endpoint or app logs      │
                                            └──────────────────┘     └─────────────┬───────────────┘
                                                                                   │
                                                                     ┌─────────────┴─────────────┐
                                                                     │                           │
                                                                     ▼                           ▼
                                                               ┌─────────┐               ┌─────────────┐
                                                               │   NO    │               │     YES     │
                                                               └────┬────┘               └──────┬──────┘
                                                                    │                           │
                                                                    ▼                           ▼
                                                        ┌──────────────────┐     ┌─────────────────────┐
                                                        │ [[Database       │     │  Check metrics,     │
                                                        │ Issues]]         │     │  health probes,     │
                                                        │                  │     │  or app-specific    │
                                                        └──────────────────┘     │  logs               │
                                                                                 └─────────────────────┘
```

---

## :one: Step 1: Check Organization Authorization

```bash
# Check GitHub Actions workflow run for authorization errors
gh run list --branch <your-branch>
gh run view <run-id> --log-failed | grep -i "not authorized"
```

**If you see "Organization not authorized":**
- Your organization needs to be added to the allowlist
- See [[Troubleshooting#authorization-issues]] for resolution steps

---

## :two: Step 2: Check Namespace Exists

```bash
# List all PR namespaces
kubectl get ns | grep k8s-ee-pr

# Check specific namespace
kubectl get ns k8s-ee-pr-{number}
```

**Expected output:**
```
NAME              STATUS   AGE
k8s-ee-pr-42      Active   5m
```

| Status | Meaning | Next Step |
|--------|---------|-----------|
| `Active` | Namespace exists and is ready | Go to Step 3 |
| `Terminating` | Namespace is being deleted | Wait or force delete |
| Not found | Namespace was never created | [[Namespace-Issues]] |

> :warning: **Warning:** If namespace shows `Terminating` for more than 5 minutes, it may be stuck. See [[Namespace-Issues#stuck-terminating-namespace]].

---

## :three: Step 3: Check Pod Status

```bash
# List all pods in namespace
kubectl get pods -n k8s-ee-pr-{number}

# Get more details
kubectl get pods -n k8s-ee-pr-{number} -o wide
```

**Decode Pod Status:**

| Status | Meaning | Next Step |
|--------|---------|-----------|
| `Running` | Pod is healthy | Go to Step 4 |
| `Pending` | Waiting to be scheduled | Check quota, node resources |
| `CrashLoopBackOff` | Pod keeps crashing | [[Deployment-Failures#pod-crashloopbackoff]] |
| `ImagePullBackOff` | Can't pull container image | [[Deployment-Failures#imagepullbackoff]] |
| `Init:0/1` | Init container stuck | [[Deployment-Failures#init-container-stuck]] |
| `Init:Error` | Init container failed | Check init container logs |
| `Init:OOMKilled` | Init container out of memory | [[Deployment-Failures#init-container-oomkilled]] |
| `OOMKilled` | Out of memory | Increase memory limits |
| `Error` | Pod failed to start | Check logs and events |

**Quick pod diagnosis:**
```bash
# Describe pod for events and status
kubectl describe pod -n k8s-ee-pr-{number} <pod-name>

# View current logs
kubectl logs -n k8s-ee-pr-{number} <pod-name>

# View previous crash logs
kubectl logs -n k8s-ee-pr-{number} <pod-name> --previous
```

---

## :four: Step 4: Check App Accessibility

```bash
# Test preview URL
curl -I https://k8s-ee-pr-{number}.k8s-ee.genesluna.dev

# Test health endpoint
curl https://k8s-ee-pr-{number}.k8s-ee.genesluna.dev/api/health
```

**Expected responses:**

| HTTP Status | Meaning | Next Step |
|-------------|---------|-----------|
| `200` | App is accessible | Go to Step 5 |
| `404` | Route not found | Check ingress configuration |
| `502/503` | Bad gateway | Pod not ready or crashed |
| `Connection refused` | No response | [[Network-Issues]] |
| `SSL error` | TLS issue | Check certificate |

**If app is not accessible:**
```bash
# Check ingress exists
kubectl get ingress -n k8s-ee-pr-{number}

# Check service endpoints
kubectl get endpoints -n k8s-ee-pr-{number}

# Test from inside cluster
kubectl run debug --rm -it --image=busybox -n k8s-ee-pr-{number} -- \
  wget -qO- http://k8s-ee-pr-{number}-demo-app:80/api/health
```

---

## :five: Step 5: Check Database Connectivity

```bash
# Check database pods
kubectl get pods -n k8s-ee-pr-{number} -l cnpg.io/cluster  # PostgreSQL
kubectl get pods -n k8s-ee-pr-{number} -l app=mongodb       # MongoDB
kubectl get pods -n k8s-ee-pr-{number} -l app=redis         # Redis

# Check database cluster status (PostgreSQL)
kubectl get clusters.postgresql.cnpg.io -n k8s-ee-pr-{number}

# Check app logs for database errors
kubectl logs -n k8s-ee-pr-{number} -l k8s-ee/project-id={projectId} | grep -iE "(database|connection|refused|error)"
```

**Database status indicators:**

| Symptom | Likely Issue | Next Step |
|---------|--------------|-----------|
| `ECONNREFUSED` | Database not ready | Wait or check DB pod |
| `password authentication failed` | Wrong credentials | Check secrets |
| `not authorized on admin` | MongoDB auth error | [[Database-Issues#mongodb-authorization-errors]] |
| `relation does not exist` | Migrations not run | Check migration logs |
| `permission denied for table` | Missing grants | [[Database-Issues#permission-denied-on-tables]] |

---

## :clipboard: One-Command Health Check

Copy and paste this script for a comprehensive health check:

```bash
#!/bin/bash
NS=k8s-ee-pr-{number}

echo "=========================================="
echo "Health Check for $NS"
echo "=========================================="

echo -e "\n=== Namespace ==="
kubectl get ns $NS 2>/dev/null || echo "NAMESPACE NOT FOUND!"

echo -e "\n=== Pods ==="
kubectl get pods -n $NS -o wide 2>/dev/null || echo "Cannot get pods"

echo -e "\n=== Services ==="
kubectl get svc -n $NS 2>/dev/null

echo -e "\n=== Database Clusters ==="
kubectl get clusters.postgresql.cnpg.io -n $NS 2>/dev/null
kubectl get mongodbcommunity -n $NS 2>/dev/null

echo -e "\n=== Ingress ==="
kubectl get ingress -n $NS 2>/dev/null

echo -e "\n=== ResourceQuota Usage ==="
kubectl describe resourcequota pr-quota -n $NS 2>/dev/null | grep -A20 "Used"

echo -e "\n=== Recent Events (last 10) ==="
kubectl get events -n $NS --sort-by='.lastTimestamp' 2>/dev/null | tail -10

echo -e "\n=== Health Check Complete ==="
```

---

## :link: Related Pages

- [[Troubleshooting]] - Main troubleshooting hub
- [[Namespace-Issues]] - Namespace creation and quota problems
- [[Deployment-Failures]] - Pod crashes and image issues
- [[Database-Issues]] - Database connectivity and auth
- [[Network-Issues]] - Network policies and ingress
- [[Useful-Commands]] - kubectl command reference
