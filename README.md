# GitWorflow — Prova de Conceito Básica de GitHub Workflow (TCC I)

[![CI](https://github.com/PEDR0PEDR0PEDR0/GitWorflow/actions/workflows/ci.yml/badge.svg)](https://github.com/PEDR0PEDR0PEDR0/GitWorflow/actions/workflows/ci.yml)

Repositório do projeto de **Trabalho de Conclusão de Curso (TCC I)**, utilizando a documentação oficial do GitHub como referência para o estudo e a implementação progressiva de um **GitHub Workflow** completo.

## Escopo Atual — TCC I (Prova de Conceito Básica)

Nesta primeira etapa (TCC I), o repositório mantém implementada a **prova de conceito básica** que valida o núcleo do **GitHub Flow + Integração Contínua (CI)**:

- **Aplicação Python mínima** (`calculadora.py`) com operações básicas (`somar`, `subtrair` e `dividir`).
- **Testes automatizados** com `pytest` (`tests/test_calculadora.py`).
- **Workflow inicial de CI** (`.github/workflows/ci.yml`) disparado em `push` e `pull_request` para a branch `main`.
- **Proteção da branch `main` via Ruleset** (`CI obrigatoria na main`), proibindo exclusão e `force push`, exigindo *Pull Request* e condicionando o merge à aprovação do check **`testes`**.
- **Validação prática no PR `#1`** (`demo/ci-required-check`), demonstrando o bloqueio automático do merge diante de um teste quebrado e a liberação após a correção.

## Como Executar Localmente

```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
python -m pytest -v
```

## Estrutura Atual (TCC I)

```text
.
├── .github/workflows/ci.yml   # workflow básico de CI (job: testes)
├── calculadora.py             # aplicação base em Python
├── tests/test_calculadora.py  # suíte de testes unitários (pytest)
├── pytest.ini                 # configuração do pythonpath
├── requirements.txt           # dependências de teste
└── README.md
```

## Roadmap Planejado para o TCC II

No **TCC II**, esta base será expandida para a arquitetura completa especificada na documentação do projeto:

- [ ] Evolução de `calculadora.py` para pacote Python tipado (`pyproject.toml`, CLI e cobertura mínima ≥ 90%).
- [ ] CI completo com qualidade estática (`ruff`, `mypy`), *Composite Action*, *Reusable Workflow*, matriz multiplataforma (Linux, Windows, macOS × Python 3.11–3.13), empacotamento e padrão *Gate Job* (`testes`).
- [ ] Governança automatizada de *Pull Requests* (*Conventional Commits*, auto-labeler, *Issue Forms*, PR Template, `CODEOWNERS` e Ruleset expandido).
- [ ] Camada *DevSecOps* (CodeQL, Bandit, `pip-audit`, *Dependency Review*, Dependabot e *hardening* dos workflows).
- [ ] Entrega Contínua (CD) no GitHub Pages com *Environments* (`staging` → `github-pages`) via OIDC e portal de cobertura.
- [ ] *Releases* automatizadas SemVer com `SHA256SUMS.txt`, *Build Provenance Attestation* (SLSA v1) e rotina semanal de manutenção (`schedule` + `actions/stale`).
