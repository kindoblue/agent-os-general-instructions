# Tech Stack

## Context

Global tech stack defaults for Quarkus projects, overridable in project-specific `.agent-os/product/tech-stack.md`.

- App Framework: Quarkus 3.9+
- Language: Java 21 (LTS)
- Build Tool: Maven or Gradle (Maven default)
- REST: JAX-RS (RESTEasy Reactive)
- JSON: Jackson
- Persistence: Hibernate ORM with Panache
- Database: PostgreSQL 17+
- Migrations: Flyway
- Caching: Caffeine or Redis
- Messaging: Kafka (SmallRye Reactive Messaging)
- Testing: JUnit 5, REST Assured
- Native Images: GraalVM Native Build Tools (optional)
- Containerization: Jib or Dockerfile (Quarkus container-image)
- Observability: Micrometer + OpenTelemetry
- Config: MicroProfile Config
- Architecture: Hexagonal (Ports & Adapters)
- Module Structure: Maven multi-module (domain, application, adapter-*)
- Application Hosting: Hetzner Cloud
- CDN: Cloudflare (if needed)
- CI/CD Platform: GitHub Actions
- CI/CD Trigger: Push to main/staging branches
- Production Environment: main branch
- Staging Environment: staging branch

