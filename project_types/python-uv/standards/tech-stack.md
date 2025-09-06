# Tech Stack

## Context

Global tech stack defaults for Python projects using `uv`, overridable in project-specific `.agent-os/product/tech-stack.md`.

- Runtime: Python 3.12+
- Package/Env Manager: uv
- App Framework (API): FastAPI 0.115+
- ASGI Server: uvicorn
- Task Runner: uvx
- Database: PostgreSQL 17+
- ORM: SQLAlchemy 2.0+ with Alembic
- Validation: Pydantic 2+
- Background Jobs: Celery or RQ (optional)
- Caching: Redis
- Testing: pytest + httpx
- Linting & Formatting: ruff, black, isort, mypy (optional)
- Docs: OpenAPI via FastAPI
- Observability: Prometheus + OpenTelemetry
- Containerization: Docker/Podman
- Application Hosting: Hetzner Cloud
- CDN: Cloudflare (if needed)
- CI/CD Platform: GitHub Actions
- CI/CD Trigger: Push to main/staging branches
- Production Environment: main branch
- Staging Environment: staging branch

