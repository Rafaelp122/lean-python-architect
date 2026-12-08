---
name: lean-python-architect
description: Use when starting a Python backend project, defining AGENTS.md or repository governance, choosing or auditing module architecture for Litestar, FastAPI, or Django, or refactoring bloated Python abstractions.
---

# Lean Python Architect

**Violating the letter of lean design is violating its spirit.** Python is not Java: modules are namespaces, functions are first-class, and structural typing replaces abstraction trees. Complexity must pay rent at the interface.

**When NOT to use:** Skip for standalone scripts, notebooks, or isolated framework API/syntax questions where no structural, governance, or anti-bloat review decision is involved.

## Decision Ladder (Before Writing Any Code)

Climb in order and stop at the first rung that solves the problem:

1. **YAGNI:** Is this needed for a concrete requirement right now? (Skip speculative flags, future multi-tenancy, or unused extension points.)
2. **Existing codebase:** Does a helper, model method, or pattern already exist here? Search first.
3. **Python `stdlib`:** Can `pathlib`, `StrEnum`, `dataclasses`, `functools`, `itertools`, `contextlib`, or `match/case` do it cleanly?
4. **Framework batteries:** Do Litestar, FastAPI, or Django already provide this natively (DI, session lifecycle, channels, stores, ORM, auth, validation)?
5. **Installed dependencies:** Does `pyproject.toml` already include a library for it?
6. **Minimal complete code:** Write only what is required — **never** cut trust-boundary validation, Anti-IDOR ownership checks, transaction atomicity, sanitized error handling, or structured logging.

## Hard Invariants (Non-Negotiable)

* **Deep over shallow:** Put rich behavior behind a small interface. Apply the **Deletion Test**: if deleting a class, adapter, or layer makes complexity vanish rather than scatter across callers, delete it.
* **Classify dependencies before introducing any `Protocol`:**
  * *In-process* (pure logic): call directly, zero ports.
  * *Local-substitutable* (PostgreSQL, Valkey/Redis, ORM, `transaction.atomic`, local filesystem): use directly and test against real local/container instances with rollback — **never** wrap in `RepositoryPort`, `UnitOfWork` Protocol, or `InMemoryRepository` fakes.
  * *True external / remote-owned* (Stripe, SendGrid, Twilio, S3, LiveKit, external HTTP APIs): inject a small `Protocol` or typed `Callable` at the seam; swap with a named fake in unit tests.
  * *Rule of seams:* one real implementation means a hypothetical seam — do not add a `Protocol` unless real variation or external I/O demands it.
* **Locality over artificial fragmentation:** Keep related flow cohesive. **Never** enforce arbitrary nesting caps (`depth <= 2`) or split 1 readable 35-line function into tiny single-use helpers.
* **Modern Python:** Use `T | None` (PEP 604), `StrEnum`, and `frozen=True` dataclasses/structs.
* **Secure-by-default (opt-out auth & CSRF at the root):** Wire authentication, CSRF on unsafe methods, security headers, structured JSON logging, and sanitized error handlers globally at the app root so new modules inherit protection automatically and public endpoints must explicitly opt out (`exclude_from_auth`, `auth=None`, or an isolated `public_router`). Never rely on per-module opt-in auth/CSRF in Scope M+; keep Anti-IDOR ownership filters (`owner_id` / `for_owner`) and role/BFLA checks explicit per endpoint/action.
* **Contextual logs internally, sanitized errors publicly:** Put **offending value + expected shape/state**, cache keys, and internal IDs inside `internal_message` + server-side logs (`WARNING`/`ERROR`); return **only** safe `public_detail` (e.g. RFC 7807/9457 `application/problem+json`) to clients. Always override raw framework handlers (`ValidationException`/`RequestValidationError`, `HTTPException`/`HttpError`, `CSRF_FAILURE_VIEW`, unhandled `500`) so parser/DB/infra details never leak.
* **Structured JSON logging (`stdlib` first):** Emit JSON logs using `logging` + `json` + `ContextVar` (`request_id`) with recursive key redaction (`password`, `token`, `secret`, `cookie`, `authorization`, `csrf`, `session_id`) and hashed/opaque identifiers for security events. Skip `structlog` unless already required.
* **Real integrations only:** Never build fake/placeholder domain flows (simulated biometrics, stubbed government portals) to look feature-complete.

## Contextual Defaults (Adjust When Justified)

