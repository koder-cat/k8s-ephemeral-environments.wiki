# Grafana Dashboards

This runbook covers operational procedures for managing Grafana dashboards.

---

## Quick Reference

```bash
# Deploy dashboard changes (DO NOT restart Grafana)
scp k8s/observability/dashboards/*.json ubuntu@168.138.151.63:/tmp/dashboards/
ssh ubuntu@168.138.151.63 "kubectl create configmap grafana-dashboards-ephemeral \
  --from-file=/tmp/dashboards/ \
  -n observability --dry-run=client -o yaml | \
kubectl label --local -f - grafana_dashboard=1 -o yaml | \
kubectl apply -f -"

# Verify dashboards loaded (wait ~30 seconds)
ssh ubuntu@168.138.151.63 "kubectl exec \$(kubectl get pod -n observability -l app.kubernetes.io/name=grafana -o name | head -1) \
  -n observability -c grafana -- ls /tmp/dashboards/"
```

---

## Key Principle: Never Restart Grafana

> **Warning:** DO NOT run `kubectl rollout restart` - it can cause provisioning race conditions where Grafana crashes with "data source not found" errors.

The Grafana sidecar (`grafana-sc-dashboard`) watches ConfigMaps and **automatically reloads dashboards every 30 seconds**.

---

## Step-by-Step: Update Dashboards

### 1. Edit Dashboard JSON Files Locally

```bash
# Edit files in k8s/observability/dashboards/
code k8s/observability/dashboards/my-dashboard.json
```

### 2. Copy Files to VPS

```bash
# Create temp directory on VPS
ssh ubuntu@168.138.151.63 "mkdir -p /tmp/dashboards"

# Copy all dashboard JSON files
scp k8s/observability/dashboards/*.json ubuntu@168.138.151.63:/tmp/dashboards/
```

### 3. Update ConfigMap

```bash
ssh ubuntu@168.138.151.63 "kubectl create configmap grafana-dashboards-ephemeral \
  --from-file=/tmp/dashboards/ \
  -n observability --dry-run=client -o yaml | \
kubectl label --local -f - grafana_dashboard=1 -o yaml | \
kubectl apply -f -"
```

Output should show: `configmap/grafana-dashboards-ephemeral configured`

> **Note:** If you get "Too long: may not be more than 262144 bytes" error, the ConfigMap is too large for `kubectl apply` annotations. Use delete and create instead:
> ```bash
> ssh ubuntu@168.138.151.63 "kubectl delete configmap grafana-dashboards-ephemeral -n observability && \
> kubectl create configmap grafana-dashboards-ephemeral --from-file=/tmp/dashboards/ -n observability && \
> kubectl label configmap grafana-dashboards-ephemeral grafana_dashboard=1 -n observability"
> ```

### 4. Wait for Sidecar to Reload

The sidecar automatically detects ConfigMap changes. **No restart needed.** Wait ~30 seconds.

### 5. Verify Dashboards Loaded

```bash
# Check files in sidecar directory
ssh ubuntu@168.138.151.63 "kubectl exec \$(kubectl get pod -n observability -l app.kubernetes.io/name=grafana -o name | head -1) \
  -n observability -c grafana -- ls /tmp/dashboards/"
```

### 6. Test in Browser

Open https://grafana.k8s-ee.genesluna.dev and verify dashboards work correctly.

---

## Adding a New Dashboard

### Option A: Export from Grafana UI

| Step | Action |
|------|--------|
| 1 | Create dashboard in Grafana |
| 2 | Dashboard Settings > JSON Model > Copy |
| 3 | Save to `k8s/observability/dashboards/<name>.json` |

### Option B: Create JSON Manually

Use existing dashboards as templates.

### Required JSON Fields

```json
{
  "uid": "unique-dashboard-id",
  "title": "Dashboard Title",
  "tags": ["k8s-ee"],
  "templating": {
    "list": [
      {
        "name": "namespace",
        "query": "label_values(kube_namespace_status_phase{namespace=~\".*-pr-.*\", phase=\"Active\"}, namespace)"
      }
    ]
  }
}
```

### Namespace Variable Best Practices

> **Note:** Always use `kube_namespace_status_phase` for namespace dropdown variables, not application-specific metrics.

| Approach | Query | Reliability |
|----------|-------|-------------|
| Recommended | `label_values(kube_namespace_status_phase{namespace=~".*-pr-.*", phase="Active"}, namespace)` | Works immediately when namespace exists |
| Avoid | `label_values(http_requests_total{namespace=~".*-pr-.*"}, namespace)` | Fails until app receives traffic |

