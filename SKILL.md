---
name: lean-python-architect
description: Use when starting a Python backend project, defining AGENTS.md or repository governance, choosing module structure for Litestar, FastAPI, or Django, refactoring bloated abstractions, or reviewing Python code for overengineering.
---

# Lean Python Architect

**Violating the letter of lean design is violating its spirit.** Python is not Java: modules are namespaces, functions are first-class, and structural typing replaces abstraction trees. Complexity must pay rent at the interface.

## Decision Ladder (Before Writing Any Code)

Climb in order and stop at the first rung that solves the problem:

1. **YAGNI:** Is this needed for a concrete requirement right now? (Skip speculative flags, future multi-tenancy, or unused extension points.)
2. **Existing codebase:** Does a helper, model method, or pattern already exist here? Search first.
3. **Python `stdlib`:** Can `pathlib`, `StrEnum`, `dataclasses`, `functools`, `itertools`, `contextlib`, or `match/case` do it cleanly?
4. **Framework batteries:** Do Litestar, FastAPI, or Django already provide this natively (DI, session lifecycle, channels, stores, ORM, auth, validation)?
5. **Installed dependencies:** Does `pyproject.toml` already include a library for it?
6. **Minimal complete code:** Write only what is required — **never** cut trust-boundary validation, Anti-IDOR ownership checks, transaction atomicity, or contextual error handling.

## Deep Modules & Clean Seams

* **Deep over shallow:** Put rich behavior behind a small, simple interface. Apply the **Deletion Test**: if deleting a class, adapter, or layer makes complexity vanish rather than scatter across callers, delete it.
* **Functional core, imperative shell:** Put pure business rules, scoring, and state transitions in `domain.py` with zero I/O or framework imports. Test pure rules directly with zero mocks.
* **Functions over stateless classes:** A module of `async def` / `def` functions in `service.py` beats a `class XService` holding 5 constructor dependencies and a separate `composition.py` factory.
* **Classify dependencies before introducing any `Protocol`:**
  * *In-process* (pure logic): call directly, zero ports.
  * *Local-substitutable* (PostgreSQL, Valkey/Redis, ORM, `transaction.atomic`, local filesystem): use directly and test against real local/container instances with rollback — **never** wrap in `RepositoryPort`, `UnitOfWork` Protocol, or `InMemoryRepository` fakes.
  * *True external / remote-owned* (Stripe, SendGrid, Twilio, S3, LiveKit, external HTTP APIs): inject a small `Protocol` or typed `Callable` at the seam; swap with a named fake in unit tests.
  * *Rule of seams:* one real implementation means a hypothetical seam — do not add a `Protocol` unless real variation or external I/O demands it.
* **Locality over artificial fragmentation:** Keep related flow cohesive. **Never** enforce arbitrary nesting caps (`depth <= 2`) or split 1 readable 35-line function into tiny single-use helpers.
* **Modern Python & contextual errors:** Use `T | None` (PEP 604), `StrEnum`, `frozen=True` dataclasses/structs, and exceptions carrying **offending value + expected shape** (e.g. `f"Cannot claim ticket {id} in status '{status}'; expected '{Status.QUEUED}'."`).
* **Real integrations only:** Never build fake/placeholder domain flows (simulated biometrics, stubbed government portals) to look feature-complete.

## Mode Routing (Read Only What Applies)

* **Starting a project / writing `AGENTS.md` or tooling:** read [references/bootstrap-governance.md](references/bootstrap-governance.md) + the matching framework reference.
* **Designing or coding in a framework:** read **only** the active file — [references/litestar.md](references/litestar.md), [references/fastapi.md](references/fastapi.md), or [references/django.md](references/django.md).
* **Reviewing or auditing code/diffs (report-first):** read [references/audit-checklist.md](references/audit-checklist.md) + the active framework reference.

## Rationalizations & Red Flags

| Excuse | Reality |
| :--- | :--- |
| "I need `RepositoryPort` + `InMemoryRepo` for fast unit tests without a DB." | Use real local Postgres/SQLite in tests with rollback. In-memory repo fakes miss SQL constraints, locks, and N+1 bugs while doubling code. |
| "Let's split into `domain/`, `application/`, `infrastructure/`, `presentation/` for future scale." | A 2-workflow app needs 4–5 flat files (`models.py`, `domain.py`, `service.py`, `routes.py`), not 20 files. Split a file into a folder only when it exceeds ~350 lines. |
| "Senior code needs `Clock`, `UnitOfWork`, and `TransactionManager` Protocols." | Python is not Java. Wrap only external third-party I/O; use `datetime.now(UTC)`, framework DB sessions, and `transaction.atomic` directly. |
| "Let's add an AST test script to enforce `depth <= 2` and layer rules." | Use `ruff`, `basedpyright`/`ty`, and `pytest`. Add `tach` only when >3 independent modules exist. Never add custom AST policing scripts. |
| "I'll write a thick `AGENTS.md` so agents don't make mistakes." | Bloated `AGENTS.md` files cause ceremony and boilerplate. Keep `AGENTS.md` strictly under 60 lines. |

### Red Flags — STOP and Simplify

* Creating `RepositoryPort`, `UnitOfWork`, or `TransactionManager` Protocols over SQLAlchemy or Django ORM
* Reimplementing framework batteries (custom DI factories, manual WS Pub/Sub wrappers, custom `Session` factories when a plugin exists)
* A pass-through `Service` class with `__init__(self, repo)` whose methods just forward calls
* Generating `AGENTS.md` > 60 lines, `tach.toml` for <= 3 domains, or custom AST audit scripts
* Skipping IDOR ownership checks, input validation, or post-commit task dispatch in the name of brevity
