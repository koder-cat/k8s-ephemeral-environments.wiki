# Cleanup Job

This runbook covers operational procedures for the orphaned namespace cleanup job.

---

## Overview

The cleanup job runs every 6 hours to identify and remove orphaned PR namespaces. It serves as a safety net when the webhook-based cleanup (triggered on PR close) fails.

| Attribute | Value |
|-----------|-------|
| **Schedule** | Every 6 hours (`0 */6 * * *`) |
| **Namespace** | `platform` |
| **CronJob Name** | `cleanup-orphaned-namespaces` |
| **Purpose** | Remove namespaces for closed PRs |

---

## Alert Response Procedures

### CleanupJobFailed

**Severity:** Warning

**Symptoms:**
- Cleanup CronJob has failed
- Orphaned namespaces accumulating

**Investigation:**

| Step | Action |
|------|--------|
| 1 | Check job logs |
| 2 | Check pod status |
| 3 | Identify root cause |

```bash
# Check job logs
kubectl logs -n platform -l app.kubernetes.io/name=cleanup-job --tail=200

# Check pod status
kubectl get pods -n platform -l app.kubernetes.io/name=cleanup-job
kubectl describe pod -n platform -l app.kubernetes.io/name=cleanup-job
```

**Common Causes:**

| Cause | Indicator | Resolution |
|-------|-----------|------------|
| GitHub API rate limiting | 403 errors in logs | Wait for rate limit reset (~1 hour) |
| Invalid/expired GitHub token | 401 errors in logs | Rotate the GitHub token secret |
| Network connectivity | Connection timeout errors | Check VPS network |
| RBAC permission issues | Forbidden errors | Verify ClusterRoleBinding exists |

---

### CleanupJobConsecutiveFailures

**Severity:** Critical

**Symptoms:**
- Cleanup job has failed 2+ times in 24 hours
- Orphaned namespaces not being cleaned

**Investigation:**

```bash
# Review all recent job failures
kubectl get jobs -n platform -l app.kubernetes.io/name=cleanup-job --sort-by=.metadata.creationTimestamp

# Check logs for multiple jobs
for job in $(kubectl get jobs -n platform -l app.kubernetes.io/name=cleanup-job -o name | tail -3); do
  echo "=== $job ==="
  kubectl logs -n platform $job --tail=50
done
```

**Resolution:**

| Step | Action |
|------|--------|
| 1 | Address root cause from logs |
| 2 | Run manual cleanup with `DRY_RUN=true` to diagnose |
| 3 | Escalate if issue persists after manual intervention |

---

### CleanupJobNotRunning

**Severity:** Warning

**Symptoms:**
- CronJob hasn't run in 8+ hours (should run every 6 hours)

**Investigation:**

```bash
# Check CronJob status
kubectl get cronjob cleanup-orphaned-namespaces -n platform -o yaml

# Check if suspended
kubectl get cronjob cleanup-orphaned-namespaces -n platform -o jsonpath='{.spec.suspend}'

# Check Kubernetes scheduler
kubectl get events -n platform --field-selector reason=FailedCreate
```

**Resolution:**

| Condition | Action |
|-----------|--------|
| If suspended | `kubectl patch cronjob cleanup-orphaned-namespaces -n platform -p '{"spec":{"suspend":false}}'` |
| If missing | Re-apply the CronJob manifest |
| To trigger now | `kubectl create job --from=cronjob/cleanup-orphaned-namespaces manual-run -n platform` |

---

### TooManyEphemeralNamespaces

**Severity:** Warning

**Symptoms:**
- More than 10 ephemeral namespaces exist
- Resource pressure on the cluster

**Investigation:**

```bash
# List all ephemeral namespaces
kubectl get namespaces -l k8s-ee/type=ephemeral -o custom-columns=NAME:.metadata.name,AGE:.metadata.creationTimestamp,PR:.metadata.labels.k8s-ee/pr-number

# Check for preserved namespaces
kubectl get namespaces -l k8s-ee/type=ephemeral,preserve=true

# Check corresponding PR status
gh pr view <PR_NUMBER> --json state
```