**Why?** Application metrics only exist after the app receives traffic. The `kube_namespace_status_phase` metric is available as soon as the namespace is created.

### Datasource UIDs

All panels must use correct datasource references:

| Datasource | UID Pattern | Type |
|------------|-------------|------|
| Prometheus | `prometheus` (hardcoded) | `prometheus` |
| Loki | `${DS_LOKI}` (variable) | `loki` |
| Alertmanager | `alertmanager` (hardcoded) | `alertmanager` |

**Prometheus example** (hardcoded UID):

```json
{
  "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
  }
}
```

**Loki example** (MUST use variable):

```json
{
  "datasource": {
    "type": "loki",
    "uid": "${DS_LOKI}"
  }
}
```

> **Warning:** Loki panels MUST use `${DS_LOKI}` variable, NOT hardcoded `"uid": "loki"`. Hardcoded UIDs will cause "No data" errors.

### Loki Datasource Variable

Any dashboard with Loki log panels must include this variable in the `templating.list` array:

```json
{
  "templating": {
    "list": [
      {
        "current": {},
        "hide": 2,
        "includeAll": false,
        "multi": false,
        "name": "DS_LOKI",
        "options": [],
        "query": "loki",
        "refresh": 1,
        "regex": "",
        "skipUrlSync": false,
        "type": "datasource"
      }
    ]
  }
}
```

| Field | Value | Purpose |
|-------|-------|---------|
| `hide` | `2` | Hides variable from UI |
| `query` | `"loki"` | Finds datasources of type loki |
| `type` | `"datasource"` | Makes it a datasource selector |

---

## Troubleshooting

### Grafana Timeout Errors After Reboot

**Symptoms:**
- Grafana UI is slow or unresponsive after server reboot
- Grafana logs show `Handler timeout` or `context deadline exceeded`
- Error: `Failed getting data source" err="context canceled" uid=prometheus`
- Dashboards show "No data" or fail to load

**Root Cause:**
After a server reboot, all services start simultaneously. If Grafana started before Prometheus or Loki were ready, it would experience timeout errors trying to connect to its datasources.

**Current Solution:**
Grafana is now configured with init containers that wait for dependencies:

```
wait-for-prometheus → wait-for-loki → grafana starts
```

**Monitoring Startup:**

```bash
# Check Grafana pod status (look for Init:0/2 or Init:1/2)
kubectl get pods -n observability -l app.kubernetes.io/name=grafana

# Check init container logs
kubectl logs -n observability -l app.kubernetes.io/name=grafana -c wait-for-prometheus
kubectl logs -n observability -l app.kubernetes.io/name=grafana -c wait-for-loki
```

**If Issues Persist:**

| Symptom | Solution |
|---------|----------|
| Init container stuck on Prometheus | Check: `kubectl get pods -n observability -l app.kubernetes.io/name=prometheus` |
| Init container stuck on Loki | Check: `kubectl get pods -n observability -l app.kubernetes.io/name=loki` |
| Grafana in CrashLoopBackOff | Check logs: `kubectl logs -n observability -l app.kubernetes.io/name=grafana -c grafana` |
| Persistent timeout after startup | Restart: `kubectl rollout restart deployment prometheus-grafana -n observability` |

---

### Dashboard Changes Not Appearing

| Step | Action |
|------|--------|
| 1 | Wait 30 seconds - sidecar polls periodically |
| 2 | Hard refresh browser - Ctrl+Shift+R |
| 3 | Check sidecar logs |

```bash
ssh ubuntu@168.138.151.63 "kubectl logs -n observability -l app.kubernetes.io/name=grafana -c grafana-sc-dashboard --tail=20"
```

---

### Grafana Pod Crashing After Restart

**Symptoms:**
- Pod in CrashLoopBackOff
- Logs show "Datasource provisioning error: data source not found"

**Cause:** Race condition - Grafana starts before sidecar writes datasource files

**Current Prevention:** The datasource sidecar runs as an **init container** (`initDatasources: true`) with `watchMethod: LIST`, so it writes datasource files and exits before Grafana starts. The `skipReload: true` setting avoids 401 errors since basic auth is disabled (GitHub OAuth only). Prometheus and Alertmanager are auto-provisioned by the chart; Loki is added via `additionalDataSources`.

**If it still occurs:**

