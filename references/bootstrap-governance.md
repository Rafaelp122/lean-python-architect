# Day-0 Bootstrap & Scope-Calibrated Governance

Choose the smallest scope matching the **current** problem. Never scaffold multi-module governance for a 1–3 workflow app.

## Scope Defaults

| Predicate | Scope `S` (Default) | Scope `M` (Modular Monolith) | Scope `L` (Large Monolith) |
| :--- | :--- | :--- | :--- |
| **Trigger** | `<= 3` domains, MVP, portfolio app | 4–8 independent domains | >8 domains, or any domain >1.5k LOC / 3+ aggregates |
| **Layout** | Flat vertical slice (`models.py`, `domain.py`, `service.py`, `routes.py` / `api.py`) | `src/modules/<domain>/` + `interfaces.py` facade + flat slice | Same root; entity sub-slices (`models/`, `services/`, `selectors/`) inside large domains only |
| **Enforcement** | None (skip `tach.toml`) | `tach.toml` allowing cross-module imports only via `<domain>.interfaces` | `tach.toml` via `interfaces.py` + scoped `visibility` for read-models |
| **Module docs** | Optional (skip on trivial CRUDs) | Concise `docs/<module>.md` (decisions & trade-offs only) | Concise domain hubs (no code paraphrasing) |
| **`AGENTS.md` ceiling** | ~30–45 lines | ~45–60 lines | `<= 60` lines |

Never create hexagonal layer trees (`ports/`, `adapters/`, `use_cases/`, `composition.py`). For **brownfield** repos, refactor incrementally behind existing seams (Strangler / Boy Scout PRs) — avoid mega-PR rewrites.

## Standard Tooling (`pyproject.toml`)

Use ecosystem tools only — **never** add custom AST style-policing scripts (`depth <= 2`, docstring regexes, word bans):

* **Package/env:** `uv`
* **Lint & format:** `ruff` (`B`, `SIM`, `ASYNC`, `S`, `UP`, `I`, plus `FAST` for FastAPI or `DJ` for Django; no artificial `max-complexity` caps).
* **Type checking:** **`mypy --strict` + `django-stubs`** for Django; **`basedpyright`** (`standard`/`strict`) or **`ty`** for Litestar, FastAPI, and framework-free Python.
* **Tests:** `pytest` (pure `domain.py` tests in-memory; integration tests against real DB/cache with rollback; named fakes only for external third-party APIs).
* **Boundaries (Scope `M/L`):** `tach check`.

## `AGENTS.md` Strategy (Coexistence First)

* **If `AGENTS.md` already exists** (e.g., from `solo-spec-kit`): **do not rewrite it.** Update or suggest only the concise Python bullets inside its `Guardrails` section (max 5–8 lines).
* **If no `AGENTS.md` exists:** write it in the user's project language using these 4 compact sections (max 60 lines):

```markdown
# AGENTS.md

## 1. Stack & Commands
- Package manager: `uv` (never global `pip`).
- Checks: `uv run ruff check . && uv run ruff format --check . && <typecheck> && uv run pytest`
  (Use `mypy --strict` + `django-stubs` for Django; `basedpyright`/`ty` otherwise. Scope M/L adds: `&& uv run tach check`)

## 2. Structure & Boundaries
- Scope [S|M|L]: <actual folders — max 5 lines>.
- Pure non-I/O rules in `domain.py` (or rich `models.py`/`QuerySet` in Django); plain functions in `service.py`.
- Use <Framework> batteries directly (`<SQLAlchemyPlugin / Annotated Depends / Django ORM>`).
- Scope M/L: cross-module calls go through `<domain>/interfaces.py` (`routes.py`/`api.py` stay HTTP-only), enforced by `tach`.

## 3. Non-Negotiable Rules
- No `RepositoryPort`, `UnitOfWork` Protocol, or `InMemoryRepository` over the local DB.
- `Protocol` / `Callable` seams only for external third-party APIs.
- Validate inputs at the boundary, enforce ownership/authorization, keep transactions atomic, and never ship stubbed domain flows.

## 4. Definition of Done
- `ruff`, typecheck, [tach,] and `pytest` exit 0.
```

Stop once the 4 sections are filled. Do not add multi-page style manuals or speculative governance on Day 0.
