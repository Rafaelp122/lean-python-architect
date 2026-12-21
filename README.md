# Lean Python Architect

Uma **Agent Skill** opinativa para projetar, inicializar e revisar projetos backend Python (**Litestar**, **FastAPI** e **Django**) com **máxima clareza e mínimo código acidental**.

> **Foco (`v2.0`):** arquitetura Python anti-bloat, disciplina de `Protocol`, governança mínima de `AGENTS.md` e idiomas nativos dos frameworks.

---

## Por que esta skill existe

Agentes de IA escrevendo Python costumam gerar **Hexagonal estilo Java** por padrão:

* Árvores preventivas com 6–8 pastas por feature (`ports/`, `dtos/`, `infrastructure/`, `presentation/`, `composition.py`) mesmo em APIs com 2 fluxos;
* `RepositoryPort`, `UnitOfWork` e `TransactionManager` Protocols embrulhando SQLAlchemy ou Django ORM, seguidos de centenas de linhas de `InMemoryRepository` fakes que escondem bugs reais de SQL, locks e transações;
* Arquivos `AGENTS.md` gigantes e scripts AST customizados policiando estilo (`depth <= 2`, regex em docstrings);
* Reimplementação manual das baterias nativas do framework (DI, validação, canais WebSocket, stores, paginação).

O objetivo é aproveitar a força do Python — módulos como namespaces, funções de primeira classe e tipagem estrutural cirúrgica — mantendo rigor real em corretude, concorrência e fronteiras.

---

## O que a skill faz

### 1. Escada de Decisão (6 degraus)
Força o agente a subir em ordem e parar no primeiro degrau que resolve o problema:
1. **YAGNI** — existe requisito concreto agora?
2. **Codebase** — já existe helper ou método parecido no projeto?
3. **Python `stdlib`** — `pathlib`, `StrEnum`, `dataclasses`, `functools`, `itertools`, `contextlib`, `match/case`.
4. **Baterias do framework** — recursos nativos do Litestar, FastAPI ou Django.
5. **Dependência já instalada** — reutilizar o que já está no `pyproject.toml`.
6. **Código mínimo completo** — **mínimo ≠ imprudente**: nunca corta validação de entrada, checagem de dono/autorização ou atomicidade transacional só para economizar linhas.

### 2. Disciplina de `Protocol` & Governança Proporcional (`S` / `M` / `L`)
* **Banco local / ORM / Redis local:** usar direto e testar contra containers reais com rollback — zero `RepositoryPort` ou `InMemoryRepository`.
* **APIs externas de terceiros:** `Protocol` ou `Callable` enxuto na borda, com fake nomeado nos testes unitários.
* **Escopos calibrados:** `S` (plano, `<= 3` domínios, sem `tach`), `M` (`src/modules/<domain>/` + `interfaces.py` + `tach.toml`) e `L` (sub-slices por entidade apenas em domínios >1.5k LOC).
* **Brownfield:** refatoração incremental (*Strangler / Boy Scout PRs*) em vez de reescritas gigantes.
* **`AGENTS.md` enxuto (≤ 60 linhas):** se o projeto ainda não tiver `AGENTS.md`, gera um contrato curto de 4 seções; se já existir, sugere apenas os bullets de *Guardrails* sem sobrescrever o arquivo.
* **Tooling padrão:** `uv`, `ruff`, `basedpyright`/`ty` (`mypy --strict + django-stubs` no Django), `pytest` e `tach` (Escopo `M/L`). Zero scripts AST de estilo.

### 3. Quando usar (e quando não usar)
* **Use quando:** iniciar backend Python, definir ou enxugar `AGENTS.md`, escolher/revisar arquitetura em Litestar/FastAPI/Django ou refatorar abstrações inchadas.
* **Não use quando:** scripts avulsos, notebooks ou dúvidas pontuais de sintaxe sem decisão estrutural ou de governança.

---

## Estrutura da Skill

| Arquivo | Quando carrega | Foco |
| :--- | :--- | :--- |
| [`SKILL.md`](SKILL.md) | Na ativação (~1.340 tok) | Escada de decisão, invariantes, *Mode Routing* e *Red Flags* |
| [`references/bootstrap-governance.md`](references/bootstrap-governance.md) | Novo projeto / `AGENTS.md` | Escopos `S`/`M`/`L`, brownfield, tooling e contrato mínimo de `AGENTS.md` |
| [`references/litestar.md`](references/litestar.md) | Projetos Litestar | `Provide`/`State`, `SQLAlchemyPlugin` sem casca vazia, `msgspec`, `Channels`/`Store` |
| [`references/fastapi.md`](references/fastapi.md) | Projetos FastAPI | `Annotated` `Depends`, `scope="function"`, Pydantic v2, `fastapi.sse`, `SQLModel`/SA 2.0 |
| [`references/django.md`](references/django.md) | Projetos Django | Views finas, `QuerySet` rico, `mypy --strict + django-stubs`, `on_commit` e migrations seguras |
| [`references/audit-checklist.md`](references/audit-checklist.md) | Revisão de código / PR | *Report-first*: `Correctness & Boundaries` → `Bloat` → `Framework Idioms` |

*(Na `v2.0`, o `SKILL.md` caiu de ~2.532 para ~1.340 tokens e `SKILL + references` de ~8.017 para ~4.917 tokens — carregamento típico de ~2.000 tokens por tarefa.)*

---

## Instalação

### Via Skills CLI
```bash
npx skills add Rafaelp122/lean-python-architect
```

### Manual com Symlink Único *(recomendado — evita cópia duplicada e deriva)*
```bash
git clone git@github.com:Rafaelp122/lean-python-architect.git ~/projetos/lean-python-architect

ln -sfn ~/projetos/lean-python-architect ~/.gemini/config/skills/lean-python-architect
mkdir -p ~/.agents/skills
ln -sfn ~/projetos/lean-python-architect ~/.agents/skills/lean-python-architect
```

---

## Histórico e Licença

Veja [`CHANGELOG.md`](CHANGELOG.md). O estado completo anterior à `v2.0` está preservado na tag [`pre-split-archive`](https://github.com/Rafaelp122/lean-python-architect/tree/pre-split-archive).

Licença [MIT](LICENSE).
