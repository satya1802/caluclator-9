# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `252dad6` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
This repository is a Quorq-generated project named "caluclator 10" containing two independent apps in one repo: a frontend React 19 single-page app built with Vite, and a backend FastAPI 0.115 service backed by PostgreSQL (SQLite by default locally) via SQLAlchemy and Alembic migrations. The frontend implements the approved screens against seeded sample data and a generated OpenAPI client; the backend currently only exposes a health check and a stub auth/session flow (login, current-user), with every other endpoint scaffolded as a typed placeholder awaiting implementation.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for Vite 6 / React 19 / TypeScript 5.6 toolchain)
- Python 3.12
- pip
- PostgreSQL 16 (required for backend tests and for a non-SQLite deployment; see TESTING.md)
- Docker (optional, for backend/Dockerfile and docker-compose.yml)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository
2. cd frontend && npm install
3. cd backend && pip install -r requirements.txt
4. Copy .env.example to .env and fill in any required values referenced by the app (e.g. DATABASE_URL, ALLOWED_ORIGINS for the backend; VITE_API_BASE_URL, VITE_API_PROJECT_ID for the frontend) rather than hardcoding them
5. Optionally start docker-compose.yml's db service if you want PostgreSQL instead of the default local SQLite file
6. Start the backend: cd backend && uvicorn app.main:app --reload (runs Alembic migrations and seeds users on startup)
7. Start the frontend: cd frontend && npm run dev
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `npm run dev` | Starts the Vite dev server for the React SPA |
| frontend build | `npm run build` | Bundles the app with Vite (does not typecheck) |
| frontend preview | `npm run preview` | Serves the production build locally |
| frontend typecheck | `npm run typecheck` | Runs tsc --noEmit |
| backend dev | `uvicorn app.main:app --reload` | Runs the FastAPI service locally with auto-reload; applies Alembic migrations and seeds users on startup |
| gen:api | `npm run gen:api` | Exports the backend's OpenAPI spec and regenerates the frontend's typed API client (src/api/schema.ts) |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `backend/` | FastAPI service: app code, Alembic migrations, tests, Dockerfile, requirements |
| `backend/app/` | Application entrypoint (main.py), models, schemas, auth, database session, routers package, seed logic |
| `backend/alembic/` | Alembic migration environment and versioned migration scripts |
| `backend/tests/` | Pytest suite: unit/ and integration/ tests, plus shared conftest.py |
| `backend/scripts/` | Utility scripts: export_openapi.py (generates OpenAPI JSON), smoke.py |
| `frontend/` | Vite + React 19 SPA: approved screens running on seeded sample data |
| `frontend/src/` | App source: api client/schema, lib utilities (api, icons, navigate, ui), main.tsx, index.css |
| `frontend/e2e/` | Playwright end-to-end specs and support helpers |
| `.devcontainer/` | VS Code devcontainer configuration |
| `.quorq/` | Quorq platform metadata (handoff.json) |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Pydantic models extend a shared ApiModel base so API JSON uses camelCase while Python code stays snake_case
- One FastAPI router per architecture component that owns endpoints (backend/app/routers/, plus auth.py)
- Unimplemented routes return a typed StubResponse placeholder rather than raising, keeping the service startable and its OpenAPI spec complete
- Database schema is managed exclusively via Alembic migrations (alembic/versions/), never via SQLAlchemy create_all
- Database access is request-scoped via a get_db() dependency yielding one SQLAlchemy Session per request
- Configuration is environment-variable driven with safe local defaults (DATABASE_URL defaults to SQLite, ALLOWED_ORIGINS defaults to the Vite dev origins)
- Frontend API calls go exclusively through the generated client in src/api/client.ts, never raw fetch
- Frontend session token is stored in localStorage and sent as a bearer token ahead of the shared project bearer
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| frontend unit tests | `npm test` | Runs Vitest component tests located beside the components they cover |
| frontend e2e tests | `npm run test:e2e` | Runs Playwright acceptance tests from frontend/e2e; builds/boots the app locally unless E2E_BASE_URL is set |
| install e2e browser | `npm run test:e2e:install` | Installs the Chromium browser Playwright needs |
| backend tests | `pytest` | Runs the backend pytest suite (unit and integration); requires PostgreSQL per TESTING.md |
| backend lint | `ruff check .` | Lints the backend Python code |
| backend format | `ruff format .` | Formats the backend Python code |
| frontend lint | `npm run lint` | Runs ESLint over the frontend app |
| frontend format | `npm run format` | Runs Prettier over the frontend app |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails to start with an error about alembic.ini missing | Ensure alembic.ini and the alembic/ directory sit beside backend/app/ (both are copied into the Docker image); don't move or delete them |
| `pytest` run from backend/ can't import app | pytest.ini sets pythonpath = . for this reason; run pytest from the backend/ directory so that config applies |
| Backend pytest suite fails locally | The test suite expects PostgreSQL rather than the default SQLite file; see TESTING.md and point DATABASE_URL at a running Postgres instance (e.g. via docker-compose.yml's db service) |
| Frontend calls to the API are blocked by CORS | Set the backend's ALLOWED_ORIGINS environment variable (comma-separated) to include the frontend's origin; it defaults only to the local Vite dev server URLs |
| `npm run build` succeeds but the app doesn't actually typecheck | Run `npm run typecheck` (tsc --noEmit) separately, since build does not perform type checking |
<!-- sdlc:auto:end troubleshooting -->
