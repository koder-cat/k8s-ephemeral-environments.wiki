# EKS Migration Guide

This guide documents cluster-specific configurations and considerations for migrating from the current k3s VPS deployment (Phase 1) to Amazon EKS (Phase 2).

## Current Architecture (Phase 1)

| Component | Value |
|-----------|-------|
| **Cluster** | k3s on single VPS (Oracle Cloud, ARM64) |
| **Node** | Ubuntu 24.04 on ARM64 (Ampere A1) |
| **API Server** | Host network at `10.0.0.39:6443` |
| **Pod CIDR** | `10.42.0.0/16` |
| **Service CIDR** | `10.43.0.0/16` |
| **Ingress** | Traefik (bundled with k3s) |

## Target Architecture (Phase 2)

| Component | Value |
|-----------|-------|
| **Cluster** | Amazon EKS (managed control plane) |
| **Nodes** | EC2 node groups (Graviton for ARM64 or x86) |
| **API Server** | EKS-managed endpoint |
| **Ingress** | AWS Load Balancer Controller or Traefik |
| **Storage** | EBS (gp3) |

## Cluster-Specific Configurations

### NetworkPolicy: Kubernetes API Access

The ephemeral environment NetworkPolicy requires access to the Kubernetes API server for CloudNativePG job status reporting.

**Current Configuration (k3s)**:

```yaml
# K8S_API_IP environment variable set in GitHub workflow
- to:
    - ipBlock:
        cidr: ${K8S_API_IP}/32
  ports:
    - protocol: TCP
      port: 6443
```

**Environment Variable** (set in `.github/workflows/pr-environment.yml`):

```yaml
env:
  K8S_API_IP: "10.0.0.39"  # k3s API server on VPS host network
```

#### EKS Migration Notes

For EKS, the API server endpoint differs based on your configuration:

| Option | Description | Consideration |
|--------|-------------|---------------|
| Public Endpoint | Use EKS API server public IP | Changes on cluster updates |
| Private Endpoint | Use VPC endpoint IP range | More stable, requires VPC connectivity |
| CIDR Range | Use broader CIDR instead of single IP | Recommended for flexibility |

**EKS Example**:

```yaml
env:
  # Option 1: EKS public endpoint (requires periodic updates)
  K8S_API_IP: "x.x.x.x"

  # Option 2: Use broader CIDR for VPC endpoints
  # Modify network-policy-allow-egress.yaml to use CIDR range
```

> **Tip**: Consider using the Kubernetes service IP (`kubernetes.default.svc`) which resolves to `10.100.0.1` on EKS (default service CIDR), though DNAT evaluation order issues may apply.

### PriorityClasses

**File**: `k8s/platform/priority-classes.yaml`

Currently defines two priority classes:

| Class | Value | Purpose |
|-------|-------|---------|
| `platform-critical` | 1000000 | Platform components |
| `default-app` | 100 | Ephemeral PR workloads |

> **Note**: The `system-` prefix is reserved by Kubernetes, so we use `platform-critical` instead.

**EKS Consideration**: EKS includes additional system priority classes. Verify values don't conflict with:

| System Class | Value |
|--------------|-------|
| `system-cluster-critical` | 2000000000 |
| `system-node-critical` | 2000001000 |

### Pod Disruption Budgets

**Current Status**: Not implemented for Phase 1 (single-node k3s).

**Phase 2 Requirement**: When migrating to multi-node EKS, add PDBs for:

- Observability stack (Prometheus, Grafana, Loki)
- Database operators (CloudNativePG, MongoDB, MinIO)
- Platform CronJobs (if converted to Deployments)

