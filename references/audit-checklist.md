# On-Demand Code Review & Audit Protocol (Report-First)

Operate **report-first**: inspect the code or diff and deliver concrete findings before making edits. Do not invent custom AST scripts; evaluate design and correctness directly.

## Review Pass (Check in Order)

### 1. Trust Boundaries, Security & Data Integrity (Critical)
* **Anti-IDOR / Authz:** Every endpoint accepting a resource ID verifies ownership or role permission (`order.owner_id == current_user.id`) before returning or mutating data.
* **Input & Financial Types:** Boundaries validate bounds (`limit` `ge=1, le=100`; non-empty strings); monetary values use `Decimal` or integer minor units (`cents`), never `float`.
* **Concurrency & Transactions:**
  * No DB row locks (`select_for_update`) held across external network calls.
  * Background tasks dispatched inside `transaction.on_commit(...)` (Django) or strictly after DB `commit()` (Litestar/FastAPI).
  * Large Postgres migrations use `AddIndexConcurrently`, `lock_timeout`, `apps.get_model()`, and bounded PK-range backfills.
* **Error Context:** Exceptions include both offending value and expected shape/state; HTTP transport errors (`HTTPException`) stay at the route layer rather than inside pure domain logic.

### 2. Overengineering & Bloat (What to Delete)
* **Deletion Test:** Flag any `RepositoryPort`, `UnitOfWork` Protocol, `TransactionManager` Protocol, `Clock` Protocol, or `Service` class that merely forwards calls to the ORM or framework.
* **Seam Discipline:** Flag any `Protocol` or adapter with only one real implementation (or existing solely to support an `InMemoryRepository` fake of Postgres/ORM).
* **Over-fragmentation:** Flag 5–6 layer folder trees (`ports/`, `dtos/`, `infrastructure/`, `composition.py`) for simple 1–3 workflow modules, or artificial micro-helpers splitting cohesive logic.
* **Dead Flexibility & Fake Domain Flows:** Flag unused injected dependencies/query params (e.g. `pagination` on a `GET /{id}` route), speculative flags, or placeholder integrations.

### 3. Framework Idioms & Performance
* **Stdlib / Framework Bypass:** Code reimplementing `stdlib` or native framework features (`Channels`/`Store`/`SQLAlchemyPlugin` in Litestar; `Annotated` `Depends` / `lifespan` in FastAPI; QuerySets/Forms/`transaction.atomic` in Django).
* **FastAPI specifics:** Flag deprecated `ORJSONResponse`/`UJSONResponse`, `Field(..., ...)` Ellipsis defaults, trivial `RootModel`, class dependencies (`Depends()` on `__init__`), and raw ORM returns without a Pydantic return type.
* **Litestar specifics:** Flag sync blocking I/O inside `async def` handlers and trivial `SQLAlchemyAsyncRepository` wrappers.
* **Django specifics:** Flag N+1 queries missing `select_related`/`prefetch_related`, QuerySets evaluated inside loops, or SQLAlchemy/Repository layers over Django ORM.

## Output Format

Group findings strictly in this order, citing `file:line` (or symbol) and the **smallest fix/deletion**:

1. **Critical (Security, Concurrency & Data Integrity)**
2. **Bloat & Overengineering (Delete / Collapse)**
3. **Framework Idioms & Maintainability**
