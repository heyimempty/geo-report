# Geo Report

Geographic issue reporting web app with a React frontend, a Go backend and JWT authentication (academic group project). Citizens report local problems such as potholes, broken street lights or flooding by pinning them on a map. Authorities and administrators then review and update the status of each report.

## Features

- Registration and login with JWT-based authentication; passwords are hashed with Argon2id.
- Password reset by email (a new password is sent to the user's address).
- Three roles: User, Authority and Admin.
- Reports with a name, description, type, latitude and longitude, and attached photos.
- Report statuses: Pending, In Progress, Completed and Rejected. Default report types include Pothole, Street Light Outage, Traffic Signal Issue, Road Debris, Flooding, Sign Damage and Overgrown Vegetation.
- Map view (Leaflet), dashboards with charts of reports by status and type, and an authority dashboard.
- Admin screens for users, report types, areas and issues.
- English and Portuguese user interface (i18next).
- REST API under `/api/v1` with Swagger documentation.

## Tech stack

- Frontend: React 18, React Router, Bootstrap and MUI, Leaflet, Chart.js, i18next
- Backend: Go 1.22, Gin, GORM, JWT
- Database: PostgreSQL with PostGIS
- Docker Compose with an nginx reverse proxy

## Project layout

```
.
├─ backend/                 # Go API
│  ├─ main.go               # routes and server start
│  ├─ controller/           # HTTP handlers
│  ├─ service/              # business logic and JWT
│  ├─ repository/           # database access (GORM)
│  ├─ model/ dto/           # data models and request/response types
│  ├─ middleware/           # JWT auth middleware
│  ├─ utils/                # Argon2id, email, distance helpers
│  └─ docs/                 # generated Swagger files
├─ frontend/                # React app
│  └─ src/components/       # user, authority and admin screens
├─ nginx/nginx.conf         # proxies /api/v1 to the backend and / to the frontend
├─ docker-compose.yml       # local stack
├─ docker-compose-build.yml
└─ docker-compose-deploy.yml
```

## Configuration

Create a `.env` file in the repository root. It is read by Docker Compose and by the backend. Do not commit it. Variable names:

- Database: `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` (use `postgres` as `DB_HOST` with Docker Compose)
- Auth: `JWT_PRIVATE_KEY`, `TOKEN_TTL`
- Password-reset email: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`
- Frontend build: `REACT_APP_API_URL` (the public URL of the API, for example the nginx address followed by `/api/v1`)

The `docker-compose-build.yml` and `docker-compose-deploy.yml` files tag images with `${DOCKER_USERNAME}`. They are not needed for a local run.

## Run locally with Docker Compose

Requirements: Docker with Compose.

```bash
docker compose up --build
```

This starts PostgreSQL/PostGIS, the backend, the frontend and nginx. The database tables, roles, report statuses and report types are created on the first backend start.

- App through nginx: <http://localhost>
- Frontend directly: <http://localhost:3000>
- Backend directly: <http://localhost:8080> (Swagger UI at `/swagger/index.html`)

## Run the backend tests

```bash
cd backend
go test ./...
```

## Authors

- Gil Silva
- Beatriz Leite
- Nuno Moutinho
