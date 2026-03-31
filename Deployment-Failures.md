# :package: Deployment Failures

This page covers issues related to pod crashes, image pull errors, init containers, OOMKills, and Helm chart problems.

---

## :repeat: Pod CrashLoopBackOff

### Symptoms
- Pod restarts repeatedly
- Status shows `CrashLoopBackOff`
- Restart count keeps increasing

### Diagnosis

```bash
# Check pod status
kubectl get pods -n k8s-ee-pr-{number}

# View logs (current attempt)
kubectl logs -n k8s-ee-pr-{number} <pod-name>

# View logs (previous crash)
kubectl logs -n k8s-ee-pr-{number} <pod-name> --previous

# Check events
kubectl describe pod -n k8s-ee-pr-{number} <pod-name>
```

### Common Causes

| Cause | Log Pattern | Solution |
|-------|-------------|----------|
| Missing env var | `undefined` errors, `Cannot read property`, security errors | Check ConfigMap — see [Missing Environment Variables](#missing-user-defined-environment-variables) below |
| Database connection | `ECONNREFUSED`, `connection refused` | Wait for DB, check service name |
| OOM killed | Exit code 137, `OOMKilled` in status | Increase memory limits |
| Port conflict | `EADDRINUSE`, `address already in use` | Check port configuration |
| Missing file/dir | `ENOENT`, `no such file or directory, mkdir` | Pre-create directories in Dockerfile before `USER node` |
| CORS blocked | `CORS not allowed`, `Access-Control-Allow-Origin` | Add `process.env.PREVIEW_URL` to CORS allowlist |
| Syntax error | Stack trace on startup | Fix application code |

### Resolution by Cause

**Missing environment variable:**
```bash
# Check what env vars are set
kubectl exec -n k8s-ee-pr-{number} <pod-name> -- env | sort

# Check ConfigMap contents
kubectl get configmap -n k8s-ee-pr-{number} -o yaml

# Check Secret exists (won't show values)
kubectl get secrets -n k8s-ee-pr-{number}
```

**Database connection refused:**
```bash
# Check database pod is running
kubectl get pods -n k8s-ee-pr-{number} -l cnpg.io/cluster

# Check database service exists
kubectl get svc -n k8s-ee-pr-{number} | grep postgresql

# Test DNS resolution from app pod
kubectl exec -n k8s-ee-pr-{number} <app-pod> -- nslookup k8s-ee-pr-{number}-postgresql-rw
```

### Missing User-Defined Environment Variables

**Symptoms:**
- Pod crashes with errors about missing config (e.g., `JWT_SECRET must be set`, `undefined`)
- Application starts but behaves unexpectedly (wrong `NODE_ENV`, missing API keys)
- ConfigMap only contains platform variables (`PORT`, `PR_NUMBER`, `COMMIT_SHA`) but not your custom env vars

**Diagnosis:**
```bash
# Check what env vars are in the ConfigMap
kubectl get configmap {namespace}-app-config -n {namespace} -o yaml

# Check what env vars the pod actually sees
kubectl exec -n {namespace} <pod-name> -- env | sort
```

If your `k8s-ee.yaml` `env:` values are missing from the ConfigMap, verify:

1. **Values are strings:** All env values must be strings. Wrap booleans and numbers in quotes:
   ```yaml
   env:
     AUTH_BYPASS_LDAP: "true"    # Correct (string)
     PORT_NUMBER: "8080"         # Correct (string)
   ```
2. **Indentation is correct:** `env:` must be at the root level of `k8s-ee.yaml`, not nested under `app:` or `databases:`
3. **Platform version:** Ensure the k8s-ephemeral-environments ref includes the env injection fix (commit `8872a1e` or later)

> :bulb: Database connection variables (`DATABASE_URL`, `PGHOST`, `MINIO_ENDPOINT`, etc.) are injected separately by database charts and do not need to be in the `env:` section.

### CORS Errors on Preview URL

**Symptoms:**
- Frontend loads but API calls fail
- Browser console shows `CORS policy` errors
- App logs show "CORS not allowed" or similar messages

**Root Cause:** The preview URL (`https://{projectId}-pr-{N}.{domain}`) is a new origin not present in your application's CORS allowlist.

**Resolution:** Add the platform-injected `PREVIEW_URL` environment variable to your CORS allowed origins:

```javascript
const allowedOrigins = [
  'http://localhost:3000',
  'http://localhost:5173',
  process.env.PREVIEW_URL,  // k8s-ee preview domain
].filter(Boolean);
```

### File System Permission Errors

**Symptoms:**
- Pod crashes with `ENOENT: no such file or directory, mkdir 'some-dir/'`
- `EACCES: permission denied` errors at startup

**Root Cause:** The app runs as a non-root user (`node`, UID 1000) and cannot create directories at runtime.

**Resolution:** Pre-create required directories in your Dockerfile before switching to the non-root user:

```dockerfile
RUN mkdir -p /app/upload && chown node:node /app/upload
USER node
```

---

## :framed_picture: ImagePullBackOff

### Symptoms
- Pod stuck in `ImagePullBackOff` or `ErrImagePull`
- Events show `403 Forbidden` or `401 Unauthorized` from GHCR or ECR
- Image tag not found errors

### Diagnosis

```bash
# Check pod events
kubectl describe pod -n k8s-ee-pr-{number} <pod-name> | grep -A10 Events

# Look for specific error
kubectl get events -n k8s-ee-pr-{number} | grep -i "pull"
```

### Common Causes

**GHCR (default):**

| Cause | Error Message | Solution |
|-------|---------------|----------|
| Image doesn't exist | `manifest unknown` | Check GHCR for the tag |
| Package is private | `403 Forbidden` | Make package public |
| Wrong tag | `not found` | Verify PR tag matches (`pr-N` format) |
| Registry unreachable | `timeout` | Check network connectivity |

**ECR (`registry-type: ecr`):**

| Cause | Error Message | Solution |
|-------|---------------|----------|
| Missing credentials | `no basic auth credentials` | Check `ECR_ROLE_TO_ASSUME` repository variable and IAM role trust policy |
| Expired token | `401 Unauthorized` | ECR tokens expire after 12h; re-run the workflow |
| Wrong region | `RepositoryNotFoundException` | Verify `ecr-region` matches the ECR repository region |
| Missing IAM permissions | `AccessDeniedException` | Ensure IAM role has `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` |

### Resolution

**Check if image exists:**
```bash
# Check package exists
gh api /orgs/{org}/packages/container/{repo}%2F{image} --jq '.name'

# Check package visibility (should be "public")
gh api /orgs/{org}/packages/container/{repo}%2F{image} --jq '.visibility'

# List available tags
gh api /orgs/{org}/packages/container/{repo}%2F{image}/versions --jq '.[].metadata.container.tags[]'
```

**GHCR — If package is private:**

1. Go to `https://github.com/organizations/{org}/settings/packages`
2. Enable "Allow members to change container package visibility to public"
3. Re-run the workflow to make the package public

**GHCR — Manual fix (if org setting was enabled after first build):**

1. Go to `https://github.com/orgs/{org}/packages/container/package/{repo}%2F{image}`
2. Click "Package settings" -> "Change package visibility" -> "Public"

> :bulb: **Tip:** The platform automatically sets packages to public after pushing. If you see this error, the org setting may not be enabled.

**ECR — Troubleshooting:**

```bash
# Verify credentials work
aws sts get-caller-identity

# Check if repository exists
aws ecr describe-repositories --repository-names {image-name} --region {region}

# Verify image exists
aws ecr list-images --repository-name {image-name} --region {region}

# Check pull secret in namespace
kubectl get secret ecr-pull-secret -n {namespace} -o yaml
```

> :bulb: **Note:** ECR repositories are auto-created on first push. If using ECR, ensure `registry-type: ecr`, `ecr-region`, and `ecr-role-to-assume` are set in your workflow, and the `ECR_ROLE_TO_ASSUME` repository variable contains the correct IAM role ARN.

> :bulb: **Note:** ECR image tags (`pr-N`) are automatically deleted when the PR environment is destroyed. If you see `ImagePullBackOff` on a restarted pod after the PR was closed and reopened, the image may have been cleaned up — push a new commit to trigger a fresh build.

---

## :hourglass: Init Container Stuck

### Symptoms
- Pod shows `Init:0/1` or `Init:0/2` status
- Main container never starts
- Init container running indefinitely

### Diagnosis

```bash
# Check which init container is stuck
kubectl describe pod -n k8s-ee-pr-{number} <pod-name>

# Check init container logs
kubectl logs -n k8s-ee-pr-{number} <pod-name> -c wait-for-postgresql
kubectl logs -n k8s-ee-pr-{number} <pod-name> -c wait-for-mongodb
kubectl logs -n k8s-ee-pr-{number} <pod-name> -c wait-for-redis
```

### Common Causes

| Cause | Init Container | Solution |
|-------|----------------|----------|
| Database not ready | `wait-for-*` | Wait for database pod to be Running |
| Wrong service name | `wait-for-*` | Check service DNS name |
| Network policy blocking | `wait-for-*` | Verify egress policy allows DB access |
| Database pod crashed | `wait-for-*` | Check database pod logs |

### Init Container Commands Reference

| Database | Tool | Command |
|----------|------|---------|
| PostgreSQL | `pg_isready` | `pg_isready -h $HOST -p 5432 -U app` |
| MongoDB | `mongosh` | `mongosh --host $HOST --eval "db.adminCommand('ping')"` |
| Redis | `redis-cli` | `redis-cli -h $HOST ping` |
| MinIO | `curl` | `curl -sf http://$HOST:9000/minio/health/live` |
| MariaDB | `mariadb-admin` | `mariadb-admin ping -h $HOST -u root` |

### Resolution

```bash
# Check target database pod
kubectl get pods -n k8s-ee-pr-{number} -l cnpg.io/cluster  # PostgreSQL
kubectl get pods -n k8s-ee-pr-{number} -l app=mongodb       # MongoDB

# If database pod is not running, check its events
kubectl describe pod -n k8s-ee-pr-{number} <db-pod>

# Test connectivity manually
kubectl run debug --rm -it --image=postgres:16 -n k8s-ee-pr-{number} -- \
  pg_isready -h k8s-ee-pr-{number}-postgresql-rw -p 5432 -U app
```

---

## :boom: Init Container OOMKilled

### Symptoms
- Pod shows `Init:OOMKilled` status
- Init container restarts repeatedly with exit code 137
- Main container never starts

### Diagnosis

```bash
# Check pod status for OOMKilled
kubectl describe pod -n k8s-ee-pr-{number} <pod-name> | grep -A5 "Last State"

# Check init container resource usage
kubectl describe pod -n k8s-ee-pr-{number} <pod-name> | grep -A10 "Init Containers"
```

### Memory Requirements by Init Container

| Init Container | Required Memory | Notes |
|----------------|-----------------|-------|
| wait-for-postgresql | 64Mi | `pg_isready` is lightweight |
| wait-for-mongodb | **256Mi** | `mongosh` needs significant memory |
| wait-for-redis | 64Mi | `redis-cli` is lightweight |
| wait-for-minio | 64Mi | `curl` is lightweight |
| wait-for-mariadb | 64Mi | `mariadb-admin` is lightweight |

> :warning: **Warning:** The MongoDB init container using `mongo:7-jammy` + `mongosh` needs **256Mi minimum**. It will OOMKill at 128Mi.

### Resolution

If your chart has incorrect memory limits, update your Helm values:

```yaml
initContainers:
  waitForMongodb:
    resources:
      limits:
        memory: 256Mi
      requests:
        memory: 128Mi
```

---

## :skull: OOMKilled (Main Container)

### Symptoms
- Pod shows `OOMKilled` in status
- Exit code 137
- Container restarts with increasing backoff

### Diagnosis

```bash
# Check if OOMKilled
kubectl describe pod -n k8s-ee-pr-{number} <pod-name> | grep -i oom

# Check memory limits
kubectl get pod -n k8s-ee-pr-{number} <pod-name> -o jsonpath='{.spec.containers[0].resources}'

# Check actual memory usage (if pod is running)
kubectl top pod -n k8s-ee-pr-{number}
```

### Resolution

Increase memory limits in your deployment or Helm values:

```yaml
resources:
  limits:
    memory: 512Mi  # Increase from default
  requests:
    memory: 256Mi
```

> :bulb: **Tip:** Monitor memory usage over time with Grafana to set appropriate limits.

---

## :robot: MongoDB ServiceAccount Not Found

### Symptoms
- MongoDB StatefulSet fails to create pods
- Error: `serviceaccount "mongodb-database" not found`

### Diagnosis

```bash
kubectl get sa -n k8s-ee-pr-{number}
kubectl get events -n k8s-ee-pr-{number} | grep mongodb
```

### Resolution

The MongoDB chart should create this ServiceAccount automatically. If missing:

```bash
# Check if Helm deployed the MongoDB chart correctly
helm get manifest app -n k8s-ee-pr-{number} | grep -A5 "kind: ServiceAccount"

# Manual fix (temporary)
kubectl create serviceaccount mongodb-database -n k8s-ee-pr-{number}
```

> :book: **Related:** See [[Database-Issues#mongodb-rbac-issues]] for more MongoDB RBAC issues.

---

## :construction: Helm Chart Issues

### Chart Changes Not Taking Effect in PR

**Symptoms:**
- Modified a library chart but change doesn't appear in PR deployment
- ServiceAccounts, ConfigMaps, or other resources from chart changes are missing

**Root Cause:** PR environments now use local charts by default. If you're seeing this, check the deploy logs.

**Diagnosis:**
```bash
# Check which chart version is deployed
helm list -n k8s-ee-pr-{number}

# Check deploy logs for local chart usage
# Look for: "Using local charts from: ./charts/k8s-ee-app"
```

### Local Chart Dependency Build Failures

**Symptoms:**
- Deploy App step fails with "helm dependency build" error
- Error: `the lock file (Chart.lock) is out of sync`

**Resolution:** The deploy-app action automatically removes `Chart.lock`. If you see this error, ensure you're using the latest version of the action.

### Sparse Checkout Missing Charts Directory

**Symptoms:**
- Deploy App step fails with "charts/k8s-ee-app directory not found"
- Error: `Chart.yaml file is missing`

**Resolution:** Ensure deploy-app job includes all chart directories:

```yaml
sparse-checkout: |
  .github/actions
  charts/k8s-ee-app
  charts/postgresql
  charts/mongodb
  charts/redis
  charts/minio
  charts/mariadb
sparse-checkout-cone-mode: false
```

---

## :racing_car: Initialization Race Conditions

### Symptoms
- "Migration failed" errors immediately at startup
- "Database not connected" errors on first requests
- App works after manual pod restart
- Logs show connection errors followed by app starting anyway

### Root Cause

Even with proper init containers, a small timing window can exist:

```
1. PostgreSQL pod starts and initializes
2. Init container (pg_isready) confirms readiness  --> SUCCESS
3. App pod starts (small timing gap here)          --> GAP
4. onModuleInit() runs immediately
5. Transient connection issue                      --> MIGRATION FAILS
6. App starts with broken database state
```

### Diagnosis

```bash
# Check if this is a race condition (look for timing)
kubectl logs -n k8s-ee-pr-{number} -l k8s-ee/project-id={projectId} | \
  grep -E "(not ready|retry|connection refused)"

# Check init container logs
kubectl logs -n k8s-ee-pr-{number} <pod-name> -c wait-for-postgresql

# Verify database pod readiness
kubectl get pods -n k8s-ee-pr-{number} -l cnpg.io/cluster -o wide
```

### Resolution

**Immediate fix:**
```bash
kubectl rollout restart deployment -n k8s-ee-pr-{number} <app-deployment>
```

**Permanent fix:** Implement retry logic in your application:
```typescript
// In onModuleInit(), wait for database before migrations
await this.waitForDatabase();  // Retries 3 times, 1s delay
await this.runMigrations();    // Only after connection confirmed
```

> :bulb: **Best Practice:** Both init containers AND application retry should be implemented (defense in depth).

---

## :link: Related Pages

- [[Troubleshooting]] - Main troubleshooting hub
- [[Quick-Diagnosis]] - Visual diagnosis flowchart
- [[Namespace-Issues]] - Quota and namespace problems
- [[Database-Issues]] - Database connectivity and auth
- [[Useful-Commands]] - kubectl reference
