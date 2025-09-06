# Python Style Guide (for Python + uv)

## Naming Conventions
- Modules and variables: snake_case
- Classes: PascalCase
- Constants: UPPER_SNAKE_CASE

## Formatting
- Follow PEP 8 via black
- 88 char line length
- isort for imports

## Typing
- Use type hints (PEP 484) throughout
- Enable mypy where helpful

## FastAPI
- Use Pydantic v2 models for request/response
- Separate routers by domain

## Testing
- pytest with clear test naming `test_<unit>`
