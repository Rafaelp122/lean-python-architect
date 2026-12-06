# Django Architecture & Native Batteries

Do not build FastAPI or Java Hexagonal inside Django. Lean into the Django ORM, transactions, admin, forms/serializers, and built-in checks.

## Structure & Domain Placement

* **App layout:** Keep standard Django apps (`models.py`, `views.py` or `api.py`, `tasks.py`, `migrations/`). Add `domain.py` for pure non-ORM calculations and `services.py` (plain functions, not classes) **only** for workflows coordinating multiple models or calling external third-party gateways.
* **Thin views, rich models/QuerySets:** Views (CBVs, DRF ViewSets, or Django Ninja endpoints) handle HTTP parsing, permissions/IDOR, and response serialization. Put model invariants and state transitions on `models.Model` methods and reusable queries on custom `QuerySet`/`Manager` classes.
* **Forbidden abstractions:** Never add SQLAlchemy, `RepositoryPort`, `TransactionManager` Protocol, or `InMemoryRepository` fakes on top of the Django ORM. Use `transaction.atomic()` directly and test against real Postgres/Django `TestCase` / `pytest-django`.
* **Validation:** Put payload validation in `ModelForm`, Django Ninja `Schema`, or DRF `ModelSerializer` — never manual dict validation inside views.

## ORM Performance & Concurrency

* **Prevent N+1 queries:** Always apply `.select_related(...)` for `ForeignKey`/`OneToOneField` and `.prefetch_related(...)` for reverse FKs and `ManyToManyField`. Never evaluate a QuerySet inside a loop.
* **No DB locks across network I/O:** For workflows calling external APIs (e.g. Stripe, SendGrid), use a two-phase state transition (`PAID -> REFUND_PENDING` inside `transaction.atomic()` with `select_for_update()`), release the DB lock before the HTTP call, then finalize in a second `transaction.atomic()`.
* **Post-commit async tasks:** Always enqueue Celery/background tasks inside `transaction.on_commit(lambda: my_task.delay(...))` so workers never read uncommitted rows. Configure retries with exponential backoff and jitter.

## Zero-Downtime PostgreSQL Migrations & Deploy Safety

* **Never edit applied migrations.**
* **Historical models only:** Inside `RunPython`, always fetch models via `apps.get_model("app", "Model")`, never by importing from `models.py`.
* **Large-table safety:**
  * Set `atomic = False` on migrations creating concurrent indexes or running batched backfills.
  * Add columns safely: prefer **Expand → Backfill → Contract** (`null=True` first, backfill in bounded PK windows `id__gte`/`id__lt` with small sleeps, then enforce constraints), or wrap O(1) metadata-only defaults in `SET lock_timeout = '3s';` so DDL never queues behind slow reads.
  * Create indexes with `AddIndexConcurrently` (`django.contrib.postgres.operations`) to avoid blocking writes.
* **Deploy check:** Run `python manage.py check --deploy` in CI/release and fail fast on missing `SECRET_KEY` or insecure cookie/header settings.
