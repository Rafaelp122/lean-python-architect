# Django Architecture & Native Batteries

Do not build FastAPI or Java Hexagonal inside Django. Lean into the Django ORM, transactions, admin, forms/serializers, and built-in checks.

## Structure & Domain Placement

* **App layout:** Keep standard Django apps (`models.py`, `views.py` or `api.py`, `tasks.py`, `migrations/`). Add `domain.py` for pure non-ORM calculations and `services.py` (plain functions, not classes) **only** for workflows coordinating multiple models or calling external third-party gateways.
* **Thin views, rich models/QuerySets:** Views (CBVs, DRF ViewSets, or Django Ninja endpoints) handle HTTP parsing, permissions/IDOR, and response serialization. Put model invariants and state transitions on `models.Model` methods and reusable queries on custom `QuerySet`/`Manager` classes.
* **Forbidden abstractions:** Never add SQLAlchemy, `RepositoryPort`, `TransactionManager` Protocol, or `InMemoryRepository` fakes on top of the Django ORM. Use `transaction.atomic()` directly and test against real Postgres/Django `TestCase` / `pytest-django`.
* **Validation & Cache vs Raw Valkey:** Put payload validation in `ModelForm`, Django Ninja `Schema`, or DRF `ModelSerializer` — never manual dict validation inside views. Use built-in `RedisCache` for `SESSION_ENGINE` / caching, and use `redis.Redis` directly when atomic Lua scripts (`eval` for `{count, ttl}`) are required instead of reaching into `cache._cache`.

## ORM Performance, Concurrency & Async Tasks

* **Prevent N+1 queries:** Always apply `.select_related(...)` for `ForeignKey`/`OneToOneField` and `.prefetch_related(...)` for reverse FKs and `ManyToManyField`. Never evaluate a QuerySet inside a loop.
* **No DB locks across network I/O:** For workflows calling external APIs (e.g. Stripe, SendGrid), use a two-phase state transition (`PAID -> REFUND_PENDING` inside `transaction.atomic()` with `select_for_update()`), release the DB lock before the HTTP call, then finalize in a second `transaction.atomic()`.
* **Post-commit async tasks:** Keep synchronous security barriers (rate limit, lockout, session auth) inline on the request. For true background jobs (emails, webhooks), dispatch Celery or Django 6.0+ `django.tasks` inside `transaction.on_commit(...)` so workers never read uncommitted rows, configuring retries with exponential backoff and jitter.

## Sanitized Errors & Structured Logging

* **Zero infra leaks:** Set a custom `CSRF_FAILURE_VIEW` returning sanitized `application/problem+json` (suppressing Django's internal CSRF reason) and register Django Ninja handlers for `DomainError`, `ValidationError` (allowlisting only safe field/code metadata), `AuthenticationError`, `AuthorizationError`, `HttpError`, and unhandled `Exception`.
* **Explicit JSON logging:** Configure `LOGGING` in `settings.py` with a stdlib JSON formatter, `ContextVar` `request_id` middleware, and sensitive-key redaction (Django ignores `INFO` and formats plain text by default); always log internal error context (`WARNING` on 4xx domain/authz denials, `ERROR` on 5xx).

## Zero-Downtime PostgreSQL Migrations & Deploy Safety

* **Never edit applied migrations.**
* **Historical models only:** Inside `RunPython`, always fetch models via `apps.get_model("app", "Model")`, never by importing from `models.py`.
* **Large-table safety:**
  * Set `atomic = False` on migrations creating concurrent indexes or running batched backfills.
  * Add columns safely: prefer **Expand → Backfill → Contract** (`null=True` first, backfill in bounded PK windows `id__gte`/`id__lt` with small sleeps, then enforce constraints), or wrap O(1) metadata-only defaults in `SET lock_timeout = '3s';` so DDL never queues behind slow reads.
  * Create indexes with `AddIndexConcurrently` (`django.contrib.postgres.operations`) to avoid blocking writes.
* **Deploy check:** Run `python manage.py check --deploy` in CI/release and fail fast on missing `SECRET_KEY` or insecure cookie/header settings.
