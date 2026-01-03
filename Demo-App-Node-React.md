# Node.js React Demo

A minimal full-stack todo application demonstrating the basics of k8s-ephemeral-environments with NestJS and React. This is the ideal starting point for learning the platform.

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
| **Repository** | [k8s-ee-demo-repo](https://github.com/koder-cat/k8s-ee-demo-repo) |
| **Stack** | NestJS 11, React 19, Vite 6, TypeScript |
| **ORM** | Drizzle ORM |
| **Database** | PostgreSQL 16 |
| **Complexity** | Beginner |

### Key Features

- **Minimal setup** - Single database, simple configuration
- **Standard todo CRUD** - Create, read, update, delete todos
- **Clean architecture** - Well-organized NestJS modules
- **Modern frontend** - React 19 with Vite and Tailwind CSS
- **pnpm monorepo** - Efficient workspace management

---

## :zap: Quick Start

```bash
# Clone the repository
git clone https://github.com/koder-cat/k8s-ee-demo-repo.git
cd k8s-ee-demo-repo/todo-app

# Install dependencies
pnpm install

# Start PostgreSQL
docker compose up -d

# Run database migrations
pnpm db:migrate

# Start development servers
pnpm dev
```

The API will be available at `http://localhost:3000` and the web UI at `http://localhost:5173`.

> :bulb: See [[Developer-Onboarding]] for detailed setup instructions.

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
├─────────────────────────┬───────────────────────────────────────┤
│      Todo Module        │         Health Module                 │
└─────────────────────────┴────────────────┬──────────────────────┘
                                           │
                                           ▼
                                    ┌──────────────┐
                                    │  PostgreSQL  │
                                    │    :5432     │
                                    └──────────────┘
```

### Project Structure

```
todo-app/
├── apps/
│   ├── api/                    # NestJS backend
│   │   ├── src/
│   │   │   ├── main.ts         # Entry point
│   │   │   ├── app.module.ts   # Root module
│   │   │   ├── todo/           # Todo CRUD module
│   │   │   │   ├── todo.controller.ts
│   │   │   │   ├── todo.service.ts
│   │   │   │   └── dto/
│   │   │   ├── health/         # Health check
│   │   │   └── db/             # Drizzle schema
│   │   │       └── schema.ts
│   │   └── drizzle.config.ts
│   │
│   └── web/                    # React frontend
│       ├── src/
│       │   ├── App.tsx
│       │   ├── components/
│       │   └── services/
│       └── vite.config.ts
│
├── Dockerfile                  # Multi-stage build
├── docker-compose.yml          # PostgreSQL
├── k8s-ee.yaml                 # Platform config
└── pnpm-workspace.yaml
```

---

## :electric_plug: API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Health check endpoint |
| `/api/todos` | GET | List all todos |
| `/api/todos` | POST | Create a new todo |
| `/api/todos/:id` | PATCH | Update a todo |
| `/api/todos/:id` | DELETE | Delete a todo |

### Example Requests

```bash
# Create a todo
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn k8s-ee"}'

# List all todos
curl http://localhost:3000/api/todos

# Update a todo
curl -X PATCH http://localhost:3000/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Delete a todo
curl -X DELETE http://localhost:3000/api/todos/1
```

---

## :floppy_disk: Database

### PostgreSQL Schema

**todos** table:

| Column | Type | Description |
|--------|------|-------------|
| id | serial | Primary key |
| title | text | Todo title (required) |
| completed | boolean | Completion status (default: false) |
| createdAt | timestamp | Creation time (indexed) |
| updatedAt | timestamp | Last update time |

### Drizzle Schema

```typescript
// apps/api/src/db/schema.ts
export const todos = pgTable('todos', {
  id: serial('id').primaryKey(),
  title: text('title').notNull(),
  completed: boolean('completed').default(false),
  createdAt: timestamp('created_at').defaultNow(),
  updatedAt: timestamp('updated_at').defaultNow(),
});
```

See [[Database-Migrations]] for migration commands and patterns.

---

## :page_facing_up: Configuration

### k8s-ee.yaml

```yaml
projectId: todo-app

app:
  port: 3000
  healthPath: /api/health

databases:
  postgresql: true
```

See [[Configuration-Reference]] for all available options.

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Auto-generated in k8s-ee |
| `PORT` | Server port | 3000 |

---

## :test_tube: Testing

```bash
# Run all tests
pnpm test

# Run API tests
pnpm --filter @todo-app/api test

# Run Web tests
pnpm --filter @todo-app/web test
```

---

## :rotating_light: Troubleshooting

| Issue | Solution |
|-------|----------|
| Database connection fails | Ensure PostgreSQL is running: `docker compose ps` |
| Port 3000 already in use | Stop other services or change `PORT` env var |
| Migrations fail | Check `DATABASE_URL` and run `pnpm db:migrate` |

See [[Database-Issues]] and [[Quick-Diagnosis]] for more help.

---

## :link: Related Pages

- [[Demo-Applications]] - All demo applications overview
- [[Platform Demo\|Demo-App-Platform]] - Advanced demo with full features
- [[Configuration-Reference]] - Complete k8s-ee.yaml schema
- [[Database-Migrations]] - Drizzle ORM patterns
- [[Quick-Start]] - Getting started guide
