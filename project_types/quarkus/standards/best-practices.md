# Development Best Practices

## Context

Global development guidelines for Agent OS projects.

<conditional-block context-check="core-principles">
IF this Core Principles section already read in current context:
  SKIP: Re-reading this section
  NOTE: "Using Core Principles already in context"
ELSE:
  READ: The following principles

## Core Principles

### Keep It Simple
- Implement code in the fewest lines possible
- Avoid over-engineering solutions
- Choose straightforward approaches over clever ones

### Optimize for Readability
- Prioritize code clarity over micro-optimizations
- Write self-documenting code with clear variable names
- Add comments for "why" not "what"

### DRY (Don't Repeat Yourself)
- Extract repeated business logic to private methods
- Extract repeated UI markup to reusable components
- Create utility functions for common operations

### File Structure
- Keep files focused on a single responsibility
- Group related functionality together
- Use consistent naming conventions
</conditional-block>

<conditional-block context-check="dependencies" task-condition="choosing-external-library">
IF current task involves choosing an external library:
  IF Dependencies section already read in current context:
    SKIP: Re-reading this section
    NOTE: "Using Dependencies guidelines already in context"
  ELSE:
    READ: The following guidelines
ELSE:
  SKIP: Dependencies section not relevant to current task

## Dependencies

### Choose Libraries Wisely
When adding third-party dependencies:
- Select the most popular and actively maintained option
- Check the library's GitHub repository for:
  - Recent commits (within last 6 months)
  - Active issue resolution
  - Number of stars/downloads
  - Clear documentation
</conditional-block>

## Architecture

### Hexagonal (Ports & Adapters)
- Separate core domain from adapter concerns
- Define ports (interfaces) in `domain`; implement adapters in `adapter-*` modules
- Inbound adapters: REST controllers, messaging consumers
- Outbound adapters: repositories, external services, message producers
- Use dependency inversion: domain depends only on ports
- Prefer constructor injection for ports

### Maven Multi-Module Rules
- Parent POM aggregates: `domain`, `application`, `adapter-*`
- `domain`: zero dependencies on `application` or `adapter-*`
- `application`: depends on `domain`
- `adapter-*`: depends on `application` (and `domain` if needed for types)
- Wiring (beans/config) in adapter modules

### Package Structure (suggested)
- `domain`: entities, value objects, domain services, ports
- `application`: use cases/services orchestrating domain models
- `adapter-persistence`: JPA repositories (Panache), migrations integration
- `adapter-web` (or `adapter-rest`): JAX-RS resources, DTO mappers
- `adapter-messaging`: Kafka consumers/producers
