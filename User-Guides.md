# User Guides

Welcome to the k8s-ephemeral-environments User Guides! These guides cover essential topics for developing and deploying applications on the platform.

---

## :books: Available Guides

### :floppy_disk: Database Guides

| Guide | Description |
|-------|-------------|
| [[Database Setup]] | Enable and configure databases (PostgreSQL, MongoDB, Redis, MinIO, MariaDB) |
| [[Database Migrations]] | Schema versioning with Drizzle ORM migrations |
| [[Database Seeding]] | Populate databases with realistic test data |

### :wrench: Development Guides

| Guide | Description |
|-------|-------------|
| [[Service Development]] | Best practices for NestJS services with database dependencies |

### :shield: Security Guides

| Guide | Description |
|-------|-------------|
| [[Security and Access Control]] | Security architecture, network isolation, and organization allowlist |

### :arrows_counterclockwise: CI/CD Guides

| Guide | Description |
|-------|-------------|
| [[Alternative CI Integration]] | Integrate repos using Jenkins, GitLab CI, or other CI systems |
| [[On-Demand Environments]] | Configure on-demand trigger mode with `/deploy-preview` comments |

---

## :rocket: Quick Links

### Getting Started with Databases

1. **Enable a database** in your `k8s-ee.yaml`:
   ```yaml
   databases:
     postgresql: true
   ```

2. **Access credentials** via environment variables:
   ```javascript
   const pool = new Pool({ connectionString: process.env.DATABASE_URL });
   ```

3. **Run migrations** at startup for schema management

> :bulb: **Tip:** Start with [[Database Setup]] to understand available options, then move to [[Database Migrations]] for production-grade schema management.

---

## :compass: Navigation

### By Topic

| Topic | Guides |
|-------|--------|
| PostgreSQL | [[Database Setup]], [[Database Migrations]], [[Database Seeding]] |
| MongoDB | [[Database Setup]], [[Service Development]] |
| Redis | [[Database Setup]], [[Service Development]] |
| MinIO (S3) | [[Database Setup]], [[Service Development]] |
| MariaDB | [[Database Setup]], [[Database Migrations]] |
| Security | [[Security and Access Control]] |
| Best Practices | [[Service Development]], [[Database Migrations]] |

### By Experience Level

| Level | Recommended Path |
|-------|------------------|
| **Beginner** | [[Database Setup]] → [[Database Seeding]] |
| **Intermediate** | [[Database Migrations]] → [[Service Development]] |
| **Advanced** | [[Security and Access Control]] → [[Service Development]] |

---

## :link: Related Pages

- [[Home]] - Main wiki landing page
- [[Configuration Reference]] - Complete k8s-ee.yaml schema
- [[Troubleshooting]] - Common issues and solutions
