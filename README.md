# Lean Python Architect

Uma **Agent Skill** opinativa para projetar, inicializar e revisar projetos backend em Python (**Litestar**, **FastAPI** e **Django**) com **máxima profundidade técnica e mínimo código acidental**.

---

## Por que esta skill existe (Motivação)

Agentes de IA trabalhando em Python tendem a reproduzir **Hexagonal estilo Java** por padrão:

* Árvores preventivas com 6–8 pastas por feature (`domain/`, `application/ports/`, `application/dtos/`, `infrastructure/`, `presentation/`, `composition.py`) mesmo em APIs com 2 fluxos;
* `RepositoryPort`, `UnitOfWork` e `TransactionManager` Protocols embrulhando SQLAlchemy ou o próprio Django ORM, acompanhados de centenas de linhas de `InMemoryRepository` fakes que mascaram bugs reais de SQL, locks e transações;
* Arquivos `AGENTS.md` com centenas de linhas, scripts customizados de AST tentando policiar estilo (ex.: limitar indentação a `depth <= 2`) e documentação burocrática que encarecem qualquer mudança simples;
* Desperdício das baterias nativas do framework (reimplementando DI, sessões, canais WebSocket, caches ou validações à mão).

Esta skill nasceu como lição prática de um projeto real que ficou pesado demais pelo excesso de arquitetura preventiva e governança artificial. O objetivo aqui é o oposto: **aproveitar a força do Python** (funções de primeira classe, módulos como namespaces, tipagem estrutural cirúrgica e ecossistema moderno) mantendo rigor real em concorrência, banco de dados e segurança.

---

## O que a skill faz

### 1. Escada de Decisão (antes de escrever qualquer código)
Força o agente a subir em ordem e parar no primeiro degrau que resolve o problema:
1. **YAGNI** — precisa existir para um requisito concreto agora?
2. **Codebase** — já existe algo parecido no projeto?
3. **Python `stdlib`** — `pathlib`, `StrEnum`, `dataclasses`, `functools`, `itertools`, `contextlib`, `match/case`.
4. **Baterias do framework** — recursos nativos do Litestar, FastAPI ou Django.
5. **Dependência já instalada** — usar o que já está no `pyproject.toml`.
6. **Código mínimo completo** — sem jamais abrir mão de validação na fronteira de confiança, proteção **Anti-IDOR**, atomicidade transacional, logging estruturado em JSON (`stdlib`) e respostas de erro sanitizadas (RFC 7807 sem vazar detalhes internos).

### 2. Módulos Profundos, Segurança na Borda & Documentação Arquitetural
* **Functional Core, Imperative Shell:** regras puras em `domain.py` (sem I/O ou imports de framework), testadas direto sem mocks.
* **Funções vencem classes stateless:** fluxos em `service.py` como funções `async def` / `def`, evitando classes `Service` com 5 dependências e fábricas `composition.py`.
* **Erro interno vs. erro público & Logging JSON:** diagnósticos ricos (`internal_message` + `request_id` com redação automática de segredos) ficam apenas nos logs `stdlib` JSON do servidor; clientes recebem exclusivamente `public_detail` sanitizado (sobrescrevendo handlers padrão de validação/CSRF/HTTP).
* **Documentação sem paráfrase:** em templates, `Scope M` ou fluxos complexos multi-store, `docs/<slice>.md` documenta apenas **decisões, ordem de barreiras, efeitos em DB/cache e trade-offs** — nunca paráfrase linha a linha nem duplicação do OpenAPI.
* **Disciplina de `Protocol`:**
  * *Banco local / ORM / Redis local:* usar direto e testar contra containers reais com rollback — **proibido** `RepositoryPort` ou `InMemoryRepository`.
  * *Serviços externos de terceiros (Stripe, SendGrid, S3, mídia):* `Protocol` ou `Callable` enxuto na borda, com fake nomeado nos testes unitários.
* **Localidade sobre fragmentação:** proibido quebrar código coeso em micro-funções só para cumprir limites artificiais de aninhamento.

### 3. Governança Proporcional ao Escopo (Dia 0)
Calibra a estrutura e o `AGENTS.md` pelo tamanho real do problema, sem perfil "enterprise" no bootstrap:
* **Escopo S (padrão — 1 a 3 fluxos / MVP / Portfólio):** slices planos (`models.py`, `domain.py`, `service.py`, `routes.py`, com arquivos complementares planos como `guards.py`/`sessions.py` apenas se houver infraestrutura transversal), sem `tach.toml`, `AGENTS.md` de **30–45 linhas**.
* **Escopo M (>3 domínios independentes):** `src/modules/<domínio>/` com `api.py` como fachada pública, separação plana por responsabilidade/chamador (`guards.py`, `sessions.py`, `schemas.py` sem subpastas `ports/`/`adapters/`) e `tach.toml` validando fronteiras, `AGENTS.md` de **45–60 linhas**.
* **Apenas ferramentas padrão:** `uv`, `ruff`, `basedpyright`/`ty`, `pytest` e `gitleaks` (`manage.py check --deploy` em Django). Zero scripts AST customizados.

