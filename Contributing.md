# Contributing

Thank you for your interest in contributing to k8s-ephemeral-environments! This guide will help you make high-quality contributions.

## Contributor License Agreement (CLA)

Before we can accept your contributions, you must sign our Contributor License Agreement (CLA). This is a one-time process.

### Why We Require a CLA

K8s Ephemeral Environments uses a dual licensing model (AGPL-3.0 + Commercial). The CLA ensures we can continue offering both licensing options while you retain full rights to your contributions.

### How to Sign

When you open your first Pull Request, the CLA Assistant bot will guide you through the process. Simply comment on your PR with:

```
I have read the CLA Document and I hereby sign the CLA
```

### Corporate Contributors

If you're contributing on behalf of your employer, your company may need to sign a Corporate CLA. See [CLA-CORPORATE.md](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/CLA-CORPORATE.md) for details.

**Learn More:** [CLA](https://github.com/koder-cat/k8s-ephemeral-environments/blob/main/CLA.md) | [[Licensing]]

---

## Getting Started

### Prerequisites

| Tool | Version |
|------|---------|
| Node.js | 22+ |
| pnpm | 9+ |
| Docker | Latest |
| kubectl | 1.31+ |
| Helm | 3.16+ |
| Git | Latest |

### Setup

1. **Fork the repository**

2. **Clone your fork:**

   ```bash
   git clone https://github.com/YOUR_USERNAME/k8s-ephemeral-environments.git
   cd k8s-ephemeral-environments
   ```

3. **Install dependencies:**

   ```bash
   cd demo-app
   pnpm install
   ```

## Development Workflow

### Branch Naming

Use descriptive branch names following these patterns:

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feat/us-XXX-description` | `feat/us-025-documentation` |
| Bug fix | `fix/issue-description` | `fix/database-connection-timeout` |
| Hotfix | `hotfix/critical-issue` | `hotfix/security-vulnerability` |
| Documentation | `docs/topic` | `docs/api-reference` |
| Refactor | `refactor/scope` | `refactor/auth-module` |

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) format:

```
type(scope): description

[optional body]

[optional footer]
```

#### Commit Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks |
| `ci` | CI/CD changes |
| `perf` | Performance improvements |

#### Examples

```bash
feat(api): add health check endpoint
fix(web): resolve loading state race condition
docs(readme): update installation instructions
refactor(auth): simplify token validation logic
test(users): add integration tests for CRUD operations
chore(deps): update dependencies to latest versions
```

## Pull Request Process

### 1. Create a Feature Branch

```bash
git checkout main
git pull origin main
git checkout -b feat/us-XXX-description
```

### 2. Make Your Changes

- Write clear, atomic commits
- Follow the code style guidelines
- Add tests for new functionality
- Update documentation as needed

### 3. Test Locally

```bash
cd demo-app

# Run all tests
pnpm test

# Run linting
pnpm lint

# Run with coverage
pnpm test:cov
```

### 4. Push and Create PR

```bash
git push -u origin feat/us-XXX-description
gh pr create
```

### 5. Wait for CI

When you open a PR, the CI/CD pipeline automatically:
- Runs linting and tests
- Creates a dedicated Kubernetes namespace
- Deploys your changes with a PostgreSQL database
- Provides a preview URL: `k8s-ee-pr-{number}.k8s-ee.genesluna.dev`

### 6. Address Review Feedback

- Respond to comments professionally
- Make requested changes promptly
- Push additional commits (don't force-push unless requested)

### 7. Merge

Once approved and CI passes:
- Squash and merge is preferred
- Delete your branch after merging

## Code Style

### TypeScript

| Rule | Setting |
|------|---------|
| Strict mode | Enabled |
| ESLint | Configured for API and Web |
| Lint command | `pnpm lint` |

### Formatting

| Rule | API | Web |
|------|-----|-----|
| Indentation | 2 spaces | 2 spaces |
| Quotes | Single | Single |
| Trailing commas | Yes | Yes |
| Semicolons | No | Optional |

### File Organization

- Group related functionality in modules
- Keep files focused and single-purpose
- Use barrel exports (`index.ts`) for public APIs
- Prefer composition over inheritance

## User Story Sync

User stories in `docs/user-stories/` are synchronized with GitHub Issues.

### Sync Script Usage

```bash
# Sync both directions (default)
python3 scripts/sync-stories.py

# Sync from docs to GitHub Issues
python3 scripts/sync-stories.py --direction=to-github

# Sync from GitHub Issues to docs
python3 scripts/sync-stories.py --direction=from-github

# Preview changes without applying
python3 scripts/sync-stories.py --dry-run
```

### Status Format

When updating story status, use this format in markdown files:

```markdown
# US-XXX: Story Title

**Status:** Done
```

Valid statuses:

| Status | Description |
|--------|-------------|
| `Draft` | Story being defined |
| `To Do` | Ready for implementation |
| `In Progress` | Currently being worked on |
| `Done` | Completed |
| `Blocked` | Waiting on external dependency |

## Testing

### Requirements

| Requirement | Target |
|-------------|--------|
| Minimum code coverage | 50% |
| All tests passing | Required for merge |

### Running Tests

```bash
cd demo-app

# Run all tests
pnpm test

# Run with coverage
pnpm test:cov

# Watch mode during development
pnpm test:watch

# Run specific app tests
pnpm --filter @demo-app/api test
pnpm --filter @demo-app/web test
```

### Writing Tests

| Guideline | Description |
|-----------|-------------|
| File naming | `*.spec.ts` or `*.test.ts` next to the code |
| Test names | Descriptive, explain expected behavior |
| Mocking | Mock external dependencies appropriately |
| Isolation | Tests should not depend on each other |

#### Test Structure Example

```typescript
describe('UserService', () => {
  describe('create', () => {
    it('should create a user with valid data', async () => {
      // Arrange
      const userData = { name: 'Test User', email: 'test@example.com' };

      // Act
      const result = await service.create(userData);

      // Assert
      expect(result).toBeDefined();
      expect(result.name).toBe(userData.name);
    });

    it('should throw error with invalid email', async () => {
      // Arrange
      const userData = { name: 'Test User', email: 'invalid' };

      // Act & Assert
      await expect(service.create(userData)).rejects.toThrow();
    });
  });
});
```

## Documentation

### When to Update Docs

Update documentation when you:

- Add new features or APIs
- Change configuration options
- Modify deployment procedures
- Fix bugs that affect user workflows
- Add new dependencies

### Documentation Locations

| Content | Location |
|---------|----------|
| User stories | `docs/user-stories/` |
| Task breakdowns | `docs/tasks/` |
| Runbooks | `docs/runbooks/` |
| Guides | `docs/guides/` |
| Demo app | `demo-app/README.md` |
| Helm charts | `charts/*/README.md` |

### Documentation Style

| Guideline | Description |
|-----------|-------------|
| Language | Clear, concise, jargon-free |
| Examples | Include code examples where helpful |
| Procedures | Step-by-step format |
| Troubleshooting | Add for complex features |

## PR Preview Environments

Every PR automatically gets a preview environment:

| Component | Value |
|-----------|-------|
| Namespace | `k8s-ee-pr-{number}` |
| URL | `k8s-ee-pr-{number}.k8s-ee.genesluna.dev` |
| Database | PostgreSQL (isolated) |
| Logs | Available in Grafana |

Use the preview environment to:
- Verify your changes work in Kubernetes
- Test database interactions
- Share a working URL with reviewers

## Questions?

- Check existing [GitHub Issues](https://github.com/koder-cat/k8s-ephemeral-environments/issues)
- Read the [[Developer-Onboarding]] guide
- Review the [[User-Guides]] section

---

## Related Pages

- [[Development]] - Development section overview
- [[Developer-Onboarding]] - Complete setup guide
- [[Configuration-Reference]] - k8s-ee.yaml schema
- [[Service-Development]] - Database integration patterns
- [[Home]] - Documentation home page
