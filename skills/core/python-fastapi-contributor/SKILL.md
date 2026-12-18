---
name: python-fastapi-contributor
description: Apply FastAPI-specific structure, dependency injection, lifecycle, and testing conventions on top of the python-contributor workflow.
---

# Python FastAPI Contributor

## First Read

- Load and follow the `python-contributor` skill first. This skill only adds FastAPI specifics; do not skip its workflow, validation, design principles, or artifact rules.

## When to Use

Use this overlay when the user wants:

- implementation or debugging in a FastAPI application
- FastAPI-specific dependency wiring, lifecycle, or endpoint tests
- a structure review of routes, services, and settings

## When Not to Use

Do not use this overlay for:

- plain Python work with no FastAPI surface; use `python-contributor`
- tasks already fully covered by a repo-specific FastAPI overlay

## FastAPI Practices

- **Route dependencies** — use `Depends()` at route boundaries for request-scoped collaborators; use constructor injection for services. Override `app.dependency_overrides` in tests instead of patching module globals.
- **Composition root** — build the app in a factory and load settings once there; avoid import-time settings or side effects.
- **Thin handlers** — keep route handlers to input/output framing; put domain logic in pure, injectable services.
- **Lifespan** — create and close shared resources in the app lifespan; do not open clients at import time.
- **Endpoint tests** — prefer `TestClient` or `httpx.AsyncClient` with `ASGITransport`, override dependencies, and clear overrides between tests. Keep pure service logic in unit tests.

## Companion Skills

- `python-contributor` — required first for the generic Python workflow and validation loop
- `tdd` — for new behavior or regression fixes
- `repository-technical-analysis` — when investigation is needed before implementation
