# AI-Powered Study Coach

A full-stack web application that helps students and self-learners manage study sessions, track productivity, and receive intelligent rule-based recommendations to improve study habits.

## Features

- **Pomodoro Timer** — configurable focus/break intervals with automatic session recording
- **Task Management** — create, update, and complete study tasks by subject and topic
- **Analytics** — bar charts for daily/weekly study time and a productive-hours heatmap
- **AI Recommendations** — rule-based suggestions for optimal study time, consistency, and breaks
- **JWT Authentication** — secure, stateless auth with 24-hour token expiry

---

## Folder Structure

```
.
├── backend/                  # Node.js / Express REST API
│   ├── src/
│   │   ├── app.js            # Express app factory (no listen call)
│   │   ├── server.js         # HTTP server entry point
│   │   ├── db.js             # MongoDB connection with exponential back-off
│   │   ├── errors/
│   │   │   └── AppError.js   # Application error hierarchy
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js   # JWT verification
│   │   │   ├── errorHandler.js    # Global error handler
│   │   │   └── requestLogger.js   # Request/response logger
│   │   ├── models/
│   │   │   ├── User.js       # Mongoose User schema
│   │   │   ├── Task.js       # Mongoose Task schema
│   │   │   └── Session.js    # Mongoose Session schema
│   │   ├── routes/
│   │   │   ├── auth.js       # POST /auth/register, POST /auth/login
│   │   │   ├── tasks.js      # CRUD /tasks
│   │   │   ├── sessions.js   # GET/POST /sessions
│   │   │   ├── stats.js      # GET /stats
│   │   │   └── recommendations.js  # GET /recommendations
│   │   └── services/
│   │       ├── AuthService.js          # Registration & login logic
│   │       ├── TaskService.js          # Task CRUD with ownership checks
│   │       ├── SessionService.js       # Session creation & filtering
│   │       ├── AnalyticsEngine.js      # Study statistics computation
│   │       └── RecommendationEngine.js # Rule-based recommendations
│   └── tests/
│       ├── unit/             # Property-based & unit tests (Jest + fast-check)
│       └── integration/      # API integration tests (Supertest + MongoDB)
│
├── frontend/                 # React SPA (Vite)
│   └── src/
│       ├── api/
│       │   └── client.js     # Axios instance with auth interceptors
│       ├── context/
│       │   └── AuthContext.jsx  # JWT storage & auth state
│       ├── hooks/
│       │   ├── useTimer.js   # Pomodoro timer state machine
│       │   ├── useSessions.js # Session CRUD + auto-save on timer completion
│       │   └── useApi.js     # Generic fetch wrapper with loading/error state
│       ├── pages/
│       │   ├── Dashboard.jsx # Main single-page layout
│       │   ├── Login.jsx
│       │   └── Register.jsx
│       ├── components/
│       │   ├── Timer/        # PomodoroTimer, TimerDisplay, TimerControls
│       │   ├── Tasks/        # TaskList, TaskItem, TaskForm
│       │   ├── Analytics/    # StudyBarChart, ProductiveHoursGrid
│       │   ├── Recommendations/ # InsightsPanel, RecommendationCard
│       │   └── common/       # Button, ErrorBanner, LoadingSpinner
│       └── utils/
│           └── formatTime.js # MM:SS formatter
│
├── infrastructure/           # Infrastructure notes and guides
├── docker-compose.yml        # Orchestrates frontend, backend, and MongoDB
├── Jenkinsfile               # CI/CD pipeline (Build → Test → Deploy)
└── .env.example              # Required environment variables
```

---

