# Django — Lean Architecture & Native Batteries

Lean into the Django ORM, transactions, forms/serializers, and admin instead of forcing FastAPI or Java Hexagonal inside Django.

*(For `config/settings/` split, `CSRF_FAILURE_VIEW`, logging, multi-tenancy/RLS, `check --deploy`, and Outbox, load `python-web-security`.)*

## Structure, Typing & Domain Placement

* **App layout:** Keep standard Django apps (`models.py`, `views.py` or `api.py`, `tasks.py`, `migrations/`). Add `domain.py` for pure non-ORM logic and `services.py` (plain functions, not classes) only for multi-model or external-I/O workflows.
* **Cross-module facade (Scope `M/L`):** Reserve `interfaces.py` for cross-domain calls so `api.py` stays HTTP-only; allow entity sub-slices (`models/`, `services/`, `selectors/`) inside domains >1.5k LOC.
* **Type checking:** Use **`mypy --strict` + `django-stubs`** (`mypy_django_plugin.main`) for Django projects — `basedpyright`/`ty` cannot resolve `ModelBase` metaclasses, reverse managers, or string FKs accurately.
* **Thin views, rich models/QuerySets:** Put invariants and state transitions on `models.Model` methods and reusable queries on custom `QuerySet`/`Manager` classes.
* **Validation & forbidden layers:** Validate payloads with `ModelForm`, Django Ninja `Schema`, or DRF `ModelSerializer`. Never add SQLAlchemy, `RepositoryPort`, `TransactionManager` Protocol, or `InMemoryRepository` over the Django ORM.
* **Cache vs raw Redis:** Use Django `RedisCache` for sessions/cache, and `redis.Redis` directly when atomic Lua scripts are needed instead of reaching into `cache._cache`.

## ORM Performance, Concurrency & Safe Migrations

* **Prevent N+1:** Use `.select_related(...)` / `.prefetch_related(...)`, prefer `.exists()` over `.count()` for boolean checks, and never evaluate QuerySets inside loops.
* **Locks & post-commit tasks:** Never hold `select_for_update()` across external HTTP calls (use a two-phase state transition). Dispatch background tasks inside `transaction.on_commit(...)` so workers never read uncommitted rows.
* **Zero-downtime Postgres migrations:** Never edit applied migrations; use `apps.get_model()` inside `RunPython`; set `atomic = False` with `AddIndexConcurrently`, `SET lock_timeout = '3s';`, and bounded PK-window (`id__gte`/`id__lt`) Expand → Backfill → Contract backfills.
