# On-Demand Code Review & Audit Protocol (Report-First)

Operate **report-first**: deliver concrete findings before editing code. Evaluate design directly — never invent custom AST style-policing scripts.

*(For deep OWASP, auth/CSRF, RFC 7807, JSON logging, multi-tenancy/RLS, or Outbox reviews, also load `python-web-security`.)*

## Review Pass (Check in Order)

### 1. Correctness & Boundaries (Critical)
* **Boundary validation & numeric types:** Inputs validate bounds (non-empty strings, pagination limits); money uses `Decimal` or integer minor units, never `float`.
* **Ownership & authz:** Endpoints accepting a resource ID verify ownership or permission before returning or mutating data.
* **Transactions & locks:** Do not hold DB row locks (`select_for_update`) across external network calls; dispatch background tasks strictly after commit (`transaction.on_commit` in Django).

### 2. Bloat & Overengineering (Delete / Collapse)
* **Deletion Test:** Flag `RepositoryPort`, `UnitOfWork`, `TransactionManager`, or `Clock` Protocols, and stateless `Service` classes that just forward ORM calls.
* **Seam discipline:** Flag any `Protocol` or adapter with one real implementation (or existing only for an `InMemoryRepository` fake).
* **Over-fragmentation:** Flag hexagonal folder trees (`ports/`, `dtos/`, `infrastructure/`, `composition.py`) on 1–3 workflow slices, or artificial micro-helpers splitting cohesive logic.
* **Dead flexibility & governance bloat:** Flag unused params/deps, speculative flags, placeholder flows, custom AST style scripts, `AGENTS.md > 60` lines, `tach.toml` on `<= 3` domains, or line-by-line doc paraphrases.

### 3. Framework Idioms & Performance
* **Battery bypass:** Flag code reimplementing `stdlib` or native framework features (`Provide`/`SQLAlchemyPlugin`/`Channels`/`Store`, `Annotated` `Depends`/`lifespan`, Django `QuerySet`/Forms/`transaction.atomic`).
* **FastAPI:** Flag `ORJSONResponse`/`UJSONResponse`, `Field(...)` Ellipsis defaults, trivial `RootModel`, class `Depends()`, and raw ORM returns without Pydantic return types.
* **Litestar:** Flag sync blocking I/O inside `async def` handlers and trivial `SQLAlchemyAsyncRepository` pass-through wrappers.
* **Django:** Flag `basedpyright`-only configs missing `mypy --strict + django-stubs`, N+1 queries missing `select_related`/`prefetch_related`, QuerySets evaluated in loops, `.count()` instead of `.exists()`, or SQLAlchemy over Django ORM.

## Output Format

Group findings strictly in this order, citing `file:line` (or symbol) and the smallest fix/deletion:

1. **Critical (Correctness & Boundaries)**
2. **Bloat & Overengineering (Delete / Collapse)**
3. **Framework Idioms & Maintainability**
