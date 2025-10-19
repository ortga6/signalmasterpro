# SignalMaster — Deploy-ready Repository


## Overview
SignalMaster is a trading signals platform scaffolded with:
- Backend: FastAPI (Python 3.11)
- Frontend: React + Vite + TypeScript + Tailwind
- Database: Postgres (container)
- Orchestration: Docker & docker-compose
- CI/CD: GitHub Actions workflow template (build + push to Docker Hub)

## Quick local (Docker) run
1. Copy `.env.example` to `.env` and edit values.
2. Build & run:
   ```bash
   docker-compose up --build -d
   ```
3. Backend API: http://localhost:8000/api/v1/health
4. Frontend: http://localhost:3000

## To create GitHub repo and push
```bash
git init
git add .
git commit -m "Initial SignalMaster deploy-ready scaffold"
# create repo on GitHub web UI or use gh CLI
gh repo create your-username/SignalMaster --public --source=. --remote=origin
git push -u origin main
```

## CI/CD (GitHub Actions)
The workflow `ci-cd.yml` builds backend and frontend Docker images and pushes to Docker Hub.
You must configure these repository secrets in GitHub: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`.

## VPS deploy (simple)
1. Copy project to VPS (git clone)
2. Install Docker & Docker Compose
3. Start with `docker-compose up -d --build`

## Notes
- Replace placeholder secret values in `.env.example` before production.
- Add real JWT secret, TLS (via reverse proxy), and monitoring for production.