### 4. Guias por Framework & Auditoria Report-First
Seguindo *Progressive Disclosure*, o agente carrega apenas o contexto necessário:

| Arquivo | Quando é carregado | Foco |
| :--- | :--- | :--- |
| [`SKILL.md`](SKILL.md) | Sempre que a skill ativa | Núcleo de princípios, escada de decisão, costuras, racionalizações e *Red Flags* |
| [`references/bootstrap-governance.md`](references/bootstrap-governance.md) | Novo projeto / `AGENTS.md` / tooling | Escopos `S` e `M`, contrato de `AGENTS.md` (≤ 60 linhas) e stack de CI |
| [`references/litestar.md`](references/litestar.md) | Projetos Litestar | `Provide`/`State`, `SQLAlchemyPlugin` (`advanced-alchemy`) sem casca vazia, `msgspec.Struct`, `ChannelsPlugin`, `Store` |
| [`references/fastapi.md`](references/fastapi.md) | Projetos FastAPI | `Annotated` `Depends`, `APIRouter`, `lifespan`, *return types* Pydantic v2, SSE, `Asyncer`/`HTTPX`, sem `ORJSONResponse`/`RootModel`/`...` |
| [`references/django.md`](references/django.md) | Projetos Django | Views finas + Models/`QuerySet` ricos, `services.py` só multi-modelo/I/O, `transaction.on_commit()`, N+1 e migrations *zero-downtime* no Postgres |
| [`references/audit-checklist.md`](references/audit-checklist.md) | Revisão de código / PR | Auditoria *report-first*: `Critical` → `Bloat (Delete / Collapse)` → `Framework Idioms` |

---

## Instalação

### Via Skills CLI (compatível com múltiplos agentes)
```bash
npx skills add Rafaelp122/lean-python-architect
```

### Instalação Manual (Antigravity / Codex / Gemini CLI)
```bash
git clone git@github.com:Rafaelp122/lean-python-architect.git ~/.gemini/config/skills/lean-python-architect

# Opcional: alias cross-runtime (~/.agents/skills)
mkdir -p ~/.agents/skills
ln -sfn ~/.gemini/config/skills/lean-python-architect ~/.agents/skills/lean-python-architect
```

---

## Validação (TDD com Subagentes)

A skill foi validada em cenários de pressão comparando comportamento **sem** a skill (`RED`) e **com** a skill (`GREEN`):

* **Litestar Bootstrap (2 fluxos):** caiu de ~25 arquivos em árvore hexagonal + `tach.toml` + script AST + `AGENTS.md` de ~85 linhas para **4 arquivos planos** (`models.py`, `domain.py`, `service.py`, `routes.py`), `AGENTS.md` de **31 linhas**, zero `Protocol` de DB e uso nativo de `SQLAlchemyPlugin`, `ChannelsPlugin`, `RedisStore` e `msgspec.Struct`.
* **Django Feature + Migration 10M linhas:** eliminou `OrderRepository`/`TransactionManager` Protocols e 150 linhas de fakes de ORM; usou `OrderQuerySet` + lock em duas fases + `transaction.on_commit()` + migration *zero-downtime* (`atomic = False`, `SET lock_timeout = '3s'`, `AddIndexConcurrently`, `apps.get_model()`, backfill em janelas de PK).
* **FastAPI Review:** detectou 100% das falhas críticas (Anti-IDOR, `float` monetário, `HTTPException` no service, retorno cru de ORM), propôs deletar `OrderRepoPort`, `SqlOrderRepo`, `OrderService`, `TagList` e `PaginationParams` em vez de fatiar em 6 pastas, e aplicou `Annotated` `TypeAliases` + `-> OrderResponse`.

---

## Exemplos Concretos (Templates OWASP)

Repositórios template criados usando a `lean-python-architect` (Escopo `S`, cada um com suíte completa contra PostgreSQL 17 + Valkey 8 reais):

* **Litestar:** [`litestar-owasp-auth-template`](https://github.com/Rafaelp122/litestar-owasp-auth-template)
* **FastAPI:** [`fastapi-owasp-auth-template`](https://github.com/Rafaelp122/fastapi-owasp-auth-template)
* **Django (+ Django Ninja):** [`django-owasp-auth-template`](https://github.com/Rafaelp122/django-owasp-auth-template)

---

## Licença

MIT — veja [`LICENSE`](LICENSE).
