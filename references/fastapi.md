# FastAPI Architecture & Native Batteries

Keep FastAPI slices flat and expressive. Avoid turning `Depends()` into a multi-layer `composition.py` pyramid.

## Structure & Routing

* **Domain slices & root plumbing:** Organize by domain (`models.py`, `domain.py`, `service.py`, `routes.py`; split `schemas.py` only if `routes.py` exceeds ~350 lines). Keep transversal app plumbing (`lifespan`, stdlib JSON logging, global RFC 7807 handlers) in `main.py` or flat `logging.py`/`errors.py` at app root.
* **Router configuration & opt-out root security:** Declare `prefix`, `tags`, and shared `dependencies=[Depends(...)]` on `APIRouter(...)` itself. Mount feature routers under a root `protected_router = APIRouter(dependencies=[Depends(get_current_user), Depends(require_csrf_on_unsafe_methods)])` in `main.py` and keep only explicit public routes (`/health`, `/login`, `/register`) outside it so new modules inherit auth + CSRF automatically.
* **One operation per function:** Define separate functions per HTTP method (`@router.get`, `@router.post`) rather than multiplexing via `@router.api_route`.
* **Thin routes, plain functions:** Routes parse HTTP inputs, enforce auth/IDOR, call `async def` functions in `service.py`, and return typed models. Avoid stateless `XService` wrapper classes.

## Dependency Injection & Lifecycle

* **Always use `Annotated` aliases:** Define reusable type aliases (`SessionDep = Annotated[AsyncSession, Depends(get_session)]`, `CurrentUserDep = Annotated[User, Depends(get_current_user)]`) instead of `= Depends(...)` default arguments.
* **`yield` scopes:** Use `Depends(fn)` (default `scope="request"`) for cleanup after response; use `scope="function"` when cleanup must run before sending the response.
* **No class dependencies:** Avoid `Annotated[PaginationParams, Depends()]` on classes with `__init__`. Either declare query parameters directly via `Annotated` or use a simple dependency function returning a `@dataclass`.
* **Shared clients:** Manage DB engines, Valkey pools, and `httpx.AsyncClient` via the `lifespan` async context manager.

## Contracts, Performance & Persistence

* **Return types over `response_model`:** Annotate endpoints with their Pydantic v2 return type (`-> OrderResponse`) so Pydantic validates, filters sensitive fields, and serializes in Rust. Use `response_model=` only when the internal return type differs from the public schema.
* **Modern Pydantic v2:**
  * **Never** use Ellipsis (`...`) as a default in `Field(...)` or `Query(...)` (`Field(gt=0)` suffices).
  * **Never** define trivial `RootModel` wrappers (`class TagList(RootModel[list[str]])`); annotate directly with `Annotated[list[str], Field(max_length=20)]`.
* **Deprecated responses:** Never use `ORJSONResponse` or `UJSONResponse`; rely on typed Pydantic returns.
* **Streaming & Blocking I/O:** Use `EventSourceResponse` (`fastapi.sse`) + `yield` (`ServerSentEvent`) for SSE; subclass `StreamingResponse` with `media_type` for byte streams. Offload blocking sync work with `asyncer.asyncify` or `anyio.to_thread.run_sync`, and use `httpx` instead of `requests`.
* **Database:** Use `SQLModel` for simple Scope S CRUDs or SQLAlchemy 2.0 `Mapped[...]` when advanced Postgres constraints/locking are required. Never wrap either in a `RepositoryPort`.
* **Sanitized Errors & Structured Logging:**
  * Override `RequestValidationError` (return sanitized RFC 7807 with field `loc` only — never echo raw `ctx`/`input`/`msg`), `StarletteHTTPException`, and unhandled `Exception` alongside `DomainError`.
  * Log `internal_message`, validation context, and tracebacks via stdlib JSON logging (`ContextVar` `request_id` in HTTP middleware + sensitive-key redaction), returning only safe `public_detail` to clients.
