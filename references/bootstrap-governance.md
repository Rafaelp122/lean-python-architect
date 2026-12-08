# Day-0 Bootstrap & Scope-Calibrated Governance

Choose the smallest scope that matches the **current** problem. Never scaffold multi-module governance for a 1–3 workflow app.

## Scope Defaults

| Predicate | Scope `S` — Lean App / API (Default) | Scope `M` — Modular Monolith |
| :--- | :--- | :--- |
| **Trigger** | 1–3 core workflows, MVP, portfolio app | >3 independent domains sharing one deployment |
| **Layout** | Flat vertical slices (`models.py`, `domain.py`, `service.py`, `routes.py`, or Django app); extract `guards.py`/`sessions.py` only when transversal callers need them | `src/modules/<domain>/` (`api.py` facade + flat slice + `guards.py`/`sessions.py`/`schemas.py` by responsibility) |
| **Module enforcement** | None (skip `tach.toml`) | `tach.toml` allowing cross-module imports **only** via `<domain>.api` (re-export shared guards there if needed) |
| **Root security defaults** | Global auth/CSRF preferred; explicit per-route opt-in allowed for tiny 1–2 route apps | **Mandatory opt-out auth + CSRF at app root** (`NinjaAPI(auth=...)`, FastAPI root `protected_router`, Litestar global middleware + `CSRFConfig`) so new domains cannot expose unprotected endpoints silently |
| **Module docs** | Optional; add `docs/<slice>.md` only for public templates or non-obvious concurrency/security flows | Concise `docs/<module>.md` (~80–140 lines): decisions, barrier order, DB/cache side effects, trade-offs (no OpenAPI duplication) |
| **`AGENTS.md` ceiling** | **~30–45 lines** | **~45–60 lines** |

These thresholds (~350 lines, >3 domains for Scope M) are pragmatic defaults — split by distinct caller or responsibility rather than line count alone, and adjust when real coupling justifies it. Never create horizontal layer subfolders (`application/ports/`, `infrastructure/adapters/`, `presentation/`, `composition.py`) or single-function micro-files.

## Standard Tooling (`pyproject.toml`)

Use ecosystem tools only — **never** generate custom AST audit scripts (`tests/architecture/`, `scripts/audit_*.py`) or multi-file doc-lint pipelines:

* Package/env: `uv`
* Lint & format: `ruff` (enable `B`, `SIM`, `ASYNC`, `S`, `UP`, `I`, `FAST` for FastAPI or `DJ` for Django; **do not** enforce arbitrary `max-complexity` or `depth <= 2` caps)
* Type checking: `basedpyright` (`standard` or `strict` without fighting ORM metaprogramming) or `ty`
* Tests: `pytest` (unit tests on pure `domain.py`; integration tests against real PostgreSQL/Valkey via Docker with transaction rollback; named fakes **only** for external third-party APIs)
* Security: `gitleaks` in CI; for Django add `python manage.py check --deploy`
* Modular boundaries (Scope `M` only): `tach check`

## `AGENTS.md` Positive Contract (Max 60 Lines)

Write `AGENTS.md` in the user's requested project language using **exactly these 4 compact sections**:

```markdown
# AGENTS.md

## 1. Stack & Commands
- Package manager: `uv` (never global `pip`).
- Checks: `uv run ruff check . && uv run ruff format --check . && uv run basedpyright && uv run pytest`
  (Scope M adds: `&& uv run tach check`)

## 2. Structure & Boundaries (Contextual Defaults)
- Scope [S|M]: <list actual folders — max 5 lines>.
- Keep pure non-I/O rules in `domain.py` (or rich `models.py`/`QuerySet` in Django); extract flat files (`guards.py`, `sessions.py`, `schemas.py`) only by distinct responsibility/caller—no `ports/`/`adapters/` subfolders or `composition.py`.
- Use <Framework> batteries directly (`<e.g. SQLAlchemyPlugin / Annotated Depends / Django ORM>`).
- Scope M only: cross-module calls go through `src/modules/<name>/api.py`, enforced by `tach`.

## 3. Non-Negotiable Rules
- No `RepositoryPort`, `UnitOfWork` Protocol, or `InMemoryRepository` over the local DB.
- `Protocol` / `Callable` seams only for external third-party APIs (Stripe, SMS, S3, media).
- Validate inputs at the HTTP/WS edge, keep auth + CSRF **opt-out** at the app root, enforce resource ownership (Anti-IDOR) explicitly in queries/actions, and commit transactions cleanly.
- Emit stdlib JSON logs (`request_id` + redacted secrets); keep rich error diagnostics in server logs and return sanitized RFC 7807 `public_detail` to clients.
- Never simulate fake domain integrations (stubbed external portals/biometrics).

## 4. Definition of Done
- `ruff`, typecheck, [tach,] and `pytest` (with real DB integration tests) exit 0.
```

Stop once the 4 sections are filled. Do not add ADRs, user-story templates, or multi-page style manuals on Day 0.
