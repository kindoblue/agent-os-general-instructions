# Java Style Guide (for Quarkus)

## Naming Conventions
- Classes: PascalCase (e.g., `UserService`)
- Methods and variables: camelCase (e.g., `findAllUsers`)
- Constants: UPPER_SNAKE_CASE (e.g., `MAX_RETRY_COUNT`)

## Formatting
- 2 spaces indentation
- One class per file
- Keep methods small; prefer early returns

## Annotations
- Place annotations on their own line above declarations
- Order: `@ApplicationScoped`/`@Singleton`, then qualifiers (e.g., `@Transactional`)

## REST Endpoints (JAX-RS)
- Use JAX-RS with RESTEasy Reactive
- Group endpoints by resource
- Return DTOs; avoid leaking entities

## Persistence
- Use Hibernate with Panache entities/repositories
- Prefer repository pattern (`@ApplicationScoped` repositories)

## Testing
- JUnit 5, REST Assured for HTTP
