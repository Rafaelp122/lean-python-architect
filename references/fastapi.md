# FastAPI — Lean Architecture & Native Batteries

Keep FastAPI slices flat and expressive. Avoid turning `Depends()` into a multi-layer `composition.py` pyramid.

*(For root `protected_router`/CSRF, `RequestValidationError`/RFC 7807, JSON logging, and Outbox, load `python-web-security`.)*

## Structure & Routing

* **Domain slices:** Organize by domain (`models.py`, `domain.py`, `service.py`, `routes.py`; split `schemas.py` only when routes grow past ~350 lines). Reserve `interfaces.py` for cross-module calls in Scope `M/L`.
* **Router defaults:** Declare `prefix`, `tags`, and shared `dependencies=[...]` directly on `APIRouter(...)`.
* **One operation per function:** Use separate handlers per HTTP method (`@router.get`, `@router.post`), never `@router.api_route`.
* **Thin routes, plain functions:** Routes parse HTTP inputs, enforce ownership, call `async def` functions in `service.py`, and return typed models. Skip stateless `XService` wrapper classes.

## Dependency Injection & Lifecycle

* **`Annotated` aliases:** Define reusable aliases (`SessionDep = Annotated[AsyncSession, Depends(get_session)]`) instead of `= Depends(...)` defaults.
* **`yield` scopes:** Default `scope="request"` runs teardown after the response is sent; use `Depends(fn, scope="function")` when cleanup must run right after the endpoint returns.
* **No class dependencies:** Avoid `Annotated[Params, Depends()]` on classes with `__init__`. Declare query params via `Annotated` or return a `@dataclass` from a dependency function.
* **Shared clients:** Manage DB engines, Redis/Valkey pools, and `httpx.AsyncClient` inside `lifespan`.

## Contracts, Performance & Persistence

* **Return types over `response_model`:** Annotate endpoints with Pydantic v2 return types (`-> OrderResponse`) so Pydantic validates, filters fields, and serializes in Rust. Use `response_model=` only when internal and public shapes differ.
* **Modern Pydantic v2:** Never use `Field(...)` Ellipsis defaults (`Field(gt=0)` suffices), trivial `RootModel` wrappers (`Annotated[list[str], Field(max_length=20)]` suffices), or deprecated `ORJSONResponse`/`UJSONResponse`.
* **Streaming & blocking I/O:** Use `EventSourceResponse` (`fastapi.sse`) + `ServerSentEvent` for SSE and `StreamingResponse` for bytes. Offload sync blocking work via `asyncer.asyncify` or `anyio.to_thread.run_sync`; use `httpx` instead of `requests`.
* **Database:** Use `SQLModel` for simple Scope `S` CRUDs or SQLAlchemy 2.0 `Mapped[...]` for complex constraints/locking — never wrap either in a `RepositoryPort`.
