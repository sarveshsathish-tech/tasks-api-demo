# Tasks API

A REST API for managing tasks, built with **Spring Boot 3** and **MongoDB**, containerized with Docker Compose.

## Features
- Full CRUD for tasks (`title`, `description`, `done`, `createdAt`)
- Bean Validation on request bodies (e.g. title required, max 140 chars)
- Layered design: controller → service → Spring Data repository
- Custom `NotFoundException` for missing resources
- Spring Boot Actuator health/info endpoints
- Config via environment variables / `.env` (no secrets in source)

## Tech stack
Java 17 · Spring Boot 3.5 (Web, Validation, Data MongoDB, Actuator) · MongoDB 7 · Docker / Docker Compose · Maven

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/tasks` | List all tasks |
| GET | `/api/tasks/{id}` | Get one task (404 if missing) |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task (204) |
| GET | `/api/ping` | Liveness check |
| GET | `/actuator/health` | Health check |

## Running locally

**With Docker Compose** (starts MongoDB and the API):
```bash
docker compose up --build
```

**Without Docker** (needs a running MongoDB):
```bash
export MONGO_URI=mongodb://localhost:27017/tasksdb
export MONGO_DB=tasksdb
./mvnw spring-boot:run
```

The API listens on `http://localhost:8080`.

## Example
```bash
curl -X POST localhost:8080/api/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Write README","description":"Document the API"}'
```
