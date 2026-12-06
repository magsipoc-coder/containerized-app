# Containerized Web Application: Task Manager

**Course:** Platform Technologies (BSIT 2__)  
**Group No.:** ___  
**Members:** (full names here)

## Description
A simple task manager (add, complete, delete tasks) built as a 3-container application using Docker Compose.

## Architecture
| Container | Image / Build | Role | Network |
|-----------|---------------|------|---------|
| frontend | nginx:alpine (custom) | Serves the UI, reverse-proxies `/api` to backend | frontend-net |
| backend | node:20-alpine (custom) | Express REST API | frontend-net, backend-net |
| db | postgres:16-alpine | Stores tasks | backend-net |

- The database is only reachable from the backend (isolated `backend-net`).
- Data persists in the named volume `db_data`.
- Configuration uses environment variables from `.env`.
- The database has a healthcheck; the backend waits until it is healthy.

## Requirements
Docker and Docker Compose.

## How to Run
```bash
cp .env.example .env      # edit the values if you want
docker compose up -d --build
```
Open http://localhost:8080

## Useful Commands
```bash
docker compose ps             # check status
docker compose logs -f        # view logs
docker compose down           # stop containers (data is kept)
docker compose down -v        # stop and delete the data volume
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/health | Health check |
| GET | /api/tasks | List tasks |
| POST | /api/tasks | Create task `{ "title": "..." }` |
| PUT | /api/tasks/:id | Toggle done |
| DELETE | /api/tasks/:id | Delete task |

## Screenshots
(Add screenshots of `docker compose ps` and the running app here.)

## Contributions
| Member | Contribution |
|--------|--------------|
| | |
