---
id: 20250115-1025
title: ADR 005 — Estrutura de Projetos (30-Projetos/)
area: projetos
type: decisao
tags: [projeto, adr, estrutura, processo]
status: ativo
created: 20250115-1025
updated: 20261212-1055
projeto: "Plataforma Pessoal Inteligente"
numero: "005"
---

# ADR 005: Estrutura de Projetos

---

## Contexto

Projetos precisam de estrutura padronizada para:
- Onboarding rápido (qualquer projeto = mesma estrutura)
- Rastreabilidade (decisões, riscos, backlog, entregas)
- Automação (agente sabe onde criar cada coisa)
- Auditoria e retrospectiva

---

## Opções Consideradas

| Opção | Descrição | Prós | Contras |
|-------|-----------|------|---------|
| A | Pasta por projeto com 10 arquivos/pastas fixos (00-visao a 99-arquivo) | Padronizado, previsível, automatizável | Rigido para projetos simples |
| B | Estrutura livre por projeto | Flexível | Caos, não automatizável |
| C | Hybrid: estrutura mínima obrigatória + opcional | Equilíbrio | Mais complexo de validar |

---

## Decisão

> **Escolha:** Opção A — Estrutura fixa com 10 itens numerados
> **Justificativa:** O ganho de padronização e automação supera a rigidez. Projetos simples usam só o que precisam; pastas vazias não custam nada. Número = ordem de leitura/criação.

---

## Estrutura Obrigatória

### Documentação (versionada no vault — `30-Projetos/`)

```
30-Projetos/<Nome do Projeto>/
├── 00-visao.md           # Charter (tipo: projeto) — OBRIGATÓRIO
├── 01-roadmap.md         # Fases, marcos (tipo: plano) — OBRIGATÓRIO
├── 02-decisoes/          # ADRs (tipo: decisao) — 1 arquivo por decisão
├── 03-riscos.md          # Matriz de riscos (tipo: risco) — OBRIGATÓRIO
├── 04-backlog/           # Backlog (tipo: backlog) — 1 arquivo por épico/feature
├── 05-reunioes/          # Meeting notes (tipo: meeting)
├── 06-retrospectivas/    # Retros (tipo: retro) — 1 por fase
├── 07-entregaveis/       # Index + outputs (tipo: entregavel)
│   └── index.md
└── 99-arquivo/           # Coisas encerradas/obsoletas
```

### Código (versionado em repo próprio — `90-Code/`, gitignored no vault)

```
90-Code/<nome-projeto>/   # Clone local do repo GitHub/GitLab (gitignored)
├── .git/                 # PRÓPRIO repo Git (histórico completo, branches, tags)
├── src/                  # Código fonte
├── tests/                # Testes
├── package.json / Cargo.toml / etc.
└── README.md
```

> **Convenção:** Vault = conhecimento (visão, decisões, roadmap, riscos, backlog).
> Repo próprio = código (histórico, CI/CD, colaboração, deploy).
> Ponte: campos `repo_url`, `repo_branch`, `code_local_path`, `deploy_url` no frontmatter do `00-visao.md`.

---

## Regras

1. **Pasta do projeto** = nome normal com espaços (ex: "Plataforma Pessoal Inteligente")
2. **00-visao.md** = charter imutável (muda só via ADR)
3. **ADRs** = numeração sequencial 001, 002... no filename
4. **Backlog** = 1 arquivo por épico/feature em `04-backlog/`
5. **Retrospectivas** = 1 arquivo por fase em `06-retrospectivas/`
6. **Entregáveis** = index.md lista tudo; cada entregável = arquivo em `07-entregaveis/`
7. **Comando `/np`** cria pasta + 00-visao.md + 01-roadmap.md + 03-riscos.md
8. **Campos de código no frontmatter** (`00-visao.md`):
   - `repo_url`: URL do repo GitHub/GitLab (obrigatório para projetos com código)
   - `repo_branch`: branch principal (padrão: `main`)
   - `code_folder`: **kebab-case obrigatório** (ex: `meu-projeto`) — nome da pasta em `90-Code/`
   - `code_local_path`: derivado → `90-Code/{{code_folder}}` (ex: `90-Code/meu-projeto`)
   - `deploy_url`: URL de produção/staging (opcional)
   - `code_status`: objeto auto-preenchido por `/code-status --update` (ver Regra 12)
9. **Código em `90-Code/`** = gitignored no vault; cada projeto tem seu PRÓPRIO `.git/`
10. **Fluxo**: `git clone <repo_url> 90-Code/{{code_folder}}` → codar → `git push` → vault documenta decisões
11. **`code_folder` = kebab-case obrigatório** — evita bugs de path com espaços; gerado automaticamente pelo `/ncode` a partir do título do projeto
12. **Comando `/code-status`** — lista clones em `90-Code/` com branch, status (clean/dirty), ahead/behind; `--all` inclui projetos não clonados de `30-Projetos/`; `--update` grava `code_status` no `00-visao.md`
13. **Comando `/busca`** — suporta queries estruturadas no frontmatter (ex: `code_status.ahead:>0`, `repo_url:*`, `code_status.clean:false`) com operadores `:`, `:>`, `:<`, `:>=`, `:<=`, `:!=`, `:*`, `:!`; combina com busca textual tradicional

---

## Templates Associados (99-Templates/)

| Template | Gera | Notas |
|----------|------|-------|
| `_projeto.md` | 00-visao.md | Inclui campos `repo_url`, `repo_branch`, `code_folder` (kebab-case), `code_local_path` (derivado), `deploy_url`, `code_status` + seção "Código & Deploy" |
| `_plano.md` | 01-roadmap.md | |
| `_decisao-projeto.md` | 02-decisoes/ADR XXX.md | |
| `_risco.md` | 03-riscos.md | |
| `_backlog-epico.md` | 04-backlog/<epico>.md | |
| `_meeting-projeto.md` | 05-reunioes/... | |
| `_retro.md` | 06-retrospectivas/... | |
| `_entregavel.md` | 07-entregaveis/... | |

---

## Consequências

### Positivas
- Agente sabe EXATAMENTE onde criar cada coisa
- Busca consistente: `area:projetos type:decisao projeto:"Plataforma Pessoal Inteligente"`
- Onboarding instantâneo em qualquer projeto
- Retrospectiva comparável entre projetos
- **Separação docs/código**: vault leve (só markdown), código com histórico Git completo no próprio repo
- **Zero conflitos**: vault não versiona `node_modules`, `.env`, build artifacts, secrets
- **Backup isolado**: `/sync` versiona docs; `git push` no repo do código versiona código

### Negativas
- Overhead inicial (mitigado: templates + comando `/np`)
- Projetos micro podem achar pesado (regra: use Inbox para micro)
- **Dois repositórios** para acompanhar (vault + repo do código) — mitigado: `repo_url` no frontmatter centraliza

---

## Metadados

- **Projeto:** [[../00-visao.md]]
- **Autor:** Elias
- **Relacionadas:** [[ADR 001 - Escolha do Vault Obsidian.md]], [[ADR 004 - Comandos de Agente.md]]
