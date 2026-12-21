# Litestar — Lean Architecture & Native Batteries

Lean into Litestar primitives instead of manual DI containers, custom session factories, or Pub/Sub wrappers.

*(For auth middleware, `CSRFConfig`, `ProblemDetailsConfig`, logging, and Outbox, load `python-web-security`.)*

## Structure & Conventions

* **Domain-clustered layout:** Group handlers, models, pure rules, and service functions by domain (`src/<domain>/models.py`, `domain.py`, `service.py`, `routes.py`), never global horizontal folders (`controllers/`, `dtos/`, `services/`).
* **Cross-module facade (Scope `M/L`):** Keep `routes.py` HTTP-only and expose internal calls via `interfaces.py`.
* **Async-first:** Keep HTTP/WS handlers and I/O `async def` so `granian`/`uvicorn` never block. Offload blocking sync work with `anyio.to_thread.run_sync`.
* **Modern typing:** Use PEP 604 unions (`T | None`) and `from __future__ import annotations` when introspection allows.

## Native Batteries to Use First

* **DI (`Provide` & `State`):** Wire request dependencies via `Provide(...)` on `Router`, `Controller`, or `Litestar`. Store shared pools (DB, Redis/Valkey, HTTPX) on `app.state` via `lifespan`. Avoid external DI containers (`Dishka`) or `composition.py` pyramids in Scope `S`/`M`.
* **Persistence (`advanced-alchemy`):**
  * Use `SQLAlchemyPlugin` (`SQLAlchemyAsyncConfig`) for `AsyncSession`, commit/rollback lifecycle, and `db_session` injection.
  * Reuse `UUIDv7AuditBase`/`BigIntAuditBase` and built-in `LimitOffsetPagination`/filters.
  * **Anti-bloat rule:** Skip pass-through `SQLAlchemyAsyncRepository` + `SQLAlchemyAsyncRepositoryService` pairs on trivial 1-query endpoints; never wrap SQLAlchemy in a `RepositoryPort`.
* **Serialization (`msgspec`):** Prefer `msgspec.Struct` (with `Meta(rename="camel")` if needed) or native DTOs over redundant ORM-to-Pydantic mapper layers.
* **Realtime & cache:** Use `ChannelsPlugin` (Redis/Valkey) for WS/SSE fanout and native `RedisStore` for caching/sessions; use `redis.asyncio.Redis` directly for atomic Lua scripts.

## Testing

* Pure rules in `domain.py`: unit test directly with zero mocks.
* Handlers, locks (`SKIP LOCKED`), and Channels: test via `AsyncTestClient` against real Postgres + Redis/Valkey with rollback or isolated keys. Use `Protocol`/`Callable` fakes only for external third-party APIs.
