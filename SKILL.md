---
name: lean-python-architect
description: Use when starting a Python backend project, defining AGENTS.md or repository governance, choosing or auditing module architecture for Litestar, FastAPI, or Django, or refactoring bloated Python abstractions.
---

# Lean Python Architect

**Complexity must pay rent at the interface.** Python is not Java: modules are namespaces, functions are first-class, and structural typing replaces abstraction trees.

**When NOT to use:** Skip for standalone scripts, notebooks, or isolated syntax questions without structural, governance, or anti-bloat decisions.

**Security / observability / prod hardening:** Pair with the companion skill `python-web-security` when working on auth, CSRF, RFC 7807 errors, structured logging, multi-tenancy/RLS, Django prod settings, or Outbox reliability.

## Decision Ladder (Before Writing Any Code)

Climb in order and stop at the first rung that solves the problem:

1. **YAGNI:** Needed for a concrete requirement right now? Skip speculative flags or unused extension points.
2. **Existing codebase:** Search for a helper, model method, or pattern that already exists.
3. **Python `stdlib`:** Prefer `pathlib`, `StrEnum`, `dataclasses`, `functools`, `itertools`, `contextlib`, or `match/case`.
4. **Framework batteries:** Use native Litestar, FastAPI, or Django primitives directly.
5. **Installed dependencies:** Reuse libraries already listed in `pyproject.toml`.
6. **Minimal complete code:** Write only what is required. **Minimal ≠ reckless:** never drop boundary validation, authorization/ownership checks, or transaction atomicity just to cut lines.

## Hard Invariants (Non-Negotiable)

* **Deep over shallow (Deletion Test):** Put rich behavior behind a small interface. If deleting a class, adapter, or layer makes complexity vanish rather than scatter, delete it.
* **Classify dependencies before adding any `Protocol`:**
  * *In-process* (pure logic): call directly, zero ports.
  * *Local-substitutable* (Postgres, Redis/Valkey, ORM, local FS): use directly and test against real local/container instances with rollback — never wrap in `RepositoryPort`, `UnitOfWork`, or `InMemoryRepository`.
  * *True external / remote-owned* (third-party payment, email, SMS, object storage, external HTTP APIs): inject a small `Protocol` or typed `Callable` at the seam; swap with a named fake in unit tests.
  * *Rule of seams:* one real implementation means a hypothetical seam — skip the `Protocol`.
* **Locality over artificial fragmentation:** Keep cohesive flow together. Never enforce arbitrary nesting caps (`depth <= 2`) or split one readable 35-line function into single-use micro-helpers.
* **Modern Python:** Use PEP 604 unions (`T | None`), `StrEnum`, and `frozen=True` dataclasses/structs.
* **Real integrations only:** Never ship fake/stubbed domain flows to appear feature-complete.

## Contextual Defaults (Adjust When Justified)

* **Functional core, imperative shell:** Put pure non-I/O rules in `domain.py` and keep I/O orchestration as plain functions in `service.py` (instead of stateless `class XService` + `composition.py`). In Django, simple invariants can live on `models.py` / `QuerySet`.
* **Split by caller and responsibility:** Start with 4–5 flat files (`models.py`, `domain.py`, `service.py`, `routes.py` or standard Django app files). When a slice mixes responsibilities or passes ~350 lines, extract 1–2 flat files (`schemas.py`, `guards.py`). Never create hexagonal subfolders (`ports/`, `adapters/`, `use_cases/`).
* **Modular boundaries (`tach`):** Skip `tach` in Scope `S`. Use `tach.toml` when >3 independent domains need enforced boundaries (`Scope M/L`).
* **Pragmatic docs:** For `Scope M/L` or non-obvious flows, document only **decisions, invariants, side effects, and trade-offs** (`<= 5`-line snippets). Skip `docs/` on trivial CRUDs; never paraphrase code line-by-line or duplicate OpenAPI.

## Mode Routing (Read Only What Applies)

Load **only** the matching reference files — never read unused framework guides:

* **Bootstrap / `AGENTS.md` / tooling:** [references/bootstrap-governance.md](references/bootstrap-governance.md) + active framework guide (if any).
* **Designing or coding in a framework:** [references/litestar.md](references/litestar.md), [references/fastapi.md](references/fastapi.md), or [references/django.md](references/django.md).
* **Reviewing code/diffs (report-first):** [references/audit-checklist.md](references/audit-checklist.md) + active framework guide (if any).

## Red Flags — STOP and Simplify

* `RepositoryPort`, `UnitOfWork`, `TransactionManager`, or `Clock` Protocols over SQLAlchemy or Django ORM.
* Pass-through `Service` classes (`__init__(self, repo)`) or multi-hundred-line `composition.py` factories.
* Reimplementing native framework batteries (DI, channels, stores, validation, transactions).
* `AGENTS.md > 60` lines, `tach.toml` on `<= 3` domains, or custom AST style-policing scripts (`depth <= 2`, docstring regexes).
* Dropping input validation, ownership checks, or transaction atomicity in the name of brevity.