```bash
# Check Grafana logs for provisioning errors
ssh ubuntu@168.138.151.63 "kubectl logs -n observability -l app.kubernetes.io/name=grafana -c grafana --tail=50"

# Verify datasource ConfigMap exists
ssh ubuntu@168.138.151.63 "kubectl get configmap -n observability | grep grafana"

# Rollback to previous working version
ssh ubuntu@168.138.151.63 "kubectl rollout undo deployment prometheus-grafana -n observability"

# Wait for pod to stabilize
ssh ubuntu@168.138.151.63 "kubectl get pods -n observability -l app.kubernetes.io/name=grafana -w"
```

---

### Datasource Provisioning Error After Enabling Sidecar on Existing Cluster

**Symptoms:**
- Pod in CrashLoopBackOff after enabling `initDatasources: true` on a cluster that previously had manually-created datasources

**Cause:** The SQLite database (on the Grafana PVC) contains datasources with different UIDs than the provisioned ones. The provisioning system fails to reconcile them.

**Fix:**

| Step | Action |
|------|--------|
| 1 | Rollback: `kubectl rollout undo deployment prometheus-grafana -n observability` |
| 2 | Scale down: `kubectl scale deployment prometheus-grafana -n observability --replicas=0` |
| 3 | Delete PVC: `kubectl delete pvc prometheus-grafana -n observability` |
| 4 | Re-upgrade: `helm upgrade prometheus prometheus-community/kube-prometheus-stack -n observability -f values.yaml` |

The new pod will start with a fresh DB and the init container will provision datasources correctly.

> **Note:** This is a one-time migration step. Deleting the PVC also removes any manually-created dashboards or org settings. Dashboards provisioned via ConfigMaps are not affected.

---

### ConfigMap Not Updating

```bash
# Verify ConfigMap exists with correct label
ssh ubuntu@168.138.151.63 "kubectl get configmap grafana-dashboards-ephemeral -n observability --show-labels"

# Label must include: grafana_dashboard=1
```

---

### Empty Namespace Dropdown

**Symptoms:**
- PR namespace variable returns no results

**Investigation:**

```bash
# Test the metric query
ssh ubuntu@168.138.151.63 "kubectl exec prometheus-prometheus-prometheus-0 -n observability -c prometheus -- \
  wget -q -O - 'http://localhost:9090/api/v1/query?query=kube_namespace_status_phase{namespace=~\".*-pr-.*\"}'"
```

If empty, no PR environments exist. Create a PR to generate one.

---

### PR Developer Insights — Required App Metrics

The "PR Developer Insights" dashboard has panels that require **app-side metrics instrumentation**. If your app has `metrics.enabled: true` but doesn't expose the expected metrics, panels will show "No data", "DOWN", or "NO".

#### Panel-to-Metric Mapping

| Dashboard Panel | PromQL Metric | Requires App Instrumentation? |
|----------------|---------------|-------------------------------|
| App Status | `up` | No — auto-provided when `/metrics` responds |
| Request Rate | `http_requests_total` | **Yes** — Counter with `method`, `route`, `status_code` |
| Error Rate | `http_requests_total{status_code=~"5.."}` | **Yes** — same counter |
| P95 Latency | `http_request_duration_seconds_bucket` | **Yes** — Histogram |
| 5xx by Endpoint | `http_requests_total{status_code=~"5.."}` by `route` | **Yes** — same counter |
| P95 by Endpoint | `http_request_duration_seconds_bucket` by `route` | **Yes** — same histogram |
| Requests by Status | `http_requests_total` by `status_code` | **Yes** — same counter |
| Slowest Endpoints | `http_request_duration_seconds_bucket` by `route` | **Yes** — same histogram |
| DB Connected | `db_pool_connections_total` | **Yes** — Gauge |
| Connection Pool | `db_pool_connections_total`, `_idle`, `_waiting` | **Yes** — 3 Gauges |
| Query Duration | `db_query_duration_seconds_bucket` by `operation` | **Yes** — Histogram |
| Failed Queries | `db_query_duration_seconds_count{success="false"}` | **Yes** — same histogram |
| Pods Running | `kube_pod_status_phase` | No — auto-provided by kube-state-metrics |
| Error Logs | Loki query | No — auto-provided by Promtail |

#### Troubleshooting: Dashboard Shows DOWN/NO

If the dashboard shows **App Status = DOWN** or **DB Connected = NO**:

1. Your app likely doesn't expose a `/metrics` endpoint or doesn't expose the expected metrics
2. Check if Prometheus can scrape your app:
   ```bash
   kubectl exec prometheus-prometheus-prometheus-0 -n observability -c prometheus -- \
     wget -qO- 'http://localhost:9090/api/v1/query?query=up{namespace="YOUR-NAMESPACE"}'
   ```