* **Functional core, imperative shell:** Put pure non-I/O rules in `domain.py` and keep I/O orchestration as plain functions in `service.py` (instead of stateless `class XService` + `composition.py`). In Django, simple model invariants may live on `models.py` / `QuerySet` directly.
* **Split by caller and responsibility, not line count alone:** Start with 4–5 flat files (`models.py`, `domain.py`, `service.py`, `routes.py` or standard Django app files). When a module mixes transversal app infrastructure (e.g. auth middleware/guards, session stores) with feature routes or grows past ~350 lines, extract 1–2 flat complementary files inside the slice (`guards.py`, `sessions.py`, `schemas.py`)—especially in Scope M modular monoliths. Never create horizontal layer subfolders (`ports/`, `adapters/`, `use_cases/`) or single-function micro-files.
* **Modular boundaries (`tach`):** Keep Scope S flat; promote to Scope M (`src/modules/<domain>/` + `api.py` + `tach.toml`) when >3 independent domains truly need isolation.
* **Framework data/schema choices:** Choose `SQLModel` vs SQLAlchemy 2.0, `msgspec` vs Pydantic, or `advanced-alchemy` Repository/Service based on query complexity — never as empty pass-through boilerplate.
* **Pragmatic module documentation (decisions over paraphrasing):** For public templates, `Scope M` modules, or non-obvious concurrency/security flows, maintain concise `docs/<slice>.md` (~80–140 lines) covering **decisions, security/concurrency barrier ordering, DB/cache side effects, and trade-offs** (`<= 5`-line snippets max). Skip `docs/` on trivial `Scope S` CRUDs, and **never** paraphrase code line-by-line, duplicate OpenAPI schemas, or add custom `docs_check` scripts.

## Mode Routing (Read Only What Applies)

Load **only** the reference files matching your current task and active framework — never read unused framework references (and skip all three framework files for framework-free Python backends):

* **Starting a project / writing `AGENTS.md` or tooling:** read [references/bootstrap-governance.md](references/bootstrap-governance.md) + the matching framework reference (if any).
* **Designing or coding in a framework:** read **only** the active file — [references/litestar.md](references/litestar.md), [references/fastapi.md](references/fastapi.md), or [references/django.md](references/django.md).
* **Reviewing or auditing code/diffs (report-first):** read [references/audit-checklist.md](references/audit-checklist.md) + the active framework reference (if any).

## Rationalizations & Red Flags

| Excuse | Reality |
| :--- | :--- |
| "I need `RepositoryPort` + `InMemoryRepo` for fast unit tests without a DB." | Use real local Postgres/SQLite in tests with rollback. In-memory repo fakes miss SQL constraints, locks, and N+1 bugs while doubling code. |
| "Let's split into `domain/`, `application/`, `infrastructure/`, `presentation/` for future scale." | A 2-workflow app needs 4–5 flat files (`models.py`, `domain.py`, `service.py`, `routes.py`), not 20 files. Split a file into a folder only when it exceeds ~350 lines. |
| "Senior code needs `Clock`, `UnitOfWork`, and `TransactionManager` Protocols." | Python is not Java. Wrap only external third-party I/O; use `datetime.now(UTC)`, framework DB sessions, and `transaction.atomic` directly. |
| "Let's add an AST test script to enforce `depth <= 2` and layer rules." | Use `ruff`, `basedpyright`/`ty`, and `pytest`. Add `tach` only when >3 independent modules exist. Never add custom AST policing scripts. |
| "I'll write a thick `AGENTS.md` so agents don't make mistakes." | Bloated `AGENTS.md` files cause ceremony and boilerplate. Keep `AGENTS.md` strictly under 60 lines. |
| "Let the framework return validation/HTTP error details; add `structlog` for JSON logs." | Default `RequestValidationError`/`HTTPException`/`CSRF_FAILURE_VIEW` can leak parser inputs or infra details. Override handlers to return sanitized RFC 7807, log `internal_message` with stdlib `logging` + `json` + `ContextVar` + key redaction. |
| "Good docs explain every field and step of every function." | Code and OpenAPI already show signatures and fields. Docs should explain only **why**, barrier ordering, DB/cache side effects, and trade-offs. |

### Red Flags — STOP and Simplify

* Creating `RepositoryPort`, `UnitOfWork`, or `TransactionManager` Protocols over SQLAlchemy or Django ORM
* Reimplementing framework batteries (custom DI factories, manual WS Pub/Sub wrappers, custom `Session` factories when a plugin exists) or adding `structlog` over stdlib JSON logging
* A pass-through `Service` class with `__init__(self, repo)` whose methods just forward calls
* Returning raw exception/validation/CSRF strings to HTTP clients, or logging unredacted tokens/passwords/emails
* Generating `AGENTS.md` > 60 lines, `tach.toml` for <= 3 domains, custom AST/doc-check scripts, or line-by-line doc paraphrases
* Skipping IDOR ownership checks, input validation, or post-commit task dispatch in the name of brevity
* Leaving auth/CSRF **opt-in** per router in Scope M+ (where forgetting a decorator exposes new endpoints publicly) instead of enforcing opt-out protection at the app root
