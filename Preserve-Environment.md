# Preserve Environment

This runbook covers operations for the preserve environment feature, which allows developers to keep PR environments active for extended testing (up to 48 hours).

---

## Overview

The preserve feature allows developers to keep PR environments running after the PR is closed, useful for extended testing or demos.

| Attribute | Value |
|-----------|-------|
| **Max Duration** | 48 hours |
| **Quota** | 3 preserved environments per organization |
| **Command** | `/preserve` (comment on PR) |
| **Expiry Check** | Hourly at :30 |

---

## Components

| Component | Location | Purpose |
|-----------|----------|---------|
| Preserve Workflow | `.github/workflows/preserve-environment.yml` | Handles `/preserve` command |
| Expiry CronJob | `k8s/platform/preserve-expiry/` | Checks and expires preservations |
| Alerts | `k8s/platform/alerts/preserve-alerts.yaml` | Monitoring alerts |

---

## Architecture

```
User comments "/preserve"
        |
        v
preserve-environment.yml workflow
  |-- Check PR is open
  |-- Check namespace exists
  |-- Check quota (max 3)
  |-- Apply preserve=true label
  |-- Apply k8s-ee/preserve-until annotation
  +-- Post confirmation comment
        |
        v
preserve-expiry CronJob (hourly)
  |-- List namespaces with preserve=true
  |-- Check k8s-ee/preserve-until annotation
  |-- If < 1 hour remaining -> Post warning comment
  +-- If expired -> Remove preserve label
        |
        v
cleanup-orphaned-namespaces CronJob (every 6 hours)
  +-- Deletes namespaces without preserve=true label
```

---

## Common Operations

### List Preserved Environments

```bash
kubectl get namespaces -l preserve=true
```

### Check Expiry Times

```bash
kubectl get namespaces -l preserve=true \
  -o custom-columns='NAMESPACE:.metadata.name,EXPIRES:.metadata.annotations.k8s-ee/preserve-until,PRESERVED-BY:.metadata.annotations.k8s-ee/preserved-by'
```

### Manually Preserve a Namespace

```bash
NAMESPACE="k8s-ee-pr-123"
PRESERVE_UNTIL=$(date -u -d "+48 hours" +%Y-%m-%dT%H:%M:%SZ)

kubectl label namespace "$NAMESPACE" preserve=true --overwrite
kubectl annotate namespace "$NAMESPACE" \
  "k8s-ee/preserve-until=$PRESERVE_UNTIL" \
  "k8s-ee/preserved-by=manual" \
  --overwrite
```

### Manually Remove Preservation

```bash
kubectl label namespace <namespace> preserve-
kubectl annotate namespace <namespace> k8s-ee/preserve-until-
kubectl annotate namespace <namespace> k8s-ee/preserved-by-
kubectl annotate namespace <namespace> k8s-ee/preserve-warning-sent-
```

### Run Expiry Check Manually

```bash
kubectl create job --from=cronjob/preserve-expiry manual-expiry -n platform
kubectl logs -n platform job/manual-expiry -f
```

---

## Alert Response

### PreserveExpiryJobFailed

**Severity:** Warning

**Symptoms:**
- Preserved environments not expiring on schedule
- No warning comments posted before expiry

**Investigation:**

| Step | Action |
|------|--------|
| 1 | Check recent job runs |
| 2 | Check job logs |
| 3 | Check for pod issues |

```bash
# Check recent job runs
kubectl get jobs -n platform -l app.kubernetes.io/name=preserve-expiry

# Check job logs
kubectl logs -n platform -l app.kubernetes.io/name=preserve-expiry --tail=100

# Check for pod issues
kubectl describe pod -n platform -l app.kubernetes.io/name=preserve-expiry
```

**Resolution:**

| Cause | Resolution |
|-------|------------|
| GitHub token issue | Check secret: `kubectl get secret github-cleanup-token -n platform` |
| Image pull issue | Check events: `kubectl describe pod -n platform -l app.kubernetes.io/name=preserve-expiry \| grep -A5 Events` |
| Unknown | Manually run expiry check |

