# Changelog

## v2.0 — Separação de Responsabilidades (2026-12-21)

### Removido / Extraído para `python-web-security`
- Extraídas todas as receitas de OWASP, autenticação/CSRF *opt-out*, RFC 7807, logging JSON / `structlog` / redação, *multi-tenancy* / PostgreSQL RLS, `config/settings/` split Django, `check --deploy`, `gitleaks` e *Transactional Outbox* para a skill separada `python-web-security`.
- Removidos bans dogmáticos (`structlog`, `django-environ`, `dj-database-url`) e exemplos vazados de projetos específicos.

### Mantido / Adicionado
- Mantido o núcleo original anti-bloat (Escada de Decisão com freio de 1 linha, *Deletion Test*, disciplina de `Protocol`, guias curtos de Litestar/FastAPI/Django e 2 linhas de migration segura Postgres no Django).
- Adicionados `mypy --strict + django-stubs` (Django), resumo de Escopo `L` / `interfaces.py`, regra *brownfield* (Strangler / Boy Scout) e **coexistência com `AGENTS.md` existente** (ex.: `solo-spec-kit`).
- Adicionado CI mínimo (`.github/workflows/check.yml`) validando frontmatter `SKILL.md` e links internos.

*(Estado anterior completo preservado na tag git `pre-split-archive`.)*

## v1.0 — Versão inicial
- Skill inicial para Litestar, FastAPI e Django (`4d308af` → `322b514`).
