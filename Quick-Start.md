# Quick Start

Add ephemeral PR environments to your repository in **3 simple steps**.

> :warning: **Before You Begin:** Ensure your organization meets the [[Prerequisites]]. If you're unsure, check with your org admin or the platform team.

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
  pull_request:
    types: [opened, reopened, synchronize, closed]

concurrency:
  group: pr-env-${{ github.event.pull_request.number }}
  cancel-in-progress: false

permissions:
  contents: read
  packages: write
  pull-requests: write
  security-events: write

jobs:
  pr-environment:
    uses: koder-cat/k8s-ephemeral-environments/.github/workflows/pr-environment-reusable.yml@main
    with:
      pr-number: ${{ github.event.pull_request.number }}
      pr-action: ${{ github.event.action }}
      head-sha: ${{ github.event.pull_request.head.sha }}
      head-ref: ${{ github.head_ref }}
      repository: ${{ github.repository }}
    secrets: inherit
```

> :memo: **Note:** The `secrets: inherit` line is required to pass the `GITHUB_TOKEN` for image building and PR comments.

> :bulb: **On-demand mode:** If you prefer to create environments only when needed (instead of for every PR), see [[On-Demand Environments]] for the alternative workflow that triggers via a `/deploy-preview` comment.

### Optional Workflow Inputs

Customize the workflow with additional parameters:

```yaml
with:
  pr-number: ${{ github.event.pull_request.number }}
  pr-action: ${{ github.event.action }}
  head-sha: ${{ github.event.pull_request.head.sha }}
  head-ref: ${{ github.head_ref }}
  repository: ${{ github.repository }}
  config-path: 'k8s-ee.yaml'              # Custom config location
  preview-domain: 'k8s-ee.genesluna.dev'  # Base domain for URLs
  chart-version: '1.1.0'                  # Pin chart version
  platforms: 'linux/amd64'               # Build platform (default: linux/arm64)
  k8s-ee-repo: 'my-org/k8s-ee-fork'     # Use a fork of k8s-ee (default: koder-cat/k8s-ephemeral-environments)
```

| Input | Default | Description |
|-------|---------|-------------|
| `platforms` | `linux/arm64` | Target architecture for the Docker build. Change to `linux/amd64` if your cluster runs x86_64 nodes. |
| `k8s-ee-repo` | `koder-cat/k8s-ephemeral-environments` | Repository that provides the reusable actions and Helm charts. Override when running a fork of k8s-ee. |

> **Private images:** The deploy step automatically creates an `imagePullSecrets` entry so Kubernetes can pull from GHCR. No manual secret configuration is required.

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
| **ARM64 Support** | Base images must support `linux/arm64` architecture |
| **Health Endpoint** | Your app must respond with HTTP 200 at the configured `healthPath` |
| **Port Configuration** | Configure your app's port in `k8s-ee.yaml` (default: 3000) |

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

1. :package: Your application is built as an ARM64 container image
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
| Application | https://myapp-pr-42.k8s-ee.genesluna.dev |
| Grafana Logs | https://grafana.k8s-ee.genesluna.dev/... |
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
- Check base image supports ARM64
- Ensure all dependencies are included

### Image pull failed (403 Forbidden)

Your org's package visibility setting may not be enabled. See [[Prerequisites#3-organization-package-settings]].

### PR comment not appearing

- Verify `secrets: inherit` is set in workflow
- Check repository has Actions permissions enabled

---

## Related Pages

- [[Getting-Started]]
- [[Prerequisites]]
- [[Configuration-Reference]]
- [[Demo-Applications]] - Working examples in Node.js, Java, and .NET
