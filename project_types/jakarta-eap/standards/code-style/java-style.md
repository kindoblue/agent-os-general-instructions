# Java Style Guide (Jakarta EE 10 on JBoss EAP 8)

## Environment
- JDK: 21 (LTS)
- Formatter: Spotless (google-java-format)
- Build: Maven

## Formatting
- Indentation: 2 spaces, no tabs
- Follow Spotless defaults (google-java-format); do not override rules
- Line length: 100 columns (formatter handles wrapping)
- Braces: K&R style with `else` on same line as closing brace
- One top-level class per file

## Imports
- No wildcard imports (`*`); import only what you use
- Order: regular imports, then static imports
- Alphabetical within each import group

## Naming
- Packages: lowercase dot-separated (e.g., `com.example.customer.api`)
- Classes/Interfaces/Enums/Annotations: PascalCase (e.g., `CustomerService`)
- Methods/Variables: camelCase (e.g., `findAll`, `retryCount`)
- Constants: UPPER_SNAKE_CASE (e.g., `MAX_RETRY_COUNT`)
- Records: PascalCase (e.g., `UserDto`)

## Language Features (Java 21)
- Prefer `record` for simple immutable DTOs/value carriers
- Consider `sealed` hierarchies for controlled polymorphism
- Use switch expressions and pattern matching where it improves clarity
- Use `var` sparingly, only when the initializer makes the type obvious
- Prefer `Optional` only for return types, not for fields or parameters

## Annotations & DI
- Place annotations on the line above declarations; one per line when multiple
- Use CDI for injection; prefer constructor injection over field injection
- Transaction boundaries with JTA (`@Transactional`) at the application/service layer

## Exceptions
- Use unchecked exceptions for business rules; map them to HTTP responses via ExceptionMapper
- Include actionable messages; avoid swallowing exceptions

## Logging
- Use `org.jboss.logging.Logger`
- Define logger as `private static final Logger LOG = Logger.getLogger(ClassName.class);`
- Log at appropriate levels (debug/info/warn/error); never log sensitive data

## REST (JAX-RS)
- Resource classes small and cohesive; delegate to application services
- Use request/response DTOs; avoid exposing entities directly
- Validate inputs; return meaningful status codes and error bodies

## Persistence (JPA)
- Entities: minimal behavior; prefer repositories/DAO for data access
- Avoid bidirectional relationships unless necessary; define owners clearly
- Use Hibernate features conservatively for portability; ensure EAP compatibility

## Testing
- Unit tests: JUnit 5; method names describe behavior
- REST: REST Assured for endpoint tests
- Prefer deterministic tests; avoid container-coupled tests unless using Arquillian intentionally

## Spotless Usage
- Check: `mvn spotless:check`
- Apply: `mvn spotless:apply`

## Commit Hygiene
- Keep commits small and focused; format before committing
- Run tests locally; avoid committing failing tests unless practicing TDD with clear intent
