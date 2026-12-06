# GitWorflow — Implementação Progressiva de GitHub Workflow (TCC I)

[![CI](https://github.com/PEDR0PEDR0PEDR0/GitWorflow/actions/workflows/ci.yml/badge.svg)](https://github.com/PEDR0PEDR0PEDR0/GitWorflow/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](pyproject.toml)

Repositório do projeto de **Trabalho de Conclusão de Curso (TCC)** utilizando a documentação oficial do GitHub como referência.  
Atualmente o projeto cobre os **Passos 1 a 3** (aplicação empacotada com CLI, qualidade estática/cobertura e CI completa com reuso, matriz multiplataforma e Gate Job `testes`), deixando os **Passos 4 a 7** planejados para o **TCC II**.

---

## O que já está implementado (Passos 1 a 3 — TCC I)

### Passo 1 — Pacote Python Tipado e CLI (`calculadora/`)
- Pacote moderno via `pyproject.toml` (PEP 621 / PEP 639), sem dependências de runtime e com tipagem estrita (`py.typed`).
- **9 operações matemáticas** (`somar`, `subtrair`, `multiplicar`, `dividir`, `potencia`, `raiz_quadrada`, `modulo`, `porcentagem`, `fatorial`), **estatística descritiva** (`media`, `mediana`, `desvio_padrao`, `resumo_estatistico`) e **exceções de domínio**.
- **Interface de Linha de Comando (`calculadora`)** com saída em texto e `--json`.

### Passo 2 — Qualidade Estática, Cobertura e Validação de Workflows
- **Lint e formatação:** `ruff check .` e `ruff format --check .`.
- **Tipagem estrita:** `mypy --strict calculadora tests scripts`.
- **Validador estrutural de `.github/`:** `scripts/validate_workflows.py` (verifica sintaxe YAML, `permissions`, `timeout-minutes`, `concurrency` e prevenção contra *script injection*).
- **Testes automatizados (`pytest`):** 53 testes com cobertura mínima obrigatória de 90% (**100%** atual), relatórios HTML/JUnit e resumo em `$GITHUB_STEP_SUMMARY`.

### Passo 3 — Reutilização, Matriz Multiplataforma, Empacotamento e Gate Job
- **Composite Action** (`.github/actions/setup-python-env/action.yml`): centraliza setup do Python, cache de `pip` e instalação de extras.
- **Reusable Workflow** (`.github/workflows/reusable-python-checks.yml`): chamado via `workflow_call` com `inputs`, `outputs` e artefatos.
- **Matriz 5× (`fail-fast: false`):** testa em paralelo no **Ubuntu** (Python 3.11, 3.12, 3.13), **Windows** (3.12) e **macOS** (3.12).
- **Empacotamento e Smoke Test:** constrói `.whl` e `.tar.gz` (`python -m build`), valida metadados (`twine check`) e testa a CLI instalada em ambiente isolado.
- **Gate Job `testes`:** consolida todas as etapas da CI em um único status check obrigatório conectado ao **Ruleset `CI obrigatoria na main`**.

```mermaid
flowchart TD
    E["push / pull_request / workflow_dispatch"] --> Q["qualidade (Ruff + Mypy + validate_workflows.py)"]
    E --> M["matriz-testes (Reusable Workflow + Composite Action)"]
    E --> P["empacotamento (build + twine + CLI smoke test)"]
    M --> M1["ubuntu-latest: Python 3.11 / 3.12 / 3.13"]
    M --> M2["windows-latest: Python 3.12"]
    M --> M3["macos-latest: Python 3.12"]
    Q --> G["Gate Job: testes (if: always)"]
    M1 --> G
    M2 --> G
    M3 --> G
    P --> G
    G --> R{"Ruleset da main exige check: testes"}
```

---

## Como Executar Localmente

```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -e ".[dev,build]"

# Exemplos da CLI
calculadora --version
calculadora somar 2 3
calculadora --json estatistica --amostral 10 20 30

# Validação completa local (espelho da CI)
ruff check .
ruff format --check .
mypy calculadora tests scripts
python scripts/validate_workflows.py
python -m pytest -v --cov=calculadora --cov-report=term-missing --cov-fail-under=90
python -m build && twine check dist/*
```

---

## Estrutura Atual

```text
.
├── .github/
│   ├── actions/setup-python-env/action.yml     # Composite Action (setup + cache pip)
│   └── workflows/
│       ├── ci.yml                              # CI completa + Matriz 5x + Gate `testes`
│       └── reusable-python-checks.yml          # Reusable Workflow (workflow_call)
├── calculadora/                                # Pacote Python tipado + CLI
│   ├── __init__.py
│   ├── __main__.py
│   ├── cli.py
│   ├── estatistica.py
│   ├── excecoes.py
│   ├── operacoes.py
│   └── py.typed
├── scripts/
│   └── validate_workflows.py                   # Auditor estrutural/segurança de .github/
├── tests/                                      # Suíte pytest (unit, cli, workflows)
├── pyproject.toml
├── requirements.txt
└── README.md
```

---

## Próximos Passos Planejados para o TCC II (Passos 4 a 7)

- [ ] **Passo 4 — Governança de PRs e Comunidade:** `pr-governance.yml` (*Conventional Commits*, padrão de branch, tamanho do PR, auto-labeler), `CODEOWNERS`, *Issue Forms* YAML, *PR Template*, `CONTRIBUTING.md`, `SECURITY.md` e `LICENSE`.
- [ ] **Passo 5 — Segurança DevSecOps:** `security.yml` (**CodeQL**, **Bandit**, `pip-audit`, *Dependency Review*) e **Dependabot** (`pip` + `github-actions`).
- [ ] **Passo 6 — Entrega Contínua (CD) no GitHub Pages:** portal estático com relatório HTML de cobertura, *GitHub Environments* (`staging` → `github-pages`) e autenticação **OIDC**.
- [ ] **Passo 7 — Releases SemVer com SLSA e Manutenção:** `release.yml` (tags `v*.*.*`, `SHA256SUMS.txt`, notas automáticas e *Build Provenance Attestation* SLSA v1) e `maintenance.yml` (`schedule` + `actions/stale`).
