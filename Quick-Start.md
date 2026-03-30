# Quick Start

Add ephemeral PR environments to your repository in **3 simple steps**.

> :warning: **Before You Begin:** Ensure your organization meets the [[Prerequisites]]. If you're unsure, check with your org admin or the platform team.

---

## :wrench: Fork / Multi-Cluster Setup

If you're running your own k8s-ee cluster (not the upstream koder-cat instance), set these 3 **repository variables** on the fork — no file changes needed:

| Variable | Default (koder-cat) | Description |
|----------|---------------------|-------------|
| `ARCHITECTURE` | `arm64` | Target architecture for tool/image builds (`arm64` or `amd64`) |
| `DOMAIN` | `k8s-ee.genesluna.dev` | Base domain for preview URLs |
| `ORG_NAME` | `koder-cat` | GitHub organization name |

Set them at **Settings → Secrets and variables → Actions → Variables → New repository variable**.

For ECR registry support (private repos), additional configuration is passed as workflow inputs — see [ECR Registry Setup](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/docs/guides/onboarding-new-repo.md#ecr-registry-setup-private-repos).

---

## :one: Step 1: Create Configuration File

Create a `k8s-ee.yaml` file in your repository root:

```yaml
# k8s-ee.yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/koder-cat/k8s-ephemeral-environments/main/.github/actions/validate-config/schema.json

projectId: myapp

app:
  port: 3000        # Your application's port
  healthPath: /health   # Health check endpoint

# Enable databases as needed
databases:
  postgresql: true    # Connection details injected as DATABASE_URL
```

> :bulb: **Tip:** Add the `yaml-language-server` comment to get IDE autocompletion and validation in VS Code!

### Configuration Options

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `projectId` | Yes | - | Unique ID (max 20 chars, lowercase + hyphens) |
| `app.port` | No | `3000` | Container port your app listens on |
| `app.healthPath` | No | `/health` | Kubernetes probe endpoint |
| `databases.*` | No | `false` | Enable PostgreSQL, MongoDB, Redis, MinIO, or MariaDB |

See [[Configuration-Reference]] for all available options.

---

## :two: Step 2: Add Workflow File

Create `.github/workflows/pr-environment.yml`:

```yaml
name: PR Environment

on:
  issue_comment:
    types: [created]
  pull_request:
    types: [opened, reopened, synchronize, closed]

concurrency:
  group: pr-env-${{ github.event.pull_request.number || github.event.issue.number }}
  cancel-in-progress: false

permissions:
  contents: read
  packages: write
  pull-requests: write
  security-events: write
  id-token: write    # Required by the reusable workflow for AWS OIDC authentication

jobs:
  pr-environment:
    if: |
      github.event_name == 'pull_request' ||
      (github.event_name == 'issue_comment' &&
       github.event.issue.pull_request &&
       (startsWith(github.event.comment.body, '/deploy-preview') ||
        startsWith(github.event.comment.body, '/destroy-preview')))
    uses: koder-cat/k8s-ephemeral-environments/.github/workflows/pr-environment-reusable.yml@main
    with:
      pr-number: ${{ github.event.pull_request.number || 0 }}
      pr-action: ${{ github.event.action || '' }}
      head-sha: ${{ github.event.pull_request.head.sha || '' }}
      head-ref: ${{ github.head_ref || '' }}
      repository: ${{ github.repository }}
      comment-body: ${{ github.event.comment.body || '' }}
      comment-id: ${{ github.event.comment.id || 0 }}
      issue-number: ${{ github.event.issue.number || 0 }}
    secrets: inherit
```

> :memo: **Note:** The `secrets: inherit` line is required to pass the `GITHUB_TOKEN` for image building and PR comments.

> :bulb: **On-demand mode:** This template already supports on-demand mode. To create environments only when needed (instead of for every PR), just add `trigger: on-demand` to your `k8s-ee.yaml`. See [[On-Demand Environments]] for details.

### Optional Workflow Inputs

Customize the workflow with additional parameters:

```yaml
with:
  # Required inputs (already in the template above)
  pr-number: ${{ github.event.pull_request.number || 0 }}
  pr-action: ${{ github.event.action || '' }}
  head-sha: ${{ github.event.pull_request.head.sha || '' }}
  head-ref: ${{ github.head_ref || '' }}
  repository: ${{ github.repository }}
  comment-body: ${{ github.event.comment.body || '' }}
  comment-id: ${{ github.event.comment.id || 0 }}
  issue-number: ${{ github.event.issue.number || 0 }}
  # Optional customization
  config-path: 'k8s-ee.yaml'              # Custom config location
  preview-domain: 'k8s-ee.genesluna.dev'  # Base domain for URLs
  chart-version: '1.1.0'                  # Pin chart version
  platforms: 'linux/amd64'               # Build platform (default: linux/arm64)
  architecture: 'amd64'                  # Tool download architecture (default: arm64)
  k8s-ee-repo: 'my-org/k8s-ee-fork'     # Use a fork of k8s-ee
  registry-type: 'ecr'                  # Use ECR instead of GHCR (default: 'ghcr')
  ecr-region: 'us-east-2'              # AWS region for ECR (required when registry-type is ecr)
  ecr-role-to-assume: 'arn:aws:iam::123456789012:role/github-actions-ecr'  # IAM role for OIDC (required for ECR)
```

| Input | Default | Description |
|-------|---------|-------------|
| `platforms` | `linux/arm64` | Target architecture for the Docker build. Change to `linux/amd64` if your cluster runs x86_64 nodes. |
| `architecture` | `arm64` | Target architecture for tool downloads (kubectl, Helm, Trivy). Must match `platforms`. |
| `k8s-ee-repo` | `koder-cat/k8s-ephemeral-environments` | Repository that provides the reusable actions and Helm charts. Override when running a fork of k8s-ee. |
| `registry-type` | `ghcr` | Container registry: `ghcr` (GitHub Container Registry) or `ecr` (AWS ECR). |
| `ecr-region` | _(none)_ | AWS region for ECR (required when `registry-type` is `ecr`). |
| `ecr-role-to-assume` | _(none)_ | AWS IAM role ARN for OIDC authentication (required when `registry-type` is `ecr`). |

> **Private images:** The deploy step automatically creates an `imagePullSecrets` entry so Kubernetes can pull from the configured registry (GHCR or ECR). No manual secret configuration is required — authentication uses OIDC role assumption.

> **ECR note:** When using `registry-type: ecr`, your caller workflow **must**: (1) include `id-token: write` in its `permissions:` block, and (2) pass `ecr-role-to-assume: ${{ vars.ECR_ROLE_TO_ASSUME || '' }}` in the `with:` block. The `ECR_ROLE_TO_ASSUME` repository variable must be set with the IAM role ARN. See the [ECR Registry Setup](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/docs/guides/onboarding-new-repo.md#ecr-registry-setup-private-repos) guide for a complete example and migration steps.

### Version Pinning

For production stability, pin to a specific version instead of `@main`:

```yaml
# Pin to a release tag (when available)
uses: koder-cat/k8s-ephemeral-environments/.github/workflows/pr-environment-reusable.yml@v1

# Pin to a specific commit SHA (available now)
uses: koder-cat/k8s-ephemeral-environments/.github/workflows/pr-environment-reusable.yml@79d3549
```

> **Note:** Pinning the workflow ref automatically pins the entire k8s-ee stack — the reusable workflow, all composite actions, and Helm chart defaults are all checked out at the same ref. No extra `with:` parameters are needed.

---

## :three: Step 3: Have a Dockerfile

Ensure your repository has a `Dockerfile` at the root (or configure a custom path in `k8s-ee.yaml`).

### Requirements

| Requirement | Description |
|-------------|-------------|
| **Architecture Support** | Base images must support the cluster architecture (default: `linux/arm64`, configurable via `ARCHITECTURE` variable) |
| **Health Endpoint** | Your app must respond with HTTP 200 at the configured `healthPath` (any response body accepted) |
| **Port Configuration** | Configure your app's port in `k8s-ee.yaml` (default: 3000) |
| **CORS** | If your app has a CORS allowlist, add `process.env.PREVIEW_URL` to it (see [[Configuration-Reference#platform-injected-environment-variables]]) |
| **File Permissions** | If your app creates directories at runtime, pre-create them in the Dockerfile before switching to a non-root user |

> :bulb: **Port Configuration:** The platform supports any port (1-65535). Configure `app.port` in your `k8s-ee.yaml` to match your application's listening port (default: 3000). Common ports: Node.js (3000), .NET/Go/Java (8080), Python (8000).

### Example Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

EXPOSE 3000
CMD ["node", "server.js"]
```

---

## :tada: Done!

That's it! Now when you open a Pull Request:

1. :package: Your application is built as a container image for the target architecture
2. :cloud: A new Kubernetes namespace is created: `{projectId}-pr-{number}`
3. :rocket: Your app and databases are deployed
4. :link: A preview URL is posted as a PR comment
5. :recycle: On PR close, everything is automatically cleaned up

### Example PR Comment

When your environment is ready, you'll see a comment like this:

```
## Preview Environment Ready!

Your PR environment is now available:

| Resource | URL |
|----------|-----|
| Application | https://myapp-pr-42.{DOMAIN} |
| Grafana Logs | https://grafana.{DOMAIN}/... |
```

---

## :mag: What's Next?

| Topic | Link |
|-------|------|
| Full configuration options | [[Configuration-Reference]] |
| Add more databases | [[Configuration-Reference#databases]] |
| Enable metrics scraping | [[Configuration-Reference#metrics]] |
| Troubleshooting | [Troubleshooting Guide](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/docs/guides/troubleshooting.md) |

---

## :rotating_light: Common Issues

### Config validation failed

- `projectId` must be lowercase alphanumeric with hyphens only
- `projectId` maximum 20 characters
- `healthPath` must start with `/`

### Image build failed

- Verify Dockerfile works locally: `docker build .`
- Check base image supports the target architecture
- Ensure all dependencies are included

### Image pull failed (403 Forbidden) — GHCR

Your org's package visibility setting may not be enabled. See [[Prerequisites#3-organization-package-settings]].

### Image pull failed — ECR

If using `registry-type: ecr` and image pulls fail:

1. Check OIDC role: Ensure `ECR_ROLE_TO_ASSUME` repository variable is set with the correct IAM role ARN
2. Check IAM permissions: The IAM role needs `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability`, `ecr:CreateRepository`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, `ecr:PutLifecyclePolicy`
3. Check region: Ensure `ecr-region` in the workflow matches the region where the ECR repository should exist

### PR comment not appearing

- Verify `secrets: inherit` is set in workflow
- Check repository has Actions permissions enabled

---

## Related Pages

- [[Getting-Started]]
- [[Prerequisites]]
- [[Configuration-Reference]]
- [[Demo-Applications]] - Working examples in Node.js, Java, and .NET