**Recommended PDB Configuration**:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: prometheus-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: prometheus
```

### Ingress Controller

| Phase | Controller | Notes |
|-------|------------|-------|
| Phase 1 | Traefik | Bundled with k3s |
| Phase 2 | AWS ALB Controller | Recommended for AWS integration |
| Phase 2 | Traefik (Helm) | Alternative for consistency |
| Phase 2 | NGINX | Another common option |

**Migration Steps**:

1. Update ingress annotations for chosen controller
2. Configure TLS certificate management (AWS ACM or cert-manager)
3. Update DNS to point to new load balancer

### Storage Classes

| Phase | Storage | Notes |
|-------|---------|-------|
| Phase 1 | k3s local-path provisioner | Simple, uses VPS NVMe |
| Phase 2 | `gp3` (EBS) | Recommended for EKS |
| Phase 2 | `gp2` (EBS) | Legacy, still supported |
| Phase 2 | `io1`/`io2` (EBS) | High IOPS requirements |

**Migration Steps**:

1. Update StorageClass references in Helm values
2. Plan PVC migration strategy (backup/restore)

### Container Architecture

**Current**: ARM64 (`linux/arm64`) on Oracle Cloud Ampere A1

**EKS Options**:

| Option | Instance Type | Notes |
|--------|---------------|-------|
| ARM64 | Graviton (`m7g`, `c7g`, `r7g`) | Cost-effective, maintains compatibility |
| AMD64 | x86 (`m7i`, `c7i`, `r7i`) | Requires image rebuilds |
| Mixed | Both architectures | Use node selectors |

**Migration Steps**:

1. Choose target architecture
2. Update GitHub Actions workflow to build for target architecture
3. For ARM64: Use Graviton instances, images remain compatible
4. For AMD64: Rebuild all images, update multi-arch builds

### GitHub Actions Runners

**Current**: Self-hosted runners on k3s using Actions Runner Controller (ARC)

**EKS Options**:

| Option | Description | Pros/Cons |
|--------|-------------|-----------|
| Self-hosted on EKS | Continue with ARC | Consistent experience |
| GitHub-hosted | Use `ubuntu-latest` with VPN | Simpler, less control |
| AWS CodeBuild | In-VPC execution | AWS-native integration |

## Environment Variables Summary

| Variable | Phase 1 (k3s) | Phase 2 (EKS) |
|----------|---------------|---------------|
| `K8S_API_IP` | `10.0.0.39` | EKS API endpoint IP |
| `PREVIEW_DOMAIN` | `k8s-ee.genesluna.dev` | TBD |
| `PROJECT_ID` | `k8s-ee` | `k8s-ee` (unchanged) |

## Migration Checklist

### Infrastructure Setup

- [ ] Provision EKS cluster with appropriate node groups
- [ ] Configure VPC networking and security groups
- [ ] Set up IAM roles for service accounts (IRSA)
- [ ] Configure EKS add-ons (CoreDNS, kube-proxy, vpc-cni)

### Platform Components

- [ ] Install required operators (CNPG, MongoDB, MinIO)
- [ ] Deploy Sealed Secrets controller
- [ ] Configure ingress controller and TLS
- [ ] Set up observability stack (Prometheus, Loki, Grafana)

### Configuration Updates

- [ ] Update `K8S_API_IP` environment variable in workflow
- [ ] Update storage class references
- [ ] Modify NetworkPolicy for EKS API endpoint
- [ ] Add Pod Disruption Budgets

### DNS and Networking

- [ ] Migrate DNS records to new load balancer
- [ ] Configure Route 53 hosted zone (if using AWS DNS)
- [ ] Update wildcard certificate

### GitHub Actions

- [ ] Configure GitHub Actions runner access
- [ ] Update kubeconfig secrets in GitHub
- [ ] Test workflow end-to-end

### Validation

- [ ] Test ephemeral environment lifecycle
- [ ] Verify database provisioning
- [ ] Test network isolation between namespaces
- [ ] Update monitoring and alerting thresholds
- [ ] Run load test with multiple concurrent PRs

## Phase 2 Feature Additions

Beyond migration, Phase 2 may include:

| Feature | Description |
|---------|-------------|
| RDS per PR | Crossplane or AWS Controllers for managed databases |
| EFS storage | Shared storage with `reclaimPolicy=Delete` |
| OPA/Gatekeeper | Advanced policy enforcement |
| Kubecost | Cost tracking and showback |
| Multi-tenancy | Support for multiple teams/systems |

## References

- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
- [CloudNativePG on EKS](https://cloudnative-pg.io/documentation/current/installation_upgrade/)
- [Traefik on EKS](https://doc.traefik.io/traefik/providers/kubernetes-ingress/)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)

---

## Related Pages

- [[Architecture]] - Architecture overview
- [[System-Overview]] - Current system architecture details
- [[Configuration-Reference]] - k8s-ee.yaml configuration schema
- [[Security-and-Access-Control]] - Security considerations for migration