3. If `up` returns `0` or empty, the `/metrics` endpoint is unreachable
4. See the [Metrics Instrumentation Guide](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/docs/guides/k8s-ee-config-reference.md#metrics-instrumentation-guide) for required metric names and example code

---

### No Data in Panels

| Check | Action |
|-------|--------|
| 1 | Verify namespace is selected |
| 2 | Check metrics exist |

```bash
ssh ubuntu@168.138.151.63 "kubectl exec prometheus-prometheus-prometheus-0 -n observability -c prometheus -- \
  wget -q -O - 'http://localhost:9090/api/v1/query?query=kube_pod_status_phase{namespace=\"k8s-ee-pr-XX\"}'"
```

---

### App Metrics Missing Namespace Label

**Symptoms:**
- App metrics like `http_requests_total` don't have a `namespace` label

**Cause:** ServiceMonitor is missing namespace relabeling configuration.

**Fix:** The ServiceMonitor should include relabeling:

```yaml
relabelings:
  - sourceLabels: [__meta_kubernetes_namespace]
    targetLabel: namespace
```

This is configured automatically in the k8s-ee-app and demo-app Helm charts.

---

### Log Panels Showing No Data

**Symptoms:**
- Logs panels (type: logs) show "No data"
- Explore works fine

**Cause:** Dashboard uses hardcoded `"uid": "loki"` instead of the `${DS_LOKI}` variable.

**Fix:**

| Step | Action |
|------|--------|
| 1 | Add `DS_LOKI` variable to dashboard's `templating.list` |
| 2 | Change all Loki panel datasource references |
| 3 | Update both panel-level AND target-level datasource references |
| 4 | Redeploy the dashboard ConfigMap |

Change from:

```json
"datasource": { "type": "loki", "uid": "loki" }
```

To:

```json
"datasource": { "type": "loki", "uid": "${DS_LOKI}" }
```

---

### Loki Metrics Panels Showing No Data

**Symptoms:**
- Panels showing Loki metrics (Active Streams, Ingestion Rate) display "No data"

**Cause:** Loki ServiceMonitor not enabled - Prometheus isn't scraping Loki metrics.

**Fix:**

```yaml
# k8s/observability/loki/values.yaml
monitoring:
  serviceMonitor:
    enabled: true
    labels:
      release: prometheus
```

```bash
# Upgrade Loki
helm upgrade loki grafana/loki -n observability -f k8s/observability/loki/values.yaml

# Verify ServiceMonitor exists
kubectl get servicemonitor -n observability | grep loki
```

---

## Dashboard Layout Best Practices

### Panel Sizing

| Panel Type | Height (h) | Width (w) |
|------------|------------|-----------|
| Stat | 4 | 3-6 |
| Gauge | 4-5 | 4-6 |
| Time Series | 7 | 8 or 12 |
| Bar Chart | 7 | 8 |
| Pie/Donut | 7 | 8 |
| Table | 8 | 24 |
| Logs | 10 | 24 |

### Visual Settings

```json
{
  "fieldConfig": {
    "defaults": {
      "custom": {
        "lineWidth": 2,
        "fillOpacity": 20,
        "gradientMode": "opacity",
        "lineInterpolation": "smooth"
      }
    }
  },
  "options": {
    "tooltip": {
      "mode": "multi"
    }
  }
}
```

### Color Overrides by Status

```json
{
  "overrides": [
    {
      "matcher": { "id": "byName", "options": "Running" },
      "properties": [{ "id": "color", "value": { "fixedColor": "green" }}]
    },
    {
      "matcher": { "id": "byName", "options": "Pending" },
      "properties": [{ "id": "color", "value": { "fixedColor": "yellow" }}]
    },
    {
      "matcher": { "id": "byName", "options": "Failed" },
      "properties": [{ "id": "color", "value": { "fixedColor": "red" }}]
    }
  ]
}
```

---

## How It Works

```
Dashboard Reload Flow
=====================

1. Update ConfigMap (grafana-dashboards-ephemeral)
                    |
                    v
2. Sidecar detects change (polls every 30s)
                    |
                    v
3. Sidecar writes JSON to /tmp/dashboards/
                    |
                    v
4. Grafana provisioner reads directory
                    |
                    v
5. Dashboard appears in Grafana UI
```

**Components:**

| Component | Purpose |
|-----------|---------|
| grafana-sc-dashboard | Sidecar that watches ConfigMaps with `grafana_dashboard=1` label |
| Grafana provisioner | Reads dashboard JSON from `/tmp/dashboards/` |
| ConfigMap | Stores dashboard JSON files with required label |

---

## Related Pages

- [[Operations]]
- [[VPS Access]]
- [[K3s Operations]]
