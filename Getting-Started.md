# Getting Started

Welcome to the **K8s Ephemeral Environments** platform! This guide will help you add automatic preview environments to your repository.

---

## :rocket: What You'll Get

When you integrate with this platform, every Pull Request in your repository will automatically receive:

| Feature | Description |
|---------|-------------|
| **Preview URL** | Unique URL like `myapp-pr-42.{DOMAIN}` (domain configurable via `DOMAIN` variable) |
| **Isolated Environment** | Your app + databases in a dedicated Kubernetes namespace |
| **Automatic Lifecycle** | Created on PR open, destroyed on PR close |
| **PR Comments** | Bot posts the preview URL directly in your PR |
| **Observability** | Logs and metrics available in Grafana |

---

## :compass: Onboarding Overview

Getting started involves two phases:

### Phase 1: Platform Access (One-Time Setup)

Before your first repository can use the platform, your **organization** needs to be configured:

| Step | Who | What |
|------|-----|------|
| 1 | Platform Admin | Add your org to the allowlist |
| 2 | Org Admin | Install the ARC GitHub App |
| 3 | Org Admin | Enable public package visibility |
| 4 | Org Admin | Allow public repos in runner group (if applicable) |

> :bulb: **Tip:** If you're the first person from your organization, see [[Prerequisites]] for detailed setup instructions.

### Phase 2: Repository Setup (Per Repository)

Once your organization is configured, adding a new repository takes just 3 steps:

| Step | What | Time |
|------|------|------|
| 1 | Create `k8s-ee.yaml` configuration | 2 min |
| 2 | Add workflow file | 1 min |
| 3 | Ensure you have a Dockerfile | - |

> :zap: **Quick Start:** If your organization is already set up, jump to [[Quick-Start]] to add your first repository in under 5 minutes!

---

## :clock3: Timeline

| Event | Time |
|-------|------|
| PR opened | Preview URL available within **5-10 minutes** |
| Code pushed | Environment updated within **3-5 minutes** |
| PR closed/merged | Environment destroyed within **5 minutes** |

---

## :books: Documentation Map

| Page | Description |
|------|-------------|
| [[Quick-Start]] | 3-step repository setup guide |
| [[Prerequisites]] | Organization requirements and one-time setup |
| [[Configuration-Reference]] | Complete `k8s-ee.yaml` schema reference |

---

## :question: Need Help?

- **Issues:** [Open an issue](https://github.com/koder-cat/k8s-ephemeral-environments/issues) for bugs or questions
- **Troubleshooting:** Check the [[Troubleshooting]] page

---

## Related Pages

- [[Quick-Start]]
- [[Prerequisites]]
- [[Configuration-Reference]]
- [[Home]]