## Setup Instructions

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- [MongoDB](https://www.mongodb.com/) v6 or later (or use Docker Compose)
- [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) (optional, for containerised setup)

### Local Development (without Docker)

**1. Clone the repository and install dependencies**

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

**2. Configure environment variables**

```bash
cp .env.example .env
# Edit .env and set JWT_SECRET to a long random string
```

**3. Start MongoDB** (if not already running)

```bash
mongod --dbpath /data/db
```

**4. Start the backend**

```bash
cd backend
npm start
# API available at http://localhost:3000
```

**5. Start the frontend**

```bash
cd frontend
npm run dev
# App available at http://localhost:5173
```

### Running Tests

```bash
# Backend (Jest)
cd backend
npm test

# Frontend (Vitest)
cd frontend
npm test
```

---

## Docker Setup

The easiest way to run the full stack is with Docker Compose.

**1. Copy and configure environment variables**

```bash
cp .env.example .env
# Set JWT_SECRET and any other values in .env
```

**2. Build and start all services**

```bash
docker-compose up --build
```

| Service  | Host URL                    |
|----------|-----------------------------|
| Frontend | http://localhost:8080        |
| Backend  | http://localhost:3000        |
| MongoDB  | localhost:27017 (internal)  |

**3. Stop services**

```bash
docker-compose down
```

MongoDB data is persisted in the `mongo_data` named volume and survives container restarts. To wipe all data:

```bash
docker-compose down -v
```

---

## Jenkins CI/CD Pipeline

The `Jenkinsfile` at the repo root defines a three-stage declarative pipeline:

| Stage  | What it does |
|--------|--------------|
| Build  | Runs `npm ci` for backend and frontend; builds frontend production assets |
| Test   | Runs Jest (backend) and Vitest (frontend); fails pipeline on any test failure |
| Deploy | Builds Docker images and starts all services with `docker-compose up -d` |

Each stage halts subsequent stages on failure. Pipeline results are reported in the Jenkins post-build section.

**Requirements for the Jenkins agent:**
- Node.js v18+
- Docker and Docker Compose installed on the agent
- `JWT_SECRET` and other secrets injected as Jenkins credentials or environment variables

---

## API Endpoint Reference

All endpoints are prefixed with `/api/v1`. Every response uses the standard JSON envelope:

```json
{
  "success": true,
  "data": { ... },
  "message": "OK"
}
```

Error responses use the same shape with `"success": false` and an appropriate HTTP status code.

### Authentication

| Method | Path                  | Auth | Description                          |
|--------|-----------------------|------|--------------------------------------|
| POST   | `/auth/register`      | No   | Register a new user                  |
| POST   | `/auth/login`         | No   | Log in and receive a JWT             |

**POST `/auth/register`**
```json
// Request body
{ "email": "user@example.com", "password": "password123" }

// 201 Response
{ "success": true, "data": { "token": "<jwt>" }, "message": "User registered successfully" }
```

**POST `/auth/login`**
```json
// Request body
{ "email": "user@example.com", "password": "password123" }

// 200 Response
{ "success": true, "data": { "token": "<jwt>" }, "message": "Login successful" }
```

All protected endpoints require the header:
```
Authorization: Bearer <jwt>
```

---

### Tasks

| Method | Path           | Auth | Description                        |
|--------|----------------|------|------------------------------------|
| GET    | `/tasks`       | Yes  | List all tasks for the current user |
| POST   | `/tasks`       | Yes  | Create a new task                  |
| PUT    | `/tasks/:id`   | Yes  | Update a task (subject, topic, completed) |
| DELETE | `/tasks/:id`   | Yes  | Delete a task                      |

**POST `/tasks`**
```json
// Request body
{ "subject": "Mathematics", "topic": "Calculus" }

// 201 Response
{ "success": true, "data": { "task": { "_id": "...", "subject": "Mathematics", "topic": "Calculus", "completed": false, ... } }, "message": "Task created successfully" }
```

**PUT `/tasks/:id`** — all fields optional
```json
{ "completed": true }
```

---

### Sessions

| Method | Path        | Auth | Description                                      |
|--------|-------------|------|--------------------------------------------------|
| GET    | `/sessions` | Yes  | List sessions; supports `from`, `to`, `subject` query params |
| POST   | `/sessions` | Yes  | Record a new study session                       |

**GET `/sessions`** — query params (all optional):
- `from` — ISO 8601 start date (inclusive)
- `to` — ISO 8601 end date (inclusive)
- `subject` — filter by subject name

**POST `/sessions`**
```json
// Request body
{
  "subject": "Mathematics",
  "startedAt": "2026-04-21T09:00:00.000Z",
  "endedAt": "2026-04-21T09:25:00.000Z",
  "durationMinutes": 25,
  "taskId": "<optional-task-id>"
}
```

---

### Stats

| Method | Path     | Auth | Description                                      |
|--------|----------|------|--------------------------------------------------|
| GET    | `/stats` | Yes  | Get study analytics; supports `from`, `to` query params (default: last 7 days) |

**GET `/stats`** response:
```json
{
  "success": true,
  "data": {
    "stats": {
      "totalMinutes": 150,
      "avgFocusDuration": 25,
      "productiveHours": [
        { "hour": 9, "totalMinutes": 75 },
        { "hour": 14, "totalMinutes": 50 }
      ]
    }
  },
  "message": "Stats retrieved successfully"
}
```

---

### Recommendations

| Method | Path               | Auth | Description                              |
|--------|--------------------|------|------------------------------------------|
| GET    | `/recommendations` | Yes  | Get active rule-based recommendations   |

**GET `/recommendations`** response:
```json
{
  "success": true,
  "data": {
    "recommendations": [
      { "type": "BEST_TIME", "message": "Your most productive study time is around 9:00–10:00." },
      { "type": "CONSISTENCY", "message": "You haven't studied in the last 2 days..." }
    ]
  },
  "message": "Recommendations retrieved successfully"
}
```

Recommendation types: `BEST_TIME`, `CONSISTENCY`, `BREAK`

---

## Environment Variables

See `.env.example` for the full list. Key variables:

| Variable      | Description                                      | Example                              |
|---------------|--------------------------------------------------|--------------------------------------|
| `MONGO_URI`   | MongoDB connection string                        | `mongodb://localhost:27017/study-coach` |
| `JWT_SECRET`  | Secret key for signing JWTs (use a long random string in production) | `supersecretkey` |
| `PORT`        | Port the Express API listens on                  | `3000`                               |
| `CORS_ORIGIN` | Allowed frontend origin for CORS                 | `http://localhost:5173`              |
| `NODE_ENV`    | Application environment                          | `development`                        |
