# Demo Applications

Explore fully-functional demo applications that showcase k8s-ephemeral-environments capabilities across different technology stacks. Each demo provides a complete example of how to configure your application for automatic PR preview environments.

---

## :bookmark_tabs: Table of Contents

- [Available Demos](#books-available-demos)
- [Choose Your Path](#compass-choose-your-path)
- [Common Operations](#wrench-common-operations)
- [Configuration Overview](#gear-configuration-overview)

---

## :books: Available Demos

| Demo | Stack | Database | Complexity | Best For |
|------|-------|----------|------------|----------|
| [[Platform Demo\|Demo-App-Platform]] | NestJS + React | PostgreSQL/MariaDB + MongoDB + Redis + MinIO | Advanced | Full platform features |
| [[Node.js React Demo\|Demo-App-Node-React]] | NestJS + React | PostgreSQL | Beginner | Learning basics |
| [[Java Vue Demo\|Demo-App-Java-Vue]] | Spring Boot + Vue 3 | MongoDB | Intermediate | Java ecosystem |
| [[.NET Angular Demo\|Demo-App-Dotnet-Angular]] | ASP.NET Core 10 + Angular 21 | PostgreSQL | Intermediate | .NET ecosystem |

---

## :compass: Choose Your Path

### :seedling: New to the Platform
Start with [[Node.js React Demo\|Demo-App-Node-React]] - minimal setup, clear patterns, perfect for understanding the basics.

### :coffee: Java/Spring Developers
[[Java Vue Demo\|Demo-App-Java-Vue]] demonstrates Spring Boot 3.x with MongoDB integration, Gradle builds, and Vue 3 frontend.

### :blue_square: .NET Developers
[[.NET Angular Demo\|Demo-App-Dotnet-Angular]] shows ASP.NET Core 10 with Entity Framework Core and Angular 21 frontend.

### :rocket: Full Platform Features
[[Platform Demo\|Demo-App-Platform]] showcases all capabilities: multi-database support, Redis caching, MinIO file storage, and comprehensive observability features.

---

## :wrench: Common Operations

### Accessing Your Environment

Each PR environment is accessible at:
```
https://{project-id}-pr-{number}.k8s-ee.genesluna.dev
```

For example, PR #42 of the `todo-app` project would be available at:
```
https://todo-app-pr-42.k8s-ee.genesluna.dev
```

### Viewing Logs

All demo environments export logs to Grafana. See [[Grafana-Dashboards]] for:
- Log queries by namespace
- Filtering by pod/container
- Error pattern detection

### Running Database Migrations

Each demo uses its own migration strategy:
- **Node.js demos**: Drizzle ORM - see [[Database-Migrations]]
- **Java demo**: Spring Data MongoDB (schema-less)
- **.NET demo**: Entity Framework Core migrations

### Health Checks

All demos expose a health endpoint for Kubernetes probes:
```bash
curl https://{project-id}-pr-{number}.k8s-ee.genesluna.dev/api/health
```

---

## :gear: Configuration Overview

Each demo includes a `k8s-ee.yaml` configuration file. Here's a minimal example:

```yaml
projectId: my-app
app:
  port: 3000
  healthPath: /api/health
databases:
  postgresql: true
```

See [[Configuration-Reference]] for the complete schema and all available options.

---

## :link: Related Pages

- [[Quick-Start]] - Get your first environment running
- [[Configuration-Reference]] - Complete k8s-ee.yaml documentation
- [[Developer-Onboarding]] - Local development setup
- [[Database-Setup]] - Database configuration details