```bash
# Manually run expiry check
kubectl create job --from=cronjob/preserve-expiry fix-expiry -n platform
```

---

### PreserveExpiryJobNotRunning

**Severity:** Warning

**Symptoms:**
- CronJob hasn't run for over 1.5 hours (runs hourly at :30)

**Investigation:**

```bash
# Check CronJob status
kubectl get cronjob preserve-expiry -n platform
kubectl describe cronjob preserve-expiry -n platform

# Check if CronJob is suspended
kubectl get cronjob preserve-expiry -n platform -o jsonpath='{.spec.suspend}'
```

**Resolution:**

| Condition | Action |
|-----------|--------|
| If suspended | Resume the CronJob |
| Otherwise | Trigger manual run |

```bash
# If suspended, resume
kubectl patch cronjob preserve-expiry -n platform -p '{"spec":{"suspend":false}}'

# Trigger manual run
kubectl create job --from=cronjob/preserve-expiry manual-run -n platform
```

---

### TooManyPreservedEnvironments

**Severity:** Warning

**Symptoms:**
- More than 3 preserved environments exist
- Quota enforcement may have failed

**Investigation:**

```bash
# List all preserved environments
kubectl get namespaces -l preserve=true

# Check when they expire
kubectl get namespaces -l preserve=true \
  -o jsonpath='{range .items[*]}{.metadata.name}: {.metadata.annotations.k8s-ee/preserve-until}{"\n"}{end}'
```

**Resolution:**

| Option | Action |
|--------|--------|
| Wait | Let oldest preservations expire naturally |
| Manual removal | Remove preservation from oldest namespace |

```bash
# Manually remove preservation from oldest
kubectl label namespace <oldest-namespace> preserve-
```

---

## Metrics

The preserve expiry job logs metrics at the end of each run:

| Metric | Description |
|--------|-------------|
| `namespaces_checked` | Number of preserved namespaces checked |
| `namespaces_expired` | Number of preservations that expired |
| `namespaces_warned` | Number of warning comments sent |
| `comments_posted` | Total GitHub comments posted |
| `errors` | Number of errors encountered |

---

## Preservation Lifecycle

| Phase | Trigger | Action |
|-------|---------|--------|
| Preserve | `/preserve` comment | Label applied, expiry annotation set |
| Warning | 1 hour before expiry | Comment posted on PR |
| Expiry | Expiry time reached | Preserve label removed |
| Cleanup | Next cleanup job run | Namespace deleted |

> **Note:** There is a gap between expiry (preserve label removed) and cleanup (namespace deleted). This is by design - the cleanup job runs every 6 hours.

---

## Troubleshooting

### Preservation Not Working

**Symptoms:**
- `/preserve` command not being recognized
- No confirmation comment posted

**Investigation:**

| Check | Action |
|-------|--------|
| Workflow triggered | Check GitHub Actions runs |
| PR state | Ensure PR is open |
| Namespace exists | `kubectl get ns k8s-ee-pr-<number>` |
| Quota | Check if 3 environments already preserved |

### Environment Deleted Despite Preservation

**Symptoms:**
- Preserved environment was deleted unexpectedly

**Investigation:**

```bash
# Check if preserve label exists
kubectl get namespace <name> -o jsonpath='{.metadata.labels.preserve}'

# Check cleanup job logs
kubectl logs -n platform -l app.kubernetes.io/name=cleanup-job --tail=200
```

**Common Causes:**

| Cause | Resolution |
|-------|------------|
| Preserve label was removed | Re-apply preservation manually |
| Expiry time passed | Re-preserve if still needed |
| Cleanup job bug | Review cleanup job logic |

---

## Related Pages

- [[Operations]]
- [[Cleanup Job]]
- [[K3s Operations]]
