# Java Vue Demo

A full-stack todo application built with Spring Boot and Vue 3, demonstrating k8s-ephemeral-environments support for the Java ecosystem with MongoDB as the database.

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
| **Repository** | [k8s-ee-demo-java-vue-repo](https://github.com/koder-cat/k8s-ee-demo-java-vue-repo) |
| **Backend** | Spring Boot 3.4.1, Java 21 |
| **Frontend** | Vue 3 (Composition API), Vite, TypeScript |
| **Database** | MongoDB 7 |
| **Build Tool** | Gradle (Kotlin DSL) |
| **Complexity** | Intermediate |

### Key Features

- **Spring Boot 3.4** - Modern Java framework with auto-configuration
- **Java 21** - Latest LTS with virtual threads support
- **Spring Data MongoDB** - Seamless document persistence
- **Vue 3 Composition API** - Modern reactive frontend
- **Bucket4j Rate Limiting** - API throttling out of the box
- **Gradle Kotlin DSL** - Type-safe build configuration

---

## :zap: Quick Start

```bash
# Clone the repository
git clone https://github.com/koder-cat/k8s-ee-demo-java-vue-repo.git
cd k8s-ee-demo-java-vue-repo/todo-app

# Start MongoDB
docker compose up -d

# Terminal 1: Start the backend
cd todo-api
./gradlew bootRun

# Terminal 2: Start the frontend
cd todo-web
npm install
npm run dev
```

The API will be available at `http://localhost:8080` and the web UI at `http://localhost:5173`.

> :bulb: See [[Developer-Onboarding]] for detailed setup instructions.

---

## :gear: Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend                                 │
│                 Vue 3 + Vite + Tailwind CSS                     │
│                  http://localhost:5173 (dev)                    │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Spring Boot 3.x API                           │
│                   http://localhost:8080                         │
├─────────────────────────┬───────────────────────────────────────┤
│    TodoController       │       HealthController                │
│    TodoService          │       Rate Limiting                   │
│    TodoRepository       │       CORS Config                     │
└─────────────────────────┴────────────────┬──────────────────────┘
                                           │
                                           ▼
                                    ┌──────────────┐
                                    │   MongoDB    │
                                    │    :27017    │
                                    └──────────────┘
```

### Project Structure

```
todo-app/
├── todo-api/                       # Spring Boot backend
│   ├── src/main/java/com/example/todoapi/
│   │   ├── TodoApiApplication.java     # Entry point
│   │   ├── controller/
│   │   │   ├── TodoController.java     # REST endpoints
│   │   │   └── HealthController.java   # Health check
│   │   ├── service/
│   │   │   └── TodoService.java        # Business logic
│   │   ├── model/
│   │   │   ├── Todo.java               # MongoDB document
│   │   │   └── dto/                    # DTOs
│   │   ├── repository/
│   │   │   └── TodoRepository.java     # Spring Data MongoDB
│   │   └── config/
│   │       ├── CorsConfig.java
│   │       ├── RateLimitConfig.java    # Bucket4j
│   │       └── GlobalExceptionHandler.java
│   ├── src/main/resources/
│   │   └── application.yml
│   ├── build.gradle.kts                # Gradle Kotlin DSL
│   └── gradlew
│
├── todo-web/                       # Vue 3 frontend
│   ├── src/
│   │   ├── main.ts
│   │   ├── App.vue
│   │   ├── components/
│   │   ├── services/
│   │   └── models/
│   ├── package.json
│   └── vite.config.ts
│
├── Dockerfile                      # Multi-stage build
├── docker-compose.yml              # MongoDB
└── k8s-ee.yaml                     # Platform config
```

---

## :electric_plug: API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Health check with MongoDB status |
| `/api/todos` | GET | List all todos |
| `/api/todos/{id}` | GET | Get a single todo |
| `/api/todos` | POST | Create a new todo |
| `/api/todos/{id}` | PATCH | Update a todo |
| `/api/todos/{id}` | DELETE | Delete a todo |

### Example Requests

```bash
# Create a todo
curl -X POST http://localhost:8080/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Spring Boot"}'

# List all todos
curl http://localhost:8080/api/todos

# Update a todo
curl -X PATCH http://localhost:8080/api/todos/507f1f77bcf86cd799439011 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Health check
curl http://localhost:8080/api/health
```

### Rate Limiting

The API includes Bucket4j rate limiting. Default limits:
- 100 requests per minute per IP
- Returns `429 Too Many Requests` when exceeded

---

## :floppy_disk: Database

### MongoDB Document Model

**todos** collection:

```java
@Document(collection = "todos")
public class Todo {
    @Id
    private String id;              // MongoDB auto-generated ObjectId
    private String title;           // Required
    private boolean completed;      // Default: false
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

| Field | Type | Description |
|-------|------|-------------|
| id | ObjectId | Auto-generated unique ID |
| title | String | Todo title (required) |
| completed | Boolean | Completion status (default: false) |
| createdAt | LocalDateTime | Creation timestamp |
| updatedAt | LocalDateTime | Last update timestamp |

### Spring Data MongoDB Repository

```java
public interface TodoRepository extends MongoRepository<Todo, String> {
    List<Todo> findAllByOrderByCreatedAtDesc();
}
```

---

## :page_facing_up: Configuration

### k8s-ee.yaml

```yaml
projectId: todo-app-java

app:
  port: 8080
  healthPath: /api/health

databases:
  mongodb: true
```

See [[Configuration-Reference]] for all available options.

### application.yml

```yaml
spring:
  data:
    mongodb:
      uri: ${MONGODB_URI:mongodb://localhost:27017/tododb}

server:
  port: ${PORT:8080}
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGODB_URI` | MongoDB connection string | Auto-generated in k8s-ee |
| `PORT` | Server port | 8080 |

---

## :test_tube: Testing

```bash
# Run backend tests
cd todo-api
./gradlew test

# Run frontend tests
cd todo-web
npm test
```

---

## :rotating_light: Troubleshooting

| Issue | Solution |
|-------|----------|
| MongoDB connection fails | Ensure MongoDB is running: `docker compose ps` |
| Port 8080 already in use | Change `server.port` in application.yml |
| Gradle build fails | Ensure Java 21 is installed: `java -version` |
| CORS errors | Check `CorsConfig.java` allows your frontend origin |

See [[Database-Issues]] and [[Quick-Diagnosis]] for more help.

---

## :link: Related Pages

- [[Demo-Applications]] - All demo applications overview
- [[Platform Demo\|Demo-App-Platform]] - Advanced demo with full features
- [[.NET Angular Demo\|Demo-App-Dotnet-Angular]] - Similar complexity with .NET stack
- [[Quick-Start]] - Getting started guide
- [[Configuration-Reference]] - Complete k8s-ee.yaml schema
- [[Database-Setup]] - Database configuration details