**Resolution:**

| Condition | Action |
|-----------|--------|
| PRs are closed | Run manual cleanup job |
| Cleanup job failing | Investigate job failures |
| Preserved namespaces | Verify preservation is intentional |

---

### OldEphemeralNamespace

**Severity:** Warning

**Symptoms:**
- A namespace is older than 72 hours

**Investigation:**

```bash
# Check namespace details
kubectl get namespace <NAME> -o yaml

# Check if preserved
kubectl get namespace <NAME> -o jsonpath='{.metadata.labels.preserve}'

# Check PR status
gh pr view <PR_NUMBER> --json state,title
```

**Resolution:**

| Condition | Action |
|-----------|--------|
| PR is closed and not preserved | Run manual cleanup |
| PR is open | Expected for long-running PRs |
| Preserved | Verify preservation is still needed |

---

## Manual Operations

### Run Cleanup Manually

```bash
kubectl create job --from=cronjob/cleanup-orphaned-namespaces manual-cleanup-$(date +%s) -n platform
```

### Run Cleanup in Dry-Run Mode

```bash
kubectl create job manual-dry-run -n platform --from=cronjob/cleanup-orphaned-namespaces --dry-run=client -o yaml | \
  sed 's/DRY_RUN/DRY_RUN_OVERRIDE/;s/value: "false"/value: "true"/' | \
  kubectl apply -f -
```

### Force Delete a Specific Namespace

> **Warning:** Only use this if automated cleanup is failing.

```bash
NAMESPACE="k8s-ee-pr-123"

# Remove PVC finalizers
kubectl get pvc -n $NAMESPACE -o name | xargs -r kubectl patch -n $NAMESPACE -p '{"metadata":{"finalizers":null}}' --type=merge

# Delete namespace
kubectl delete namespace $NAMESPACE --wait=true --timeout=5m

# Force delete if stuck
kubectl patch namespace $NAMESPACE -p '{"metadata":{"finalizers":null}}' --type=merge
kubectl delete namespace $NAMESPACE --force --grace-period=0
```

### Rotate GitHub Token

| Step | Action |
|------|--------|
| 1 | Create new token in GitHub Settings > Developer Settings > Personal Access Tokens |
| 2 | Update the Kubernetes secret |
| 3 | Verify the update |

```bash
# Update secret
kubectl create secret generic github-cleanup-token \
  --namespace platform \
  --from-literal=GITHUB_TOKEN="ghp_new_token_here" \
  --dry-run=client -o yaml | kubectl apply -f -

# Verify
kubectl get secret github-cleanup-token -n platform -o jsonpath='{.data.GITHUB_TOKEN}' | base64 -d | head -c 10
```

### Preserve a Namespace

To prevent a namespace from being cleaned up:

```bash
kubectl label namespace k8s-ee-pr-123 preserve=true
```

To remove preservation:

```bash
kubectl label namespace k8s-ee-pr-123 preserve-
```

---

## Metrics

The cleanup job logs metrics to stdout. Key metrics to monitor:

| Metric | Description |
|--------|-------------|
| `namespaces_checked` | Total ephemeral namespaces found |
| `namespaces_orphaned` | Namespaces identified as orphaned |
| `namespaces_deleted` | Successfully deleted namespaces |
| `namespaces_failed` | Failed deletion attempts |
| `github_api_errors` | GitHub API call failures |

---

## Escalation

If cleanup issues persist after following this runbook:

| Step | Action |
|------|--------|
| 1 | Check cluster health (nodes, control plane) |
| 2 | Verify GitHub API status (https://www.githubstatus.com/) |
| 3 | Review recent changes to RBAC or network policies |
| 4 | Escalate with supporting data |

**Information to gather for escalation:**
- Job logs from last 24 hours
- List of stuck namespaces
- Cluster events related to cleanup job

---

## Related Pages

- [[Operations]]
- [[Preserve Environment]]
- [[K3s Operations]]
