# Security and Access Control

This guide covers the security architecture of k8s-ephemeral-environments and the organization allowlist feature for controlling access to the platform.

---

## :mag: Overview

The platform implements **defense-in-depth** with multiple security layers:

| Layer | Description |
|-------|-------------|
| :key: **Access Control** | Organization allowlist restricts who can create environments |
| :globe_with_meridians: **Network Isolation** | NetworkPolicies restrict pod-to-pod communication |
| :lock: **Secret Management** | Sealed Secrets for GitOps-safe secret storage |
| :package: **Container Security** | Non-root containers with dropped capabilities |
| :mag_right: **Image Security** | CVE scanning and SBOM generation |
| :bar_chart: **Resource Isolation** | ResourceQuota and LimitRange per namespace |

---

## :key: Organization Allowlist

### How It Works

k8s-ephemeral-environments uses an organization allowlist to control which repositories can create ephemeral PR environments. This prevents unauthorized use of cluster resources and enables multi-tenant security.

**Validation Flow:**

```
Repository: koder-cat/myapp
            └── Owner: koder-cat (organization)
                       └── Checked against allowlist

Repository: genesluna/demo-app
            └── Owner: genesluna (user)
                       └── Checked against allowlist
```

1. When a PR is opened, the reusable workflow validates the calling repository
2. The owner is extracted from the repository name (`owner/repo` -> `owner`)
3. The owner is checked against the allowlist (case-insensitive)
4. If not allowed, the workflow fails immediately with a clear error message

> :memo: **Note:** Both GitHub organizations and individual users can be added to the allowlist. The `organizations` field name is historical - it works for both types.

---

### Configuration

The allowlist is defined in `.github/config/allowed-orgs.json`:

```json
{
  "$schema": "./allowed-orgs.schema.json",
  "mode": "allowlist",
  "description": "Organizations and users allowed to use k8s-ephemeral-environments",
  "organizations": [
    "edgebr",
    "genesluna",
    "koder-cat"
  ],
  "repositories": []
}
```

### Configuration Fields

| Field | Required | Description |
|-------|----------|-------------|
| `mode` | Yes | Access control mode (see below) |
| `description` | No | Human-readable description |
| `organizations` | Yes | Array of allowed organization/user names |
| `repositories` | No | Specific repositories to allow (overrides org-level) |

### Access Control Modes

| Mode | Behavior |
|------|----------|
| `allowlist` | Only listed organizations can use the platform **(recommended)** |
| `denylist` | All organizations except listed ones can use the platform |
| `disabled` | No access control (allows all - **not recommended for production**) |

> :warning: **Security Warning:** `denylist` mode allows all organizations except those explicitly listed. This is generally less secure than `allowlist` mode because unknown organizations are allowed by default. Only use `denylist` mode in controlled environments where you trust most users by default.

### Repository Overrides

You can allow specific repositories from non-allowed organizations:

```json
{
  "mode": "allowlist",
  "organizations": ["genesluna"],
  "repositories": ["external-org/special-repo"]
}
```

This allows `external-org/special-repo` even though `external-org` is not in the organizations list.

> :memo: **Note:** In `denylist` mode, entries in the `repositories` array are additional blocks (not exceptions). Repository overrides as exceptions only work in `allowlist` mode.

---

### Behavior Summary

| Scenario | Result |
|----------|--------|
| Org in allowlist | :white_check_mark: Allowed |
| Org not in allowlist | :x: Blocked with error |
| Specific repo in repositories list | :white_check_mark: Allowed (overrides org-level) |
| Empty organizations + mode=allowlist | :x: Blocks all (fail-safe) |
| mode=disabled | :white_check_mark: Allows all |
| Config file missing | :white_check_mark: Allows all with warning (backwards compatibility) |

### Error Message

When access is denied, the workflow fails with a clear message:

```
============================================================
ERROR: Organization 'unauthorized-org' is not authorized
============================================================

Repository 'unauthorized-org/some-repo' attempted to use k8s-ephemeral-environments
but the organization is not in the allowed list.

To request access, please open an issue at:
https://github.com/koder-cat/k8s-ephemeral-environments/issues
```

