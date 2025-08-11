# architecture_flow.md

> **Sprint 1 — Slab.ai**
>
> This file documents the architecture flow for Sprint 1 and is intended to be committed to the repository as `architecture_flow.md`. Use this as the primary guide for developers to implement the MVP backbone (auth, upload, processing, persistence, and a simple frontend).

---

## Table of contents
1. [Overview](#overview)
2. [High-level architecture diagram](#high-level-architecture-diagram)
3. [Component responsibilities](#component-responsibilities)
4. [Data flow — step by step](#data-flow---step-by-step)
5. [API design & examples](#api-design--examples)
6. [Database schema (example)](#database-schema-example)
7. [Environment variables & .env.example](#environment-variables--envexample)
8. [Local dev & Docker Compose setup (example)](#local-dev--docker-compose-setup-example)
9. [CI/CD (GitHub Actions) example](#cicd-github-actions-example)
10. [Security considerations](#security-considerations)
11. [Testing strategy](#testing-strategy)
12. [Observability & logging](#observability--logging)
13. [Acceptance criteria for Sprint 1](#acceptance-criteria-for-sprint-1)
14. [Next steps / decisions required](#next-steps--decisions-required)

---

## Overview
Sprint 1 goal: deliver a working end-to-end MVP that allows a user to register/login, submit a small file or text payload for processing, observe processing status, and retrieve results. The system is intentionally minimal — single-instance deployment, local storage for uploads/outputs, and a simple worker (in-process or Redis-backed) until we move to horizontal scaling.

This document is implementation-focused: it includes API examples, a sample DB schema, Docker Compose, and a recommended GitHub Actions flow so you can drop this into the repo and use it as `architecture_flow.md`.

---

## High-level architecture diagram

```
[User Browser] --HTTPS--> [Nginx] -->
                       |--> [Frontend (React) static files]
                       |--> /api --> [Backend Service (Express/FastAPI)]
                                      |--> Auth module (JWT)
                                      |--> Controller --> Service --> Worker
                                                       |--> DB (Postgres)
                                                       |--> Storage (local / minio)
```

Optionally representable using Mermaid (if your repo viewer supports it):

```mermaid
flowchart LR
  A[User Browser] -->|HTTPS| B[Nginx]
  B --> C[Frontend (React)]
  B --> D[/api -> Backend (Express / FastAPI)]
  D --> E[(Postgres DB)]
  D --> F[Storage (./uploads or MinIO)]
  D --> G[Worker]
  G --> E
  G --> F
```

---

## Component responsibilities

**Frontend (React / Vite)**
- Pages: `/signup`, `/login`, `/dashboard`
- Interactions: Authenticate, upload file / paste text, submit processing job, poll job status, display results
- Token handling: Prefer httpOnly cookie for refresh/access where possible; if using SPA-only flows, use short-lived access tokens in memory and refresh via refresh token endpoint.

**Backend (Express or FastAPI)**
- Endpoints: auth, job submission, job status/result retrieval
- Auth middleware: validate JWT, attach `userId` to requests
- Task orchestration: create task record, save file, enqueue task for worker

**Worker**
- Minimal MVP: either in-process background job or separate process reading a Redis queue
- Responsibilities: perform processing logic (placeholder in Sprint 1), write outputs, update DB task status

**Database (Postgres)**
- Stores users, tasks, and simple audit logs
- Local for Sprint 1; later migrated to managed DB

**Storage**
- Local file system (`./uploads`, `./outputs`) for Sprint 1
- Clear naming convention: `${taskId}__originalfilename.ext`

---

## Data flow — step by step
1. **Signup** — Client posts `email` + `password` to `/auth/signup`.
   - Server hashes password, inserts user in DB, returns 201.
2. **Login** — Client posts `email` + `password` to `/auth/login`.
   - Server validates password, issues access & refresh tokens (or sets session cookie).
3. **Submit job** — Client posts file or text (multipart/form-data or JSON) to `/api/process` with Authorization header.
   - Backend validates payload, saves file to `./uploads` (if file), creates `task` record with `status=queued`, `user_id`, `input_meta`, and `created_at`.
   - Backend enqueues job (or triggers in-process worker) and returns `{ taskId }` to client.
4. **Processing** — Worker pulls job, reads input from storage or DB, performs processing, writes output file(s) to `./outputs`, updates `task.status = completed` and fills `task.result` (or stores a pointer to output file).
5. **Result retrieval** — Client polls `/api/results/:taskId` or calls a websocket endpoint to know status; once completed, the result is returned or a download link is provided.

---

## API design & examples

### Auth
**POST /auth/signup**
- Body: `{ "email": "user@example.com", "password": "P@ssw0rd" }`
- Responses: `201 Created` on success, `400` on validation error

**POST /auth/login**
- Body: `{ "email": "user@example.com", "password": "P@ssw0rd" }`
- Responses: `200 OK` with `{ accessToken, refreshToken }` or Set-Cookie headers

**POST /auth/refresh**
- Body or cookie: refresh token
- Responses: `200 OK` with new access token

### Processing
**POST /api/process**
- Auth: Bearer access token
- Content-Type: `multipart/form-data` or `application/json` for text
- Request (multipart): `file` field plus optional `meta` JSON
- Response: `202 Accepted` `{ "taskId": "<uuid>" }`

**GET /api/results/:taskId**
- Auth: Bearer access token
- Response: `200 OK` `{ "taskId":"..", "status":"completed|queued|processing|failed", "result": {...} }`

**GET /api/tasks?limit=10&offset=0**
- List recent tasks for the authenticated user

---

## Database schema (example)

### users (Postgres)
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### tasks
```sql
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  status TEXT NOT NULL,
  input_meta JSONB,
  result JSONB,
  output_path TEXT,
  error TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
```

Add simple indexes on `user_id` and `created_at` for lookup.

---

## Environment variables & .env.example
Create `.env.example` at repo root and **do not** commit real secrets.

```
# .env.example
NODE_ENV=development
PORT=4000
DATABASE_URL=postgres://user:password@localhost:5432/slabdb
JWT_SECRET=replace_me_with_random_string
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_SECRET=replace_me_refresh
REFRESH_TOKEN_EXPIRES_IN=7d
UPLOAD_DIR=./uploads
OUTPUT_DIR=./outputs
BCRYPT_SALT_ROUNDS=10
REDIS_URL=redis://localhost:6379
```

---

## Local dev & Docker Compose setup (example)
A minimal `docker-compose.yml` for local development (drop into repo root):

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: slabdb
      POSTGRES_USER: slab
      POSTGRES_PASSWORD: slabpass
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  backend:
    build: ./backend
    env_file: .env
    depends_on:
      - postgres
      - redis
    ports:
      - "4000:4000"
    volumes:
      - ./backend:/usr/src/app
      - ./uploads:/usr/src/app/uploads
      - ./outputs:/usr/src/app/outputs

  frontend:
    build: ./frontend
    env_file: .env
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/usr/src/app

volumes:
  pgdata:
```

**Run locally**:
- create `.env` from `.env.example`
- `docker-compose up --build`

This composes a single dev environment with live code mounts for rapid iteration.

---

## CI/CD (GitHub Actions) example
Create `.github/workflows/ci.yml` — run lint, tests, and build:

```yaml
name: CI
on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: slabdb
          POSTGRES_USER: slab
          POSTGRES_PASSWORD: slabpass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
      - name: Install
        run: |
          cd backend && npm ci
          cd ../frontend && npm ci
      - name: Run tests
        run: |
          cd backend && npm test
          cd ../frontend && npm test
```

Add a `deploy-dev.yml` later that builds containers and pushes to a registry or deploys using SSH for the demo environment.

---

## Security considerations
- **Never commit secrets**. Use `.env` and `.env.example` for guidance.
- **Password hashing**: bcrypt/argon2 with adequate salt rounds.
- **JWT**: short-lived access tokens; use refresh tokens stored in httpOnly secure cookies.
- **Input validation & limits**: validate file types, size (e.g., 5MB), and sanitize metadata.
- **CORS**: restrict origins (frontend dev origin during development, production origin later).
- **Rate limiting**: add simple rate limiting on auth endpoints to reduce brute force risk.

---

## Testing strategy
- **Unit tests**: each service, controller, and util should have unit tests. For Sprint 1 aim for reasonable coverage (not strict percentage) — focus on critical logic (auth, job creation, worker logic).
- **Integration tests**: lightweight tests that run against ephemeral Postgres (GitHub Actions service or Testcontainers) to validate DB integration.
- **E2E smoke test**: use Playwright or Cypress to run a single happy-path test: signup -> login -> submit small input -> wait/poll -> assert result.

---

## Observability & logging
- Structured JSON logging to stdout (winston or pino for Node.js).
- Health endpoint `/healthz` returning OK and a summary of service connections.
- Error reporting: Sentry integration can be added in Sprint 2 if required.

---

## Acceptance criteria for Sprint 1
- [ ] User can sign up and log in (manual or automated test)
- [ ] User can submit a small file or text to `/api/process` and receive a `taskId`
- [ ] Worker processes the job and updates `tasks` with a `completed` status and result
- [ ] User can fetch the result via `/api/results/:taskId`
- [ ] The app can be run locally via `docker-compose up --build` and includes a short demo script in README
- [ ] Basic CI pipeline runs on PRs and executes tests

---

## Next steps / decisions required
- Choose backend language (Node.js vs Python) — I recommend Node.js + Express if your team has JS expertise; otherwise FastAPI is fine.
- Choose DB: Postgres recommended for structured tasks; MongoDB if you prefer a document-first approach.
- Decide whether to implement a Redis-backed queue in Sprint 1 or use a simple in-process worker with graceful shutdown logic.

---

*If you want, I can convert this into a commit-ready file (with exact Dockerfile templates, example `package.json` scripts, and a ready-to-commit `.env.example`). Do you want me to prepare those files now?*

