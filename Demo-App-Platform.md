# Platform Demo

The Platform Demo is the most comprehensive demo application, showcasing the full capabilities of k8s-ephemeral-environments including multi-database support, caching, file storage, and observability features.

---

## :bookmark_tabs: Table of Contents

- [Overview](#mag-overview)
- [Quick Start](#zap-quick-start)
- [Architecture](#gear-architecture)
- [API Reference](#electric_plug-api-reference)
- [Database](#floppy_disk-database)
- [Configuration](#page_facing_up-configuration)
- [Testing](#test_tube-testing)
- [Troubleshooting](#rotating_light-troubleshooting)

---

## :mag: Overview

| Attribute | Value |
|-----------|-------|
| **Repository** | [k8s-ephemeral-environments/demo-app](https://github.com/genesluna/k8s-ephemeral-environments/tree/main/demo-app) |
| **Stack** | NestJS 11, React 19, Vite 6, TypeScript |
| **ORM** | Drizzle ORM |
| **Primary Database** | PostgreSQL 16 OR MariaDB 11 |
| **Audit Storage** | MongoDB 7 |
| **Cache** | Redis 7 |
| **File Storage** | MinIO (S3-compatible) |
| **Complexity** | Advanced |

### Key Features

- **Multi-database support** - Choose between PostgreSQL or MariaDB as primary database
- **Audit logging** - MongoDB-backed audit trail with 7-day TTL
- **Caching layer** - Redis integration with hit/miss metrics
- **File storage** - S3-compatible MinIO for file uploads and exports
- **Observability testing** - Built-in simulator for testing various scenarios
- **Prometheus metrics** - Detailed application and infrastructure metrics
- **Correlation ID tracking** - Request tracing across services

---

## :zap: Quick Start

```bash
# Clone the repository
git clone https://github.com/genesluna/k8s-ephemeral-environments.git
cd k8s-ephemeral-environments/demo-app

# Install dependencies
pnpm install

# Start all services (PostgreSQL, MongoDB, Redis, MinIO)
docker compose up -d

# Run database migrations
pnpm db:migrate

# Start development servers
pnpm dev
```

The API will be available at `http://localhost:3000` and the web UI at `http://localhost:5173`.

> :bulb: See [[Developer-Onboarding]] for detailed local development setup instructions.

---

## :gear: Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend                                 │
│                    React 19 + Vite 6                            │
│              http://localhost:5173 (dev)                        │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      NestJS 11 API                              │
│                   http://localhost:3000                         │
├─────────────┬─────────────┬─────────────┬─────────────┬────────┤
│  Simulator  │  DB-Test    │   Audit     │   Cache     │Storage │
│  Module     │  Module     │   Module    │   Module    │Module  │
└─────┬───────┴──────┬──────┴──────┬──────┴──────┬──────┴───┬────┘
      │              │             │             │          │
      ▼              ▼             ▼             ▼          ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────┐
│PostgreSQL│  │PostgreSQL│  │ MongoDB  │  │  Redis   │  │MinIO │
│    OR    │  │    OR    │  │  :27017  │  │  :6379   │  │:9000 │
│ MariaDB  │  │ MariaDB  │  └──────────┘  └──────────┘  └──────┘
│  :5432   │  │  :5432   │
└──────────┘  └──────────┘
```

### Project Structure

```
demo-app/
├── apps/
│   ├── api/                    # NestJS backend
│   │   ├── src/
│   │   │   ├── main.ts         # Application entry point
│   │   │   ├── app.module.ts   # Root module
│   │   │   ├── app.controller.ts   # Health & info endpoints
│   │   │   ├── database.service.ts # Multi-DB support
│   │   │   ├── audit/          # MongoDB audit logging
│   │   │   ├── cache/          # Redis caching
│   │   │   ├── storage/        # MinIO file storage
│   │   │   ├── database-test/  # CRUD test operations
│   │   │   ├── simulator/      # Observability testing
│   │   │   ├── metrics/        # Prometheus metrics
│   │   │   └── db/             # Drizzle ORM schemas
│   │   ├── drizzle.postgresql.config.ts
│   │   └── drizzle.mariadb.config.ts
│   │
│   └── web/                    # React frontend
│       ├── src/
│       │   ├── App.tsx         # Main component
│       │   ├── components/     # UI components
│       │   └── hooks/          # React hooks
│       └── vite.config.ts
│
├── Dockerfile                  # Multi-stage build
├── docker-compose.yml          # Local development services
├── package.json                # pnpm workspace root
└── pnpm-workspace.yaml
```

---

## :electric_plug: API Reference

### Core Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Aggregated health status of all services |
| `/api/info` | GET | PR metadata (number, branch, commit, version) |
| `/api/db` | GET | Database connection info and table listing |
| `/metrics` | GET | Prometheus metrics |

### Simulator (Observability Testing)

Use these endpoints to test monitoring, alerting, and error handling:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/simulator/status/:code` | GET | Simulate HTTP status codes (200, 201, 204, 4xx, 5xx) |
| `/api/simulator/latency/:preset` | GET | Simulate latency (fast, normal, slow, verySlow, timeout) |
| `/api/simulator/stress/cpu` | POST | CPU stress test with configurable intensity/duration |
| `/api/simulator/stress/memory` | POST | Memory stress test (up to 256MB) |
| `/api/simulator/alert-demo/:alertType` | POST | Sustained load for Prometheus alert firing |

### Database Testing

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/db-test/records` | GET | List all test records |
| `/api/db-test/records` | POST | Create test record |
| `/api/db-test/records/:id` | GET | Get single record |
| `/api/db-test/records/:id` | PUT | Update record |
| `/api/db-test/records/:id` | DELETE | Delete record |
| `/api/db-test/heavy-query/:preset` | POST | Execute heavy queries for testing |

### Audit Log (MongoDB)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/audit/events` | GET | Query with type, date range, path pattern filters |
| `/api/audit/stats` | GET | Event statistics |
| `/api/audit/status` | GET | MongoDB connection status |

### Cache (Redis)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/cache/stats` | GET | Cache hits/misses/hit rate |
| `/api/cache/keys` | GET | List cached keys |
| `/api/cache/flush` | DELETE | Clear all cache |

### File Storage (MinIO)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/storage/upload` | POST | Upload file (max 5MB) |
| `/api/storage/files` | GET | List uploaded files |
| `/api/storage/files/:id/download` | GET | Get presigned download URL |
| `/api/storage/files/:id` | DELETE | Delete file |
| `/api/storage/export/:format` | POST | Export records to CSV/JSON |
| `/api/storage/stats` | GET | Storage statistics |

---

## :floppy_disk: Database

### Primary Database (PostgreSQL or MariaDB)

> :warning: **Important:** Choose ONE primary database type. They are alternatives, not simultaneous options.

The demo supports two primary database options with separate migration configurations:

| Database | Port | Config File |
|----------|------|-------------|
| PostgreSQL | 5432 | `drizzle.postgresql.config.ts` |
| MariaDB | 3306 | `drizzle.mariadb.config.ts` |

#### Schema Tables

**test_records** - Demo CRUD table
| Column | Type | Description |
|--------|------|-------------|
| id | serial | Primary key |
| name | varchar(255) | Record name (indexed) |
| data | jsonb/json | Flexible JSON data |
| createdAt | timestamp | Creation time (indexed) |
| updatedAt | timestamp | Last update time |

**file_metadata** - MinIO file tracking
| Column | Type | Description |
|--------|------|-------------|
| id | serial | Primary key |
| fileId | varchar(36) | Unique file identifier |
| filename | varchar(255) | Stored filename |
| originalName | varchar(255) | Original upload name |
| mimeType | varchar(100) | File MIME type |
| size | integer | File size in bytes |
| bucket | varchar | MinIO bucket name |
| key | varchar | MinIO object key |
| uploadedAt | timestamp | Upload time (indexed) |

See [[Database-Migrations]] for Drizzle ORM migration patterns.

### MongoDB (Audit Logs)

Collection: `audit_logs` with automatic 7-day TTL cleanup.

| Field | Type | Description |
|-------|------|-------------|
| timestamp | Date | Event time |
| type | String | api_request, db_operation, file_operation, cache_operation |
| method | String | HTTP method |
| path | String | Request path |
| statusCode | Number | Response status |
| userId | String | User identifier |
| correlationId | String | Request correlation ID |
| duration | Number | Request duration in ms |
| metadata | Object | Additional context |

### Redis (Caching)

Cache layer with configurable TTL and hit/miss metrics exposed via `/api/cache/stats`.

---

## :page_facing_up: Configuration

### k8s-ee.yaml

```yaml
projectId: demo-app

app:
  port: 3000
  healthPath: /api/health
  startupProbe:
    initialDelaySeconds: 5
    periodSeconds: 5
    failureThreshold: 30

databases:
  postgresql: true    # OR mariadb: true (choose one)
  mongodb: true
  redis: true
  minio: true
```

See [[Configuration-Reference]] for all available options.

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL/MariaDB connection string | Auto-generated |
| `MONGODB_URI` | MongoDB connection string | Auto-generated |
| `REDIS_HOST` | Redis hostname | Auto-generated |
| `MINIO_ENDPOINT` | MinIO endpoint | Auto-generated |
| `MINIO_ACCESS_KEY` | MinIO access key | Auto-generated |
| `MINIO_SECRET_KEY` | MinIO secret key | Auto-generated |

---

## :test_tube: Testing

```bash
# Run all tests
pnpm test

# Run with coverage
pnpm test:cov

# Run specific package tests
pnpm --filter @demo-app/api test
pnpm --filter @demo-app/web test

# E2E tests
pnpm test:e2e
```

---

## :rotating_light: Troubleshooting

| Issue | Solution |
|-------|----------|
| MongoDB connection fails | Check `MONGODB_URI` env var. Ensure MongoDB is running: `docker compose ps` |
| Redis timeout | Verify Redis service: `docker compose logs redis` |
| MinIO upload fails | Check MinIO credentials and bucket permissions |
| Database migrations fail | Ensure correct database type is configured and running |
| Health check fails | Check all services are running: `docker compose ps` |

See [[Database-Issues]] and [[Quick-Diagnosis]] for more troubleshooting guidance.

---

## :link: Related Pages

- [[Demo-Applications]] - All demo applications overview
- [[Configuration-Reference]] - Complete k8s-ee.yaml schema
- [[Database-Setup]] - Database configuration details
- [[Database-Migrations]] - Drizzle ORM migration patterns
- [[Grafana-Dashboards]] - Monitoring and observability
- [[Developer-Onboarding]] - Local development setup