---

### Security Properties

| Property | Description |
|----------|-------------|
| **Case-insensitive** | Prevents bypass via case manipulation |
| **Fail-safe** | Empty allowlist denies all access |
| **Audit trail** | Changes tracked in git history |
| **CODEOWNERS protected** | Requires owner approval to modify |

---

## :globe_with_meridians: Network Isolation

### Default Deny Policy

All PR namespaces start with a default-deny policy that blocks all ingress and egress traffic:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### Allowed Traffic

Specific policies allow only necessary traffic:

| Policy | Direction | From/To | Port | Purpose |
|--------|-----------|---------|------|---------|
| allow-ingress-controller | Ingress | Traefik (kube-system) | 3000 | External HTTP/HTTPS via preview URLs |
| allow-same-namespace | Ingress | Same namespace | All | App-to-database communication |
| allow-egress | Egress | DNS, K8s API, Internet | 53, 6443, * | DNS resolution, external APIs |
| allow-observability | Ingress | Prometheus (observability) | All | Metrics scraping |

### Cross-Namespace Isolation

- :x: PR namespaces cannot communicate with each other
- :white_check_mark: Only platform namespaces (kube-system, observability) can access PR namespaces
- :lock: Database access is restricted to the same namespace

---

## :lock: Secret Management

### Sealed Secrets

The platform uses Bitnami Sealed Secrets for encrypting secrets in Git:

```bash
# Encrypt a secret
kubeseal --controller-name=sealed-secrets \
  --controller-namespace=kube-system \
  --format yaml < secret.yaml > sealed-secret.yaml
```

### Auto-Generated Credentials

Database operators (CloudNativePG, MongoDB Community, MinIO) automatically generate secure credentials:

- Credentials stored in Kubernetes Secrets
- Secrets scoped to the PR namespace
- Automatic cleanup on namespace deletion

### Secrets Not Committed to Git

- `.gitignore` excludes all secret files
- Sealed Secrets allow encrypted secrets in Git
- CI/CD uses GitHub Secrets for deployment credentials

---

## :package: Container Security

### Security Context (Pod Level)

All workloads run with restricted pod security contexts:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1001
  runAsGroup: 1001
  fsGroup: 1001
```

### Security Context (Container Level)

Containers have additional restrictions:

```yaml
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true  # where possible
  capabilities:
    drop:
      - ALL
```

### Workload-Specific Settings

| Workload | UID | readOnlyRootFilesystem | Notes |
|----------|-----|------------------------|-------|
| Demo App | 1001 | true | NestJS + React |
| PostgreSQL | Operator-managed | Operator-managed | CloudNativePG |
| MongoDB | 999 | false | Needs data writes |
| MinIO | 1000 | false | Needs data writes |
| Redis | 999 | true | No persistent data |
| Cleanup Jobs | 1000 | true | Python scripts |

---

## :mag_right: Image Security

### CVE Scanning

All container images are scanned with Trivy before deployment:

- :white_check_mark: Scans run after Docker build in CI/CD
- :white_check_mark: Reports CRITICAL and HIGH severity vulnerabilities
- :white_check_mark: Ignores unfixed vulnerabilities (no available patches)
- :white_check_mark: Results uploaded to GitHub Security tab (SARIF format, public repos only)
- :memo: Findings are informational (don't block PR deployments)

### SBOM Generation

Software Bill of Materials (SBOM) generated for supply chain transparency:

- **Format:** SPDX JSON
- **Generated using:** Anchore's sbom-action
- **Uploaded as:** Workflow artifact (30-day retention)

### Image Pinning

All images use pinned versions for reproducibility:

| Image | Version | Notes |
|-------|---------|-------|
| bitnami/kubectl | 1.31.4 | ARM64 verified |
| python | 3.12-alpine | Scripts |
| node | 22-alpine | Demo app base |

---

## :bar_chart: Resource Isolation

### ResourceQuota

Each PR namespace has **dynamically calculated** resource limits based on enabled databases:

| Configuration | CPU Limit | Memory Limit | Storage |
|---------------|-----------|--------------|---------|
| App only | 300m | 512Mi | 1Gi |
| App + PostgreSQL | 800m | 1Gi | 3Gi |
| App + PostgreSQL + Redis | 1000m | 1.1Gi | 3Gi |
| All databases enabled | 2100m | 2.4Gi | 9Gi |

The quota is calculated at namespace creation based on the `databases` section in `k8s-ee.yaml`.

**Example quota (with PostgreSQL + MongoDB enabled):**

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: pr-quota
spec:
  hard:
    requests.cpu: "600m"
    requests.memory: 768Mi
    limits.cpu: "1300m"
    limits.memory: 1536Mi
    persistentvolumeclaims: "3"
    requests.storage: 5Gi
```

