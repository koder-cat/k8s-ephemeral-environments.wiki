# :wrench: Troubleshooting

Welcome to the troubleshooting section! This guide helps you quickly diagnose and resolve common issues with PR environments.

## Quick Navigation

| Issue Type | Go To |
|------------|-------|
| **Not sure what's wrong?** | [[Quick-Diagnosis]] |
| Namespace not created, quota exceeded | [[Namespace-Issues]] |
| Pod crashes, image pull errors, OOM | [[Deployment-Failures]] |
| MongoDB, PostgreSQL, Redis, MinIO, MariaDB | [[Database-Issues]] |
| Traffic blocked, ingress not working | [[Network-Issues]] |
| Grafana slow/timeouts after reboot | [[Grafana-Dashboards#grafana-timeout-errors-after-reboot]] |
| kubectl commands reference | [[Useful-Commands]] |

---

## :dart: Start Here: Decision Tree

Use this quick decision tree to identify your problem category:

```
Is your organization authorized?
├── No  → See "Authorization Issues" below
└── Yes → Is the namespace created?
    ├── No  → [[Namespace-Issues]]
    └── Yes → Are pods running?
        ├── No  → [[Deployment-Failures]]
        └── Yes → Is the app accessible via URL?
            ├── No  → [[Network-Issues]]
            └── Yes → Is the database working?
                ├── No  → [[Database-Issues]]
                └── Yes → Check health probes or metrics
```

> :bulb: **Tip:** For a more detailed visual flowchart with step-by-step commands, see [[Quick-Diagnosis]].

---

## :lock: Authorization Issues

### Organization Not Authorized

**Symptoms:**
- Workflow fails with "Organization 'myorg' is not authorized"
- GitHub Actions shows error in validate-config job
- No namespace is created

**Error Message:**
```
============================================================
ERROR: Organization 'myorg' is not authorized
============================================================

Repository 'myorg/some-repo' attempted to use k8s-ephemeral-environments
but the organization is not in the allowed list.
```

**Resolution:**

1. Check if your organization is in the [allowed list](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/.github/config/allowed-orgs.json)
2. If not, [open an issue](https://github.com/koder-cat/k8s-ephemeral-environments/issues) to request access
3. Once approved, a maintainer will add your organization
4. Changes take effect immediately for new workflow runs

> :book: **Related:** See [[Security-and-Access-Control]] for detailed access control documentation.

---

## :zap: Common Quick Fixes

### The 80% Solution

Most issues can be resolved with these steps:

| Symptom | Quick Fix |
|---------|-----------|
| Namespace stuck/corrupted | Close and reopen the PR |
| Pod won't start | Check `kubectl logs` and `kubectl describe pod` |
| Quota exceeded | Close and reopen PR (auto-calculates correct quota) |
| Database not connecting | Check init container logs first |
| Image pull error (GHCR) | Verify GHCR package is public |
| Image pull error (ECR) | Check OIDC role configuration and IAM permissions |
| Missing env vars | Check ConfigMap: `kubectl get cm {ns}-app-config -n {ns} -o yaml` |
| CORS errors | Add `process.env.PREVIEW_URL` to your app's CORS allowlist |
| `mkdir` permission denied | Pre-create directories in Dockerfile before `USER node` |

### One-Liner Health Check

```bash
NS=k8s-ee-pr-{number} && kubectl get ns $NS && kubectl get pods -n $NS && kubectl get events -n $NS --sort-by='.lastTimestamp' | tail -5
```

---

## :books: Troubleshooting Pages

### [[Quick-Diagnosis]]
Visual flowchart with step-by-step diagnosis commands. Start here if you're not sure what's wrong.

### [[Namespace-Issues]]
- Namespace not created
- ResourceQuota exceeded
- Quota exceeded during rolling updates
- Orphaned namespaces

### [[Deployment-Failures]]
- Pod CrashLoopBackOff
- ImagePullBackOff
- Init container stuck
- OOMKilled containers
- Helm chart issues

### [[Database-Issues]]
- PostgreSQL connection issues
- MongoDB authorization errors
- Redis connection problems
- MinIO storage issues
- MariaDB configuration
- Bootstrap SQL not applied
- Migration failures

### [[Network-Issues]]
- NetworkPolicy blocking traffic
- Ingress not working
- Health check failures
- TLS certificate errors

### [[Useful-Commands]]
- kubectl debugging reference
- Quick health check scripts
- Database connection commands
- Log inspection commands

---

## :link: Related Documentation

- [[Home]] - Wiki home page
- [[Architecture]] - System architecture overview
- [[Configuration-Reference]] - k8s-ee.yaml configuration
- [[Developer-Onboarding]] - New developer guide

---

## :sos: Still Stuck?

If you can't resolve the issue:

1. Check the [GitHub Actions logs](https://github.com/koder-cat/k8s-ephemeral-environments/actions) for detailed error messages
2. Search existing [GitHub issues](https://github.com/koder-cat/k8s-ephemeral-environments/issues)
3. Open a new issue with:
   - PR number and namespace name
   - Error messages (from logs and events)
   - Steps to reproduce
   - Output of the quick health check command above
