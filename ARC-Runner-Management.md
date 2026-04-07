# ARC Runner Management

This runbook covers operations for the Actions Runner Controller (ARC) which provides self-hosted GitHub Actions runners.

---

## Overview

ARC provides self-hosted GitHub Actions runners that run inside the k3s cluster. Runners have native kubectl access and scale automatically based on workflow demand.

**Current Configuration:** Org-level runners for `koder-cat` organization.

| Component | Namespace | Purpose |
|-----------|-----------|---------|
| ARC Controller | `arc-systems` | Manages runner lifecycle |
| Runner Scale Set | `arc-runners` | Ephemeral runner pods |
| GitHub Org | `koder-cat` | All repos in this org can use the runners |

---

## Common Operations

### Check Runner Status

| Command | Purpose |
|---------|---------|
| `kubectl get pods -n arc-systems` | View controller pods |
| `kubectl get pods -n arc-runners` | View runner pods (empty when idle) |
| `kubectl get autoscalingrunnerset -n arc-runners` | Check scale set status |

```bash
# View controller pods
kubectl get pods -n arc-systems

# View runner pods (will be empty when no jobs running)
kubectl get pods -n arc-runners

# Check runner scale set status
kubectl get autoscalingrunnerset -n arc-runners
```

### View Logs

```bash
# Controller logs
kubectl logs -n arc-systems -l app.kubernetes.io/name=gha-runner-scale-set-controller -f

# Runner logs (when a job is running)
kubectl logs -n arc-runners -l app.kubernetes.io/component=runner -f
```

### Verify GitHub Registration

| Step | Action |
|------|--------|
| 1 | Go to https://github.com/organizations/koder-cat/settings/actions/runners |
| 2 | Look for `arc-runner-set-k8s-ee` in the list |
| 3 | Status should show "Idle" or "Active" |

### Force Runner Restart

If runners are stuck:

```bash
# Delete runner pods (new ones will be created)
kubectl delete pods -n arc-runners -l app.kubernetes.io/component=runner

# If controller is stuck, restart it
kubectl rollout restart deployment -n arc-systems -l app.kubernetes.io/name=gha-runner-scale-set-controller
```

---

## Configuration Updates

### Update Runner Configuration

| Step | Action |
|------|--------|
| 1 | Edit the values file: `k8s/arc/values-runner-set.yaml` |
| 2 | Apply the update with Helm |

```bash
helm upgrade arc-runner-set-k8s-ee \
  --namespace arc-runners \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  --version 0.10.1 \
  -f k8s/arc/values-runner-set.yaml
```

### Scale Runners Manually

```bash
# Increase max runners temporarily
helm upgrade arc-runner-set-k8s-ee \
  --namespace arc-runners \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  --version 0.10.1 \
  --set maxRunners=5 \
  --reuse-values
```

---

## Troubleshooting

### Runners Not Registering

**Symptoms:**
- No runners appear in GitHub organization settings
- Workflows stay queued indefinitely

**Investigation:**

| Step | Command |
|------|---------|
| 1 | Check secret exists | `kubectl get secret github-app-secret -n arc-runners` |
| 2 | Verify secret contents | See command below |
| 3 | Check controller logs | See command below |

```bash
# Verify secret contents
kubectl get secret github-app-secret -n arc-runners -o jsonpath='{.data.github_app_id}' | base64 -d

# Check controller logs for auth errors
kubectl logs -n arc-systems -l app.kubernetes.io/name=gha-runner-scale-set-controller | grep -i error
```

**Resolution:**
- Verify GitHub App credentials are correct
- Regenerate secret if expired

---

### Workflow Stuck on "Queued"

**Symptoms:**
- Jobs remain in "Queued" status
- Runner pods not being created

**Investigation:**

| Check | Action |
|-------|--------|
| Runners registered | Verify in GitHub UI |
| Label match | Ensure `runs-on: arc-runner-set-k8s-ee` matches scale set name |
| Pod scheduling | Check for scheduling issues |

```bash
kubectl describe pods -n arc-runners
```

---

### Jobs Queued but Listener Shows "assigned job: 0"

**Symptoms:**
- Listener is running but GitHub isn't sending job notifications
- Logs show `totalAvailableJobs: 0`

**Investigation:**

**Step 1: Check listener logs**

```bash
# Get listener pod name (runs in arc-systems, not arc-runners)
kubectl get pods -n arc-systems

# Check for errors
kubectl logs -n arc-systems -l app.kubernetes.io/name=arc-runner-set-k8s-ee --tail=50
```

Look for:
- `totalAvailableJobs: 0` - GitHub reports no jobs for this runner
- Authentication errors (401, 403)
- Network errors (`no route to host`)

**Step 2: Verify runner group access**

```bash
# Requires gh cli with admin:org scope
gh auth refresh -h github.com -s admin:org

# Check runner groups
gh api /orgs/koder-cat/actions/runner-groups --jq '.runner_groups[] | {name, visibility}'

# Check if runners are registered
gh api /orgs/koder-cat/actions/runners --jq '.runners[] | {name, status}'
```

**Step 3: Check runner group in GitHub UI**

| Step | Action |
|------|--------|
| 1 | Go to https://github.com/organizations/koder-cat/settings/actions/runner-groups |
| 2 | Click **Default** runner group |
| 3 | Verify "Repository access" is set to **All repositories** |

**Step 4: Force fresh registration**