### LimitRange

Default limits for pods without explicit resource requests:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: pr-limits
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 50m
        memory: 64Mi
      default:
        cpu: 200m
        memory: 256Mi
```

---

## :shield: Platform Components Security

| Component | Security Measures |
|-----------|-------------------|
| Reusable Workflow | Organization allowlist, CODEOWNERS protection |
| GitHub Actions Runners | Ephemeral pods, isolated namespace, limited RBAC |
| Traefik Ingress | TLS termination, rate limiting, security headers |
| Prometheus/Loki | Read-only access to PR namespaces |
| Cleanup Jobs | Minimal RBAC, non-root, read-only filesystem |

---

## :closed_lock_with_key: RBAC

### Cleanup Job Service Account

The cleanup job uses a dedicated service account with minimal permissions:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cleanup-job-role
rules:
  - apiGroups: [""]
    resources: ["namespaces"]
    verbs: ["get", "list", "delete", "patch"]
  - apiGroups: [""]
    resources: ["persistentvolumeclaims"]
    verbs: ["get", "list", "patch"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```

### GitHub Actions Runner

Runners have cluster-admin access within their assigned namespace only.

---

## :busts_in_silhouette: For Platform Administrators

### Adding an Organization

1. Edit `.github/config/allowed-orgs.json`
2. Add the organization name to the `organizations` array
3. Commit and push to main
4. The change takes effect immediately for new workflow runs

```json
{
  "organizations": [
    "genesluna",
    "koder-cat",
    "new-org"
  ]
}
```

### Audit Trail

All changes to the allowlist are tracked via git history:

```bash
# View allowlist history
git log --oneline .github/config/allowed-orgs.json

# See who added which org
git blame .github/config/allowed-orgs.json
```

### Requesting Access

To add your organization to the allowlist:

1. Open an issue at [k8s-ephemeral-environments](https://github.com/koder-cat/k8s-ephemeral-environments/issues)
2. Provide your organization name
3. Briefly describe your use case
4. A maintainer will review and merge the addition

---

## :clipboard: Security Checklist for New Projects

- [ ] Verify organization is in allowlist (`.github/config/allowed-orgs.json`)
- [ ] Use pinned image tags (never `:latest`)
- [ ] Set resource requests and limits
- [ ] Configure security context (runAsNonRoot)
- [ ] Drop all capabilities
- [ ] Use readOnlyRootFilesystem where possible
- [ ] Store secrets in Sealed Secrets
- [ ] Review NetworkPolicy compatibility

---

## :fire: Incident Response

### Compromised Container

1. Delete the PR environment: `kubectl delete ns <namespace>`
2. Revoke any exposed secrets
3. Review audit logs in Loki
4. Check for lateral movement attempts in other namespaces

### Orphaned Resources

The cleanup CronJob runs every 6 hours to remove:
- Namespaces for closed PRs
- Expired preserve labels

**Manual cleanup:** `kubectl delete ns <namespace>`

---

## :link: Related Pages

- [[Database Setup]] - Enable and configure databases
- [[Service Development]] - Best practices for database-dependent services
- [[Configuration Reference]] - Complete k8s-ee.yaml schema
- [[Troubleshooting]] - Common issues and solutions
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) - External reference
- [Sealed Secrets](https://sealed-secrets.netlify.app/) - External reference
