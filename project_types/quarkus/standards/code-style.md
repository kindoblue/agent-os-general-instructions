# Code Style Guide

## Context

Global code style rules for Agent OS projects.

<conditional-block context-check="general-formatting">
IF this General Formatting section already read in current context:
  SKIP: Re-reading this section
  NOTE: "Using General Formatting rules already in context"
ELSE:
  READ: The following formatting rules

## General Formatting

### Indentation
- Use 2 spaces for indentation (never tabs)
- Match Spotless defaults (Google Java Format) for indentation; do not override
- Maintain consistent indentation throughout files
- Align nested structures for readability

### Naming Conventions
- **Methods and variables (Java)**: Use camelCase (e.g., `findAllUsers`, `retryCount`)
- **Classes**: Use PascalCase (e.g., `UserService`, `PaymentProcessor`)
- **Constants**: Use UPPER_SNAKE_CASE (e.g., `MAX_RETRY_COUNT`)

### String Formatting (Java)
- Use double quotes for strings (e.g., "Hello World")
- Use text blocks for multi-line strings (Java 15+): """..."""
- Prefer `String.format` or `MessageFormat` when needed

### Formatting Tooling (Spotless)
- Use Spotless plugin for automatic formatting
- Enforce Google Java Format or Eclipse (team choice) via Spotless
- Typical Maven tasks: `mvn spotless:apply` and `mvn spotless:check`
- Typical Gradle tasks: `./gradlew spotlessApply` and `./gradlew spotlessCheck`

### Package & Layering Conventions (Hexagonal)
- Modules: `domain`, `application`, `adapter-*`
- Domain layer must not depend on adapter or web packages
- Define ports in `domain`; implement adapters in `adapter-*`
- REST controllers live in `adapter-web` (or `adapter-rest`); map DTOs to domain types
- Persistence lives in `adapter-persistence` using Panache repositories
- Messaging in `adapter-messaging` using SmallRye Reactive Messaging
- Prefer constructor injection for ports and services

### Module Dependencies
- `domain`: no dependency on `application` or `adapter-*`
- `application`: depends on `domain`
- `adapter-*`: depends on `application` (and `domain` for shared types)

### Code Comments
- Add brief comments above non-obvious business logic
- Document complex algorithms or calculations
- Explain the "why" behind implementation choices
- Never remove existing comments unless removing the associated code
- Update comments when modifying code to maintain accuracy
- Keep comments concise and relevant
</conditional-block>

<conditional-block task-condition="html-css-tailwind" context-check="html-css-style">
IF current task involves writing or updating HTML, CSS, or TailwindCSS:
  IF html-style.md AND css-style.md already in context:
    SKIP: Re-reading these files
    NOTE: "Using HTML/CSS style guides already in context"
  ELSE:
    <context_fetcher_strategy>
      IF current agent is Claude Code AND context-fetcher agent exists:
        USE: @agent:context-fetcher
        REQUEST: "Get HTML formatting rules from code-style/html-style.md"
        REQUEST: "Get CSS and TailwindCSS rules from code-style/css-style.md"
        PROCESS: Returned style rules
      ELSE:
        READ the following style guides (only if not already in context):
        - @.agent-os/standards/code-style/html-style.md (if not in context)
        - @.agent-os/standards/code-style/css-style.md (if not in context)
    </context_fetcher_strategy>
ELSE:
  SKIP: HTML/CSS style guides not relevant to current task
</conditional-block>

<conditional-block task-condition="java" context-check="java-style">
IF current task involves writing or updating Java:
  IF javascript-style.md already in context:
    SKIP: Re-reading this file
    NOTE: "Using Java style guide already in context"
  ELSE:
    <context_fetcher_strategy>
      IF current agent is Claude Code AND context-fetcher agent exists:
        USE: @agent:context-fetcher
        REQUEST: "Get Java style rules from code-style/javascript-style.md"
        PROCESS: Returned style rules
      ELSE:
        READ: @.agent-os/standards/code-style/javascript-style.md
    </context_fetcher_strategy>
ELSE:
  SKIP: Java style guide not relevant to current task
</conditional-block>
