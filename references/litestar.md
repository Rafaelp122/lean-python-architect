# Litestar Architecture & Native Batteries

Lean into Litestar's built-in primitives instead of assembling manual DI containers, custom session factories, or WebSocket connection managers.

## Structure & Conventions

* **Domain-clustered layout:** Group controllers/handlers, models, pure domain rules, and functions by business domain (e.g. `src/tickets/models.py`, `domain.py`, `service.py`, `routes.py`), never horizontal global folders (`controllers/`, `dtos/`, `services/`).
* **Async-first:** Keep all HTTP/WS handlers and I/O `async def` so ASGI servers like `granian` or `uvicorn` never block the event loop. Offload unavoidable blocking calls explicitly (`anyio.to_thread.run_sync`).
* **Modern typing:** Use `from __future__ import annotations` (when runtime introspection permits) and PEP 604 unions (`T | None`).

## Native Batteries to Use First

* **Dependency Injection (`Provide` & `State`):** Wire request dependencies directly via `Provide(...)` on the `Router`, `Controller`, or `Litestar` app, and store shared pools (Valkey, HTTPX) on `app.state` via `lifespan`. **Do not** add external DI containers (`Dishka`) or multi-hundred-line `composition.py` factories in Scope S/M.
* **Persistence (`advanced-alchemy`):**
  * Use `SQLAlchemyPlugin` (`SQLAlchemyAsyncConfig`) to manage `AsyncSession`, commit/rollback lifecycle, and `db_session` injection automatically.
  * Reuse `advanced-alchemy` mixins (`UUIDv7AuditBase`, `BigIntAuditBase`) and built-in `LimitOffsetPagination` / filters.
  * **Anti-bloat rule:** Do **not** wrap every model in a pass-through `SQLAlchemyAsyncRepository` + `SQLAlchemyAsyncRepositoryService` pair for trivial 1-query endpoints. Use repository/service subclasses only when encapsulating nontrivial reusable queries/filters — and never hide SQLAlchemy behind a separate `Protocol` (`RepositoryPort`).
* **Serialization & Contracts (`msgspec`):** Prefer `msgspec.Struct` (with `Meta(rename="camel")` if the client requires camelCase) or Litestar native DTOs over duplicating ORM-to-Pydantic mapper classes.
* **Realtime & State (`Channels` & `Store`):**
  * Use Litestar's `ChannelsPlugin` (backed by Valkey/Redis) for WebSocket and SSE fanout instead of writing a custom Pub/Sub broker wrapper.
  * Use Litestar's native `Store` (`RedisStore` / Valkey) for caching, rate limiting, and sessions.
* **Errors:** Map domain exceptions cleanly with `exception_handlers` on `Litestar(...)` using RFC 7807 / structured problem payloads, including the offending value and expected state.

## Testing

* Pure rules in `domain.py`: unit test directly with zero mocks.
* Handlers, `SELECT ... FOR UPDATE SKIP LOCKED`, Valkey ZSETs, and Channels WS streams: test via `AsyncTestClient` against real Postgres + Valkey containers with transaction rollback or isolated keys. Use `Protocol`/`Callable` fakes **only** for external third-party APIs.
