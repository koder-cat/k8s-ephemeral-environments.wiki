# .NET Angular Demo

A full-stack todo application built with ASP.NET Core 10 and Angular 21, demonstrating k8s-ephemeral-environments support for the .NET ecosystem with PostgreSQL and Entity Framework Core.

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
| **Repository** | [k8s-ee-demo-csharp-angular-repo](https://github.com/koder-cat/k8s-ee-demo-csharp-angular-repo) |
| **Backend** | ASP.NET Core 10, C# |
| **Frontend** | Angular 21, TypeScript |
| **Database** | PostgreSQL 16 |
| **ORM** | Entity Framework Core 10 |
| **Styling** | Tailwind CSS 3 |
| **Complexity** | Intermediate |

### Key Features

- **ASP.NET Core 10** - Latest .NET framework with minimal APIs
- **Entity Framework Core 10** - Modern ORM with migrations
- **Angular 21** - Latest Angular with standalone components
- **Nullable Reference Types** - C# null safety enabled
- **Tailwind CSS** - Utility-first styling
- **ARM64 Optimized** - Multi-architecture Docker builds

---

## :zap: Quick Start

```bash
# Clone the repository
git clone https://github.com/koder-cat/k8s-ee-demo-csharp-angular-repo.git
cd k8s-ee-demo-csharp-angular-repo/todo-app

# Start PostgreSQL
docker compose up -d

# Terminal 1: Start the backend
cd TodoApp.Api
dotnet run

# Terminal 2: Start the frontend
cd todo-app-web
npm install
npm start
```

The API will be available at `http://localhost:8080` and the web UI at `http://localhost:4200`.

> :bulb: See [[Developer-Onboarding]] for detailed setup instructions.

---

## :gear: Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend                                 │
│               Angular 21 + Tailwind CSS                         │
│                  http://localhost:4200 (dev)                    │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   ASP.NET Core 10 API                           │
│                   http://localhost:8080                         │
├─────────────────────────┬───────────────────────────────────────┤
│    TodosController      │       HealthController                │
│    TodoService          │       AppDbContext                    │
│    EF Core 10           │       Npgsql Provider                 │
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
├── TodoApp.Api/                    # ASP.NET Core backend
│   ├── Controllers/
│   │   ├── TodosController.cs      # REST endpoints
│   │   └── HealthController.cs     # Health check
│   ├── Models/
│   │   ├── Todo.cs                 # EF Core entity
│   │   └── Dtos/
│   │       ├── CreateTodoDto.cs
│   │       └── UpdateTodoDto.cs
│   ├── Services/
│   │   └── TodoService.cs          # Business logic
│   ├── Data/
│   │   └── AppDbContext.cs         # EF Core DbContext
│   ├── Migrations/                 # EF Core migrations
│   ├── Program.cs                  # Startup configuration
│   ├── appsettings.json
│   └── TodoApp.Api.csproj
│
├── todo-app-web/                   # Angular frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── services/
│   │   │   ├── models/
│   │   │   └── app.component.ts
│   │   └── styles.css
│   ├── angular.json
│   ├── package.json
│   └── tailwind.config.js
│
├── Dockerfile                      # Multi-stage build
├── docker-compose.yml              # PostgreSQL
└── k8s-ee.yaml                     # Platform config
```

---

## :electric_plug: API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Health check endpoint |
| `/api/todos` | GET | List all todos |
| `/api/todos` | POST | Create a new todo |
| `/api/todos/{id}` | PATCH | Update a todo |
| `/api/todos/{id}` | DELETE | Delete a todo |

### Example Requests

```bash
# Create a todo
curl -X POST http://localhost:8080/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn ASP.NET Core"}'

# List all todos
curl http://localhost:8080/api/todos

# Update a todo
curl -X PATCH http://localhost:8080/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Health check
curl http://localhost:8080/api/health
```

---

## :floppy_disk: Database

### Entity Framework Core Model

**Todo** entity:

```csharp
public class Todo
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Required]
    [MaxLength(500)]
    public string Title { get; set; } = string.Empty;

    public bool Completed { get; set; } = false;

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
}
```

| Column | Type | Description |
|--------|------|-------------|
| Id | int | Auto-increment primary key |
| Title | varchar(500) | Todo title (required) |
| Completed | boolean | Completion status (default: false) |
| CreatedAt | timestamp | Creation time (UTC) |
| UpdatedAt | timestamp | Last update time (UTC) |

### DbContext

```csharp
public class AppDbContext : DbContext
{
    public DbSet<Todo> Todos { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseNpgsql(connectionString);
    }
}
```

### EF Core Migrations

```bash
# Create a new migration
dotnet ef migrations add MigrationName

# Apply migrations
dotnet ef database update

# List migrations
dotnet ef migrations list
```

See [[Database-Migrations]] for more migration patterns.

---

## :page_facing_up: Configuration

### k8s-ee.yaml

```yaml
projectId: todo-app-dotnet

app:
  port: 8080
  healthPath: /api/health

databases:
  postgresql: true
```

See [[Configuration-Reference]] for all available options.

### appsettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=tododb;Username=postgres;Password=postgres"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Auto-generated in k8s-ee |
| `ASPNETCORE_URLS` | Server URLs | http://+:8080 |

---

## :test_tube: Testing

```bash
# Run backend tests
cd TodoApp.Api
dotnet test

# Run frontend tests
cd todo-app-web
npm test
```

---

## :rotating_light: Troubleshooting

| Issue | Solution |
|-------|----------|
| Database connection fails | Ensure PostgreSQL is running: `docker compose ps` |
| Port 8080 already in use | Change `ASPNETCORE_URLS` or stop conflicting services |
| EF migrations fail | Check connection string and run `dotnet ef database update` |
| Angular build fails | Ensure Node.js 22+ is installed: `node -v` |

See [[Database-Issues]] and [[Quick-Diagnosis]] for more help.

---

## :link: Related Pages

- [[Demo-Applications]] - All demo applications overview
- [[Platform Demo\|Demo-App-Platform]] - Advanced demo with full features
- [[Java Vue Demo\|Demo-App-Java-Vue]] - Similar complexity with Java stack
- [[Configuration-Reference]] - Complete k8s-ee.yaml schema
- [[Database-Setup]] - Database configuration details
