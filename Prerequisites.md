# Prerequisites

Before onboarding your first repository, your GitHub organization must meet the following requirements. These are **one-time setup steps** that enable all repositories in your organization to use the platform.

---

## :clipboard: Requirements Summary

| Requirement | Configured By | Status Check |
|-------------|---------------|--------------|
| Organization Allowlist | Platform Admin | [View allowlist](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/.github/config/allowed-orgs.json) |
| GitHub App Installation | Org Admin | Check org settings |
| Package Visibility | Org Admin | Check org packages settings |
| Runner Group (public repos) | Org Admin | Check org Actions settings |
| Public Repository | Repo Maintainer | Check repo settings |

---

## :one: Organization Allowlist

Your GitHub organization must be added to the platform's access control list before any repositories can create environments.

| Item | Details |
|------|---------|
| **Current allowlist** | [allowed-orgs.json](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/.github/config/allowed-orgs.json) |
| **Request access** | [Open an issue](https://github.com/koder-cat/k8s-ephemeral-environments/issues) |

### How to Request Access

1. Open a new issue in the platform repository
2. Include your organization name (e.g., `my-company`)
3. Briefly describe your use case
4. A platform administrator will review and add your organization

> :lock: **Security:** The allowlist prevents unauthorized organizations from consuming cluster resources. Only approved organizations can create ephemeral environments.

---

## :two: GitHub App Installation

The **ARC (Actions Runner Controller) GitHub App** must be installed on your organization to run workflows on the platform's self-hosted runners.

| Setting | Value |
|---------|-------|
| **App name** | `k8s-ee-arc-runner` |
| **Install location** | `https://github.com/organizations/{your-org}/settings/installations` |
| **Repository access** | Select "All repositories" or choose specific repos |

### Installation Steps

1. Navigate to your organization's GitHub settings
2. Go to **Settings** > **Integrations** > **GitHub Apps** (or **Installed GitHub Apps**)
3. Look for `k8s-ee-arc-runner`
4. If not installed, contact the platform administrator

> :memo: **Note:** The GitHub App is installed organization-wide. Once installed, it applies to all repositories you choose to grant access.

---

## :three: Organization Package Settings

Your organization must allow members to create public container packages. This is required because Kubernetes pulls images without authentication.

| Setting | Location | Required Value |
|---------|----------|----------------|
| **Package visibility** | `https://github.com/organizations/{your-org}/settings/packages` | Enable "Allow members to change container package visibility to public" |

### Why This Is Required

```
Without this setting:
  1. Image is built and pushed to GHCR
  2. Image defaults to "private" visibility
  3. Kubernetes cannot pull the image (403 Forbidden)
  4. Deployment fails

With this setting:
  1. Image is built and pushed to GHCR
  2. Platform automatically sets image to "public"
  3. Kubernetes pulls the image successfully
  4. Deployment succeeds
```

### Configuration Steps

1. Go to `https://github.com/organizations/{your-org}/settings/packages`
2. Under **Package Creation**, find the visibility setting
3. Enable **"Allow members to change container package visibility to public"**
4. Save changes

> :warning: **Warning:** If this setting is not enabled, you will see `403 Forbidden` errors when Kubernetes tries to pull your container image.

---

## :four: Runner Group Settings (Public Repos)

If you're using **public repositories**, the runner group must explicitly allow them.

| Setting | Location | Required Value |
|---------|----------|----------------|
| **Allow public repos** | `https://github.com/organizations/{your-org}/settings/actions/runner-groups` | Enable "Allow public repositories" |

### Configuration Steps

1. Go to `https://github.com/organizations/{your-org}/settings/actions/runner-groups`
2. Click on the **Default** runner group (or the appropriate group)
3. Enable **"Allow public repositories"**
4. Save changes

> :bulb: **Tip:** If your organization only uses private repositories, you can skip this step. However, note that private repositories are not currently supported by this platform.

---

## :five: Repository Visibility

> :warning: **Important:** Currently, only **public repositories** are supported.

| Supported | Not Supported |
|-----------|---------------|
| :white_check_mark: Public repositories | :x: Private repositories |
| :white_check_mark: Internal repositories (with public packages) | :x: Private packages |

### Why Only Public Repositories?

The platform sets container images to **public visibility** so that Kubernetes can pull them without authentication credentials. This simplifies the architecture and eliminates the need for image pull secrets.

Private repository support may be added in a future release.

---

## :key: Secrets and Tokens

Good news: **No additional secrets are required from onboarding organizations!**

| Token/Secret | Purpose | Managed By |
|--------------|---------|------------|
| `GITHUB_TOKEN` | Build/push images, post PR comments | GitHub Actions (automatic) |
| `github-app-secret` | ARC runner authentication | Platform Admin |

The `secrets: inherit` in your workflow file passes the automatic `GITHUB_TOKEN` to the reusable workflow. You don't need to create or manage any secrets.

---

## :white_check_mark: Verification Checklist

Before proceeding to [[Quick-Start]], verify:

- [ ] Your organization appears in the [allowlist](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/.github/config/allowed-orgs.json)
- [ ] The `k8s-ee-arc-runner` GitHub App is installed on your organization
- [ ] "Allow members to change container package visibility to public" is enabled
- [ ] (If using public repos) "Allow public repositories" is enabled in runner group settings
- [ ] Your repository is public

---

## :question: Troubleshooting

### "Organization not allowed" error

Your organization hasn't been added to the allowlist yet. [Open an issue](https://github.com/koder-cat/k8s-ephemeral-environments/issues) to request access.

### "No runners available" error

The GitHub App may not be installed or doesn't have access to your repository. Check your organization's GitHub App installations.

### "403 Forbidden" when pulling images

The package visibility setting is not enabled. Follow the steps in [[Prerequisites#3-organization-package-settings]].

### Workflow doesn't trigger

Ensure:
1. The workflow file is in `.github/workflows/`
2. GitHub Actions is enabled for your repository
3. The workflow has the correct `on: pull_request` trigger

---

## Related Pages

- [[Getting-Started]]
- [[Quick-Start]]
- [[Configuration-Reference]]
