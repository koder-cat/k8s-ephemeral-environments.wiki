# :file_folder: Namespace Issues

This page covers issues related to namespace creation, ResourceQuotas, and orphaned namespaces.

---

## :x: Namespace Not Created

### Symptoms
- No namespace `k8s-ee-pr-{number}` exists
- GitHub Actions workflow failed or didn't run
- PR comment bot never posted preview URL

### Diagnosis

```bash
# Check if namespace exists
kubectl get ns | grep k8s-ee-pr

# Check GitHub Actions logs
gh run list --branch <branch-name>
gh run view <run-id> --log-failed
```

### Common Causes

| Cause | Symptoms | Solution |
|-------|----------|----------|
| Organization not authorized | "not authorized" in workflow logs | Request access (see [[Troubleshooting#authorization-issues]]) |
| Workflow not triggered | No workflow run for the branch | Check PR is from correct repo, not a fork |
| Runner unavailable | Jobs queued indefinitely | Check `arc-runners` namespace for healthy runners |
| Runner crashes with "Not configured" | Runner pod keeps restarting | JIT config broken - check ARC values file |
| kubectl auth failed | "forbidden" errors in logs | Verify runner ServiceAccount permissions |
| Previous run conflict | "already exists" error | Delete stale namespace manually |

### Resolution

```bash
# Check runner status
kubectl get pods -n arc-runners

# Check listener pod (receives job notifications)
kubectl logs -n arc-systems -l app.kubernetes.io/name=arc-runner-set-k8s-ee --tail=50

# Verify runner group allows public repos (if applicable)
gh api /orgs/{org}/actions/runner-groups --jq '.runner_groups[] | {name, allows_public_repositories}'

# Re-run failed workflow
gh run rerun <run-id>

# Manual namespace cleanup if stuck
kubectl delete ns k8s-ee-pr-{number} --force --grace-period=0
```

> :bulb: **Tip:** Most namespace creation failures can be resolved by re-running the failed workflow after fixing the underlying issue.

---

## :chart_with_upwards_trend: ResourceQuota Exceeded

### Symptoms
- Namespace created but pods stuck in `Pending`
- Events show quota exceeded errors
- Error message like: `exceeded quota: pr-quota, requested: limits.cpu=200m, used: limits.cpu=900m, limited: limits.cpu=1`

> :bulb: **Note:** The platform now **automatically calculates** quotas based on enabled databases. This issue should be rare with current configurations.

### Diagnosis

```bash
# Check quota usage vs limits
kubectl describe resourcequota pr-quota -n k8s-ee-pr-{number}

# Check events for quota errors
kubectl get events -n k8s-ee-pr-{number} --sort-by='.lastTimestamp' | grep -i exceeded
```

**Example output:**
```
Name:       pr-quota
Namespace:  k8s-ee-pr-42

Resource         Used    Hard
--------         ----    ----
limits.cpu       900m    1
limits.memory    768Mi   1Gi
requests.cpu     450m    500m
requests.memory  512Mi   512Mi
```

### Common Causes

| Cause | Solution |
|-------|----------|
| Namespace created before quota fix | Close and reopen PR to recreate with correct quota |
| Previous pods not cleaned | Old resources still consuming quota |
| More databases enabled than expected | Check k8s-ee.yaml configuration |

### Resource Consumption by Service

| Service | CPU Limit | Memory Limit | Storage |
|---------|-----------|--------------|---------|
| Application | 300m | 512Mi | - |
| PostgreSQL | 500m | 512Mi | 2Gi |
| MongoDB | 500m + 1000m (init) | 512Mi + 128Mi | 3Gi |
| Redis | 200m | 128Mi | - |
| MinIO | 500m + 500m (sidecar) | 512Mi + 512Mi | 2Gi |
| MariaDB | 300m | 256Mi | 2Gi |

### Resolution

**Option 1: Close and reopen PR (recommended)**
```bash
# Close the PR via GitHub UI or CLI
gh pr close {number}

# Wait a moment, then reopen
gh pr reopen {number}
```
This recreates the namespace with the correct auto-calculated quota.

**Option 2: Manual patch (if Option 1 not feasible)**
```bash
kubectl patch resourcequota pr-quota -n k8s-ee-pr-{number} --type='merge' \
  -p '{"spec":{"hard":{"limits.cpu":"3","limits.memory":"4Gi","requests.storage":"10Gi"}}}'
```

> :book: **Related:** See [[Configuration-Reference#resource-requirements-by-database]] for how quotas are calculated.

---

## :arrows_counterclockwise: ResourceQuota Exceeded During Rolling Updates

### Symptoms
- Deployment stuck during update
- New ReplicaSet unable to create pods
- Error: `exceeded quota: pr-quota, requested: requests.memory=128Mi, used: requests.memory=1242593Ki, limited: requests.memory=1280Mi`
- Rolling update fails while old pod still runs

### Root Cause

During rolling updates, Kubernetes runs **both old and new pods simultaneously**. The quota must accommodate this overlap:

```
Old pod: 128Mi memory requests (still running)
New pod: 128Mi memory requests (trying to start)
─────────────────────────────────────────────
Total needed: 256Mi additional headroom
```

### Diagnosis

```bash
# Check if new ReplicaSet can't create pods
kubectl get events -n k8s-ee-pr-{number} | grep -i exceeded

# Check ReplicaSet status
kubectl get replicaset -n k8s-ee-pr-{number}

# See which RS is stuck
kubectl describe deployment -n k8s-ee-pr-{number} <deployment-name>
```

### Resolution

The platform now includes **automatic headroom buffer** for rolling updates:

| Resource Type | Buffer Added |
|---------------|--------------|
| CPU requests | +100m (app pod) |
| Memory requests | +256Mi (app pod) |
| CPU limits | +300m (app pod) + 15% |
| Memory limits | +512Mi (app pod) + 15% |

**If you see this on older namespaces:**
```bash
# Best solution: recreate namespace with updated quota
gh pr close {number} && gh pr reopen {number}
```

---

## :ghost: Orphaned Namespaces

### Symptoms
- Namespace exists but PR is closed/merged
- Resources consuming cluster capacity
- No preserve label on namespace

### Diagnosis

```bash
# List all PR namespaces
kubectl get ns -l k8s-ee/managed=true

# Check if associated PR is still open
# Look at the namespace name pattern: k8s-ee-pr-{number}
gh pr view {number} --json state
```

### How Cleanup Works

The platform has **two cleanup mechanisms**:

1. **PR Close Workflow** - Deletes namespace immediately when PR is closed/merged
2. **Cleanup CronJob** - Runs every 6 hours to catch missed namespaces

### Manual Cleanup

```bash
# Delete a specific orphaned namespace
kubectl delete ns k8s-ee-pr-{number}

# List and delete all orphaned namespaces (careful!)
for ns in $(kubectl get ns -l k8s-ee/managed=true -o name); do
  echo "Checking $ns..."
  # Add your logic to verify PR is closed before deleting
done
```

> :warning: **Warning:** Always verify the associated PR is actually closed before deleting a namespace manually.

---

## :hourglass_flowing_sand: Stuck Terminating Namespace

### Symptoms
- Namespace shows `Terminating` status
- Deletion hangs for more than 5 minutes
- Cannot create new namespace with same name

### Diagnosis

```bash
# Check namespace status
kubectl get ns k8s-ee-pr-{number} -o yaml

# Look for finalizers blocking deletion
kubectl get ns k8s-ee-pr-{number} -o jsonpath='{.spec.finalizers}'
```

### Common Causes

| Cause | Solution |
|-------|----------|
| Resources with finalizers | Remove finalizers from stuck resources |
| API server webhook timeout | Check webhook configurations |
| PVC stuck deleting | Force delete PVCs first |

### Resolution

```bash
# Option 1: Remove finalizers from namespace
kubectl patch ns k8s-ee-pr-{number} -p '{"spec":{"finalizers":null}}' --type=merge

# Option 2: Find and remove stuck resources
kubectl api-resources --verbs=list --namespaced -o name | \
  xargs -n 1 kubectl get --show-kind --ignore-not-found -n k8s-ee-pr-{number}

# Option 3: Force delete (last resort)
kubectl delete ns k8s-ee-pr-{number} --force --grace-period=0
```

> :warning: **Warning:** Force deletion may leave orphaned resources. Use only when other methods fail.

---

## :shield: Preserved Namespaces

### Understanding Preserve Labels

Namespaces can be preserved beyond PR closure using the `/preserve` command:

```bash
# Check if namespace is preserved
kubectl get ns k8s-ee-pr-{number} -o jsonpath='{.metadata.labels.k8s-ee/preserve-until}'
```

### Preserve Limits

| Limit | Value |
|-------|-------|
| Maximum duration | 48 hours |
| Max preserved per user | 3 environments |

### Manual Preserve Management

```bash
# Add preserve label (48 hours from now)
PRESERVE_UNTIL=$(date -u -d "+48 hours" +%Y-%m-%dT%H:%M:%SZ)
kubectl label ns k8s-ee-pr-{number} k8s-ee/preserve-until=$PRESERVE_UNTIL --overwrite

# Remove preserve label (allow cleanup)
kubectl label ns k8s-ee-pr-{number} k8s-ee/preserve-until-
```

> :book: **Related:** See [[Preserve-Environment]] for detailed preserve documentation.

---

## :link: Related Pages

- [[Troubleshooting]] - Main troubleshooting hub
- [[Quick-Diagnosis]] - Visual diagnosis flowchart
- [[Deployment-Failures]] - Pod-level issues
- [[Configuration-Reference]] - k8s-ee.yaml settings
- [[Useful-Commands]] - kubectl reference
