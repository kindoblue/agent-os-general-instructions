# Tech Stack

## Context

Global tech stack defaults for Jakarta EE projects on JBoss EAP, overridable in project-specific `.agent-os/product/tech-stack.md`.

- App Platform: Jakarta EE 10 (JAX-RS, CDI, JPA)
- Application Server: JBoss EAP 8
- Language: Java 17+ (EAP 8 compatible)
- Build Tool: Maven (multi-module optional)
- REST: JAX-RS (Jakarta RESTful Web Services)
- Dependency Injection: CDI
- JSON: JSON-B (or Jackson if required)
- Persistence: JPA (Hibernate as provider)
- Database: PostgreSQL 17+
- Migrations: Flyway or Liquibase
- Messaging: JMS (ActiveMQ Artemis) or Kafka (via adapters)
- Transactions: JTA
- Testing: JUnit 5, Arquillian (optional), REST Assured
- Packaging: WAR or EAR (EAR for multi-module enterprise deployments)
- Observability: MicroProfile Metrics/OpenTelemetry (where supported)
- Config: MicroProfile Config (if available) or server-config
- Application Hosting: Hetzner Cloud (VM with EAP 8)
- CDN: Cloudflare (if needed)
- CI/CD Platform: GitHub Actions
- CI/CD Trigger: Push to main/staging branches
- Production Environment: main branch
- Staging Environment: staging branch