```bash
# Uninstall
helm uninstall arc-runner-set-k8s-ee -n arc-runners

# Wait for cleanup
sleep 10

# Reinstall with fresh registration
helm install arc-runner-set-k8s-ee \
  --namespace arc-runners \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  --version 0.10.1 \
  -f k8s/arc/values-runner-set.yaml

# Verify listener starts
kubectl get pods -n arc-systems -w
```

**Step 5: Verify GitHub App permissions**

The GitHub App needs these **Organization permissions**:
- Self-hosted runners: **Read and write**

| Step | Action |
|------|--------|
| 1 | Go to https://github.com/organizations/koder-cat/settings/apps |
| 2 | Click on your ARC runner app |
| 3 | Go to **Permissions & events** |
| 4 | Under **Organization permissions**, verify "Self-hosted runners" is "Read and write" |
| 5 | If changed, approve the new permissions in the installation settings |

---

### Runner Crashes with "Not configured"

**Symptoms:**
- Runner pods fail with: `An error occurred: Not configured. Run config.(sh/cmd) to configure the runner.`
- Pods fail more than 5 times

**Cause:** Custom template in `values-runner-set.yaml` overrides JIT (Just-In-Time) configuration injection.

**Resolution:**

> **Warning:** Only set `serviceAccountName` in the template. Do NOT override container spec (image, command, resources, volumeMounts).

```yaml
# CORRECT - minimal template
template:
  spec:
    serviceAccountName: arc-runner-sa

# WRONG - breaks JIT config
template:
  spec:
    containers:
      - name: runner
        image: ghcr.io/actions/actions-runner:2.321.0  # DON'T DO THIS
        command: ["/home/runner/run.sh"]               # DON'T DO THIS
```

---

### Public Repos Not Getting Runners

**Symptoms:**
- Jobs from public repositories stay queued indefinitely
- Private repos in the same org work fine

**Cause:** Org-level runner groups block public repos by default.

**Resolution:**

```bash
# Check current setting
gh api /orgs/koder-cat/actions/runner-groups/1 --jq '.allows_public_repositories'

# Enable public repos
gh api --method PATCH /orgs/koder-cat/actions/runner-groups/1 \
  -F allows_public_repositories=true
```

Or via GitHub UI:

| Step | Action |
|------|--------|
| 1 | Go to https://github.com/organizations/koder-cat/settings/actions/runner-groups |
| 2 | Click **Default** runner group |
| 3 | Enable **"Allow public repositories"** |

---

### Runner Pods CrashLooping

**Symptoms:**
- Runner pods constantly restarting

**Investigation:**

```bash
# Check pod logs
kubectl logs -n arc-runners <pod-name>

# Check events
kubectl get events -n arc-runners --sort-by='.lastTimestamp'
```

**Common Causes:**

| Cause | Resolution |
|-------|------------|
| Memory limits too low | Increase memory in values.yaml |
| Image pull errors | Check ARM64 compatibility |
| ServiceAccount permissions | Verify RBAC is applied |
| JIT config broken | See "Not configured" section above |

---

### kubectl Access Issues in Workflow

**Symptoms:**
- Workflows fail with permission errors when running kubectl commands

**Investigation:**

```bash
# Verify RBAC is applied
kubectl get clusterrolebinding arc-runner-binding

# Test permissions
kubectl auth can-i create namespaces --as=system:serviceaccount:arc-runners:arc-runner-sa
```

**Resolution:**
- Reapply RBAC manifests from `k8s/arc/runner-rbac.yaml`

---

## Maintenance

### Update ARC Version

```bash
# Update controller
helm upgrade arc \
  --namespace arc-systems \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller \
  --version NEW_VERSION

# Update runner scale set
helm upgrade arc-runner-set-k8s-ee \
  --namespace arc-runners \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  --version NEW_VERSION \
  -f k8s/arc/values-runner-set.yaml
```

### Rotate GitHub App Private Key

| Step | Action |
|------|--------|
| 1 | Generate new key in GitHub App settings |
| 2 | Update the Kubernetes secret |
| 3 | Restart controller |

```bash
# Update the secret
kubectl create secret generic github-app-secret \
  --namespace arc-runners \
  --from-literal=github_app_id="APP_ID" \
  --from-literal=github_app_installation_id="INSTALLATION_ID" \
  --from-file=github_app_private_key="new-private-key.pem" \
  --dry-run=client -o yaml | kubectl apply -f -

# Restart controller
kubectl rollout restart deployment -n arc-systems
```

### Clean Up Completed Runner Pods

Runner pods should be automatically cleaned up, but if needed:

```bash
kubectl delete pods -n arc-runners --field-selector=status.phase=Succeeded
kubectl delete pods -n arc-runners --field-selector=status.phase=Failed
```

---

## Disaster Recovery

### Complete Reinstall

If ARC is completely broken:

```bash
# Remove everything
helm uninstall arc-runner-set-k8s-ee -n arc-runners
helm uninstall arc -n arc-systems
kubectl delete namespace arc-runners
kubectl delete namespace arc-systems

# Wait for cleanup
sleep 30

# Reinstall following k8s/arc/README.md
```

### Backup Configuration

Key items to backup:

| Item | Location |
|------|----------|
| GitHub App private key | Stored securely outside cluster |
| Values files | `k8s/arc/values-*.yaml` (in git) |
| App ID and Installation ID | Document in secure location |

---

## Related Pages

- [[Operations]]
- [[K3s Operations]]
- [[Cluster Recovery]]
