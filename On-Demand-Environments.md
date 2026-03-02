# On-Demand Environments

Create PR environments only when you need them, using slash commands.

---

## Overview

By default, k8s-ephemeral-environments creates a preview environment **automatically** every time a PR is opened. This works well for small teams and repos with low PR volume, but it can waste cluster resources when:

- Your repository has many PRs open at once and not all of them need a live environment
- You only want to preview certain PRs (e.g., UI changes, not docs-only PRs)
- Your cluster resources are limited and you want to be selective

**On-demand mode** solves this by letting developers choose when to spin up an environment. Instead of deploying on every PR, the environment is created only when someone comments `/deploy-preview` on the PR.

---

## Setup

On-demand mode requires `trigger: on-demand` in your `k8s-ee.yaml`. If your repository already uses the universal workflow template (from the [[Quick Start]] guide), no other changes are needed.

> :warning: **Existing repos:** If your workflow file only has a `pull_request` trigger (without `issue_comment`), you need to update it to the universal template shown below. This is a one-time migration — once done, switching between automatic and on-demand is just a config change.

### 1. Configure `k8s-ee.yaml`

Set `trigger: on-demand` in your `k8s-ee.yaml`:

```yaml
# k8s-ee.yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/koder-cat/k8s-ephemeral-environments/main/.github/actions/validate-config/schema.json

projectId: myapp
trigger: on-demand

app:
  port: 3000
  healthPath: /health

databases:
  postgresql: true
```

See [[Configuration Reference]] for all available options.

### 2. Verify Workflow File

Use the same universal workflow template as automatic mode. If you followed the [[Quick Start]] guide, your workflow already handles on-demand mode. Verify your `.github/workflows/pr-environment.yml` matches this template:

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

The reusable workflow reads the `trigger` field from your `k8s-ee.yaml` and routes events accordingly. In on-demand mode, PR open/reopen events are ignored, and environments are only created via `/deploy-preview`.

> :memo: **Note:** The `issue_comment` trigger causes workflow runs to appear in the Actions tab for all PR comments, but the `if:` filter ensures only `/deploy-preview` and `/destroy-preview` commands are actually processed.

> :bulb: **Tip:** For comment-triggered deploys, `k8s-ee-ref` falls back to `main` because `github.base_ref` is not set for `issue_comment` events. This means comment-triggered deploys for external repos always use the `@main` version of actions and charts.

---

## Commands

### `/deploy-preview`

Comment `/deploy-preview` on any open PR to create a preview environment.

| Aspect | Detail |
|--------|--------|
| **What it does** | Builds the container image, creates a Kubernetes namespace, deploys the app and databases, and posts a PR comment with the preview URL |
| **Who can use it** | Any user whose organization is on the [[Security and Access Control|organization allowlist]] |
| **When to use it** | When you want to see a live preview of the PR changes |

### `/destroy-preview`

Comment `/destroy-preview` on any open PR to tear down the preview environment early.

| Aspect | Detail |
|--------|--------|
| **What it does** | Deletes the Kubernetes namespace and all resources (app, databases, ingress) |
| **Who can use it** | Any user whose organization is on the [[Security and Access Control|organization allowlist]] |
| **When to use it** | When you are done testing and want to free up cluster resources before the PR is closed |

---

## Auto-Redeploy Behavior

After the first `/deploy-preview`, the environment is automatically redeployed on every push to the PR branch. This means:

1. You comment `/deploy-preview` -- the environment is created
2. You push new commits -- the environment is automatically updated (no need to run `/deploy-preview` again)
3. This continues until the PR is closed or you run `/destroy-preview`

The auto-redeploy only triggers if the environment namespace already exists. If the namespace does not exist (because you never ran `/deploy-preview` or you ran `/destroy-preview`), pushes are silently ignored.

---

## Interaction with `/preserve`

The `/preserve` command works the same way in on-demand mode as it does in automatic mode:

- Comment `/preserve` on a PR to keep the environment for up to 48 hours after the PR is closed
- The same quota limits apply (max 3 preserved environments per organization)
- Preserved environments are cleaned up by the expiry CronJob

See [[Preserve Environment]] for full details on preservation behavior.

---

## Cleanup

When a PR is closed or merged, the environment is automatically destroyed -- exactly the same as automatic mode. The `cleanup` job in the workflow handles this.

If you ran `/destroy-preview` before closing the PR, the cleanup job still runs but is a no-op (the namespace is already gone).

---

## Comparison: Automatic vs On-Demand

| Feature | Automatic | On-Demand |
|---------|-----------|-----------|
| Environment created on PR open | Yes | No |
| Slash command to create | N/A | `/deploy-preview` |
| Slash command to destroy | N/A | `/destroy-preview` |
| Auto-redeploy on push | Always | Only after `/deploy-preview` |
| Cleanup on PR close | Yes | Yes |
| `/preserve` support | Yes | Yes |
| Workflow file | Same universal template | Same universal template |

---

## Troubleshooting

### My push did not trigger a redeploy

The auto-redeploy only works after you have created the environment with `/deploy-preview`. If no namespace exists, pushes are silently ignored.

**Fix:** Comment `/deploy-preview` on the PR to create the environment first.

### `/deploy-preview` command is not recognized

| Check | Action |
|-------|--------|
| Workflow file | Ensure your workflow listens to `issue_comment` events |
| Comment format | The comment must start with `/deploy-preview` (no leading spaces or extra characters) |
| Permissions | Verify your organization is on the allowlist (see [[Security and Access Control]]) |
| Actions enabled | Check that GitHub Actions is enabled for the repository |

### Environment was destroyed unexpectedly

If the environment disappeared without you running `/destroy-preview`:

| Possible Cause | Explanation |
|----------------|-------------|
| PR was closed | The cleanup job automatically destroys the environment on PR close |
| Orphan cleanup | The cleanup CronJob (every 6 hours) may have removed a namespace it considered orphaned |
| Resource issues | Check `kubectl get events -n <namespace>` for eviction or OOM events |

### Workflow not triggering on comments

The `issue_comment` event only fires for comments on issues and PRs in the **same repository** where the workflow is defined. If the workflow file is missing or misconfigured, GitHub will not trigger it.

**Fix:** Verify the workflow file exists at `.github/workflows/pr-environment.yml` and contains the `issue_comment` trigger.

---

## Related Pages

- [[Quick Start]] - Automatic mode setup guide
- [[Configuration Reference]] - Full `k8s-ee.yaml` schema
- [[Preserve Environment]] - Environment preservation details
- [[Security and Access Control]] - Organization allowlist
- [[Troubleshooting]] - General troubleshooting guide
