# DewasaClub - Starter Repo (Demo)

This repository is a minimal starter for the DewasaClub project (18+ non-explicit platform).

## Structure
- frontend: React + Vite app (AgeGate, Register stub, Home mock)
- backend: Express server with /api/check-age and /api/register endpoints, and Stripe demo endpoints

## Quickstart (local)
### Backend
1. cd backend
2. cp .env.example .env and fill values
3. npm install
4. npm run dev

### Frontend
1. cd frontend
2. npm install
3. npm run dev

By default frontend runs on port 5173 and expects backend at /api (use a proxy or run backend on same host).

## Notes
- This is a demo starter. Replace in-memory storage with a real database and secure secrets for production.
- Implement proper Stripe webhook signature verification in production.
- Implement stronger age verification (KYC) for alcohol sales.



## Additional (added)
- Dockerfiles for frontend & backend and docker-compose.yml to run frontend, backend, and Postgres locally.
- infra/schema.sql contains basic SQL to initialize Postgres.
- Admin demo page and admin endpoints added.
- Stripe webhook now verifies signature when STRIPE_WEBHOOK_SECRET is provided (recommended in production).
- Basic unit test (jest) for calculateAge and GitHub Actions CI workflow added.


## Production-ready additions
- DB connection using node-postgres (pg) in backend/src/db.js and auto-run migrations from infra/schema.sql.
- Admin endpoints and admin UI (demo token-based).
- Docker Compose override and .env.production.example for quick local deploy with Postgres.
- Security: helmet, rate limiting; improved webhook handling and OpenAPI doc at /docs/api.yaml.
- Deployment templates: render.yaml and Procfile.

### Run with Docker Compose (local dev)
1. Copy .env.production.example to backend/.env and set any secrets.
2. docker-compose up --build
3. Frontend available at http://localhost:5173, backend at http://localhost:3000

### Notes
- The migrations runner executes infra/schema.sql on startup. For production use a migration tool (Flyway, Liquibase, Knex, etc.).
- Replace demo admin token with real auth and role checks.
