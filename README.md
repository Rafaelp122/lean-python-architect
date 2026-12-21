# Lean Python Architect

Uma **Agent Skill** opinativa para projetar, inicializar e revisar projetos backend Python (**Litestar**, **FastAPI** e **Django**) com **máxima clareza e mínimo código acidental**.

> **Escopo enxuto (v2.0):** esta skill cobre exclusivamente **arquitetura anti-bloat, governança mínima de `AGENTS.md` e idiomas nativos dos frameworks**.
> Segurança web, OWASP, auth/CSRF *opt-out*, RFC 7807, logging estruturado, *multi-tenancy*/RLS, settings de produção Django e *Outbox* foram extraídos para a skill irmã **[`python-web-security`](https://github.com/Rafaelp122/python-web-security)**.

## O que a skill faz

1. **Escada de Decisão (6 degraus):** YAGNI → codebase → Python `stdlib` → baterias do framework → dependência já instalada → código mínimo completo (*sem* cortar validação, ownership ou atomicidade).
2. **Disciplina de `Protocol`:** zero `RepositoryPort` / `UnitOfWork` / `InMemoryRepository` sobre banco local; `Protocol`/`Callable` apenas para APIs externas de terceiros.
3. **Governança proporcional (`S` / `M` / `L`):** `AGENTS.md` curto (≤ 60 linhas) — **coexiste com `solo-spec-kit`** (se `AGENTS.md` já existir, preenche só os bullets de *Guardrails*).
4. **Guias enxutos por framework + revisão *report-first*:**

| Arquivo | Quando carrega | Foco |
| :--- | :--- | :--- |
| [`SKILL.md`](SKILL.md) | Na ativação | Escada de decisão, invariantes, *Mode Routing* e *Red Flags* |
| [`references/bootstrap-governance.md`](references/bootstrap-governance.md) | Novo projeto / `AGENTS.md` | Escopos `S`/`M`/`L`, brownfield, tooling e coexistência com `solo-spec-kit` |
| [`references/litestar.md`](references/litestar.md) | Projetos Litestar | `Provide`/`State`, `SQLAlchemyPlugin` sem casca vazia, `msgspec`, `Channels`/`Store` |
| [`references/fastapi.md`](references/fastapi.md) | Projetos FastAPI | `Annotated` `Depends`, `scope="function"`, Pydantic v2, `fastapi.sse`, `SQLModel`/SA 2.0 |
| [`references/django.md`](references/django.md) | Projetos Django | Views finas, `QuerySet` rico, `mypy --strict + django-stubs`, `on_commit` e migrations seguras |
| [`references/audit-checklist.md`](references/audit-checklist.md) | Revisão de código / PR | *Report-first*: `Correctness & Boundaries` → `Bloat` → `Framework Idioms` |

## Instalação

```bash
git clone git@github.com:Rafaelp122/lean-python-architect.git ~/projetos/lean-python-architect

# Symlink único (evita cópia duplicada e deriva!)
ln -sfn ~/projetos/lean-python-architect ~/.gemini/config/skills/lean-python-architect
mkdir -p ~/.agents/skills
ln -sfn ~/projetos/lean-python-architect ~/.agents/skills/lean-python-architect
```

## Histórico e Licença

Veja [`CHANGELOG.md`](CHANGELOG.md) (o estado anterior à separação está preservado na tag `pre-split-archive`). Licença [MIT](LICENSE).
