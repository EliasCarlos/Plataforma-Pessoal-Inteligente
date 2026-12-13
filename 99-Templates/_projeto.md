---
id: {{date:YYYYMMDD}}-{{time:HHmm}}
title: {{title}}
area: projetos
type: projeto
tags: [projeto]
status: ativo
created: {{date:YYYYMMDD}}-{{time:HHmm}}
updated: {{date:YYYYMMDD}}-{{time:HHmm}}
objetivo: ""
sucesso: ""
stakeholders: []
area_responsavel: pessoal
data_inicio: {{date:YYYY-MM-DD}}
data_fim_prevista: ""
fase_atual: descoberta
repo_url: ""           # ex: "https://github.com/usuario/repo" ou "git@github.com:usuario/repo.git"
repo_branch: "main"    # ex: "main", "develop", "release/v1.0"
code_folder: ""        # kebab-case, auto-preenchido por /ncode (ex: "meu-projeto", "api-backend")
code_local_path: ""    # derivado: "90-Code/{{code_folder}}" (ex: "90-Code/meu-projeto")
deploy_url: ""         # ex: "https://app.vercel.app", "https://api.exemplo.com"
code_status: {}        # auto-preenchido por /code-status --update
---

# {{title}}

> **Charter do Projeto** — Visão única, compartilhada e imutável (muda só com decisão registrada).

---

## 🎯 Objetivo

{{objetivo}}

> Uma frase que responde: *o que este projeto entrega?*

---

## ✅ Critérios de Sucesso

{{sucesso}}

> Como sabemos que "está pronto"? Mensurável, binário, verificável.

---

## 👥 Stakeholders

| Papel | Nome | Responsabilidade |
|-------|------|------------------|
| Sponsor |  |  |
| Lead |  |  |
| Contribuidores |  |  |

---

## 📅 Cronograma Macro

| Fase | Início Previsto | Fim Previsto | Status |
|------|-----------------|--------------|--------|
| Descoberta | {{date:YYYY-MM-DD}} |  | 🟡 Em andamento |
| Planejamento |  |  | ⚪ Pendente |
| Execução |  |  | ⚪ Pendente |
| Encerramento |  |  | ⚪ Pendente |

---

## 💻 Código & Deploy

> **Convenção:** Documentação versionada no vault (`30-Projetos/`); código versionado em repo próprio (GitHub/GitLab).
> Clone local em `90-Code/<code_folder>/` (gitignored no vault) com seu próprio `.git/`.
> **Regra:** `code_folder` = **kebab-case obrigatório** (ex: `meu-app-web`). Evita bugs de path com espaços.

| Campo | Valor | Descrição |
|-------|-------|-----------|
| **Repo URL** | `{{repo_url}}` | GitHub/GitLab (ex: `https://github.com/user/repo` ou `git@github.com:user/repo.git`) |
| **Branch Principal** | `{{repo_branch}}` | Branch de produção (padrão: `main`) |
| **Pasta Código (kebab-case)** | `{{code_folder}}` | Nome da pasta em `90-Code/` (ex: `meu-projeto`) — **obrigatório kebab-case** |
| **Caminho Local** | `{{code_local_path}}` | Derivado: `90-Code/{{code_folder}}` (ex: `90-Code/meu-projeto`) |
| **Deploy URL** | `{{deploy_url}}` | URL de produção/staging (ex: `https://app.vercel.app`) |

> **Fluxo:** `git clone <repo_url> 90-Code/{{code_folder}}` → codar → `git push` → vault documenta decisões em `02-decisoes/`.

---

## 📂 Estrutura do Projeto

```
{{title}}/
├── 00-visao.md           ← ESTE ARQUIVO (charter)
├── 01-roadmap.md         ← Fases, marcos, dependências
├── 02-decisoes/          ← ADRs (um por decisão)
├── 03-riscos.md          ← Matriz de riscos
├── 04-backlog/           ← Um arquivo por épico/feature
├── 05-reunioes/          ← Meeting notes
├── 06-retrospectivas/    ← Por fase/sprint
├── 07-entregaveis/       ← Index de outputs
└── 99-arquivo/           ← Coisas encerradas
```

---

## 🔗 Links Rápidos

- Roadmap: [[01-roadmap.md]]
- Riscos: [[03-riscos.md]]
- Backlog: [[04-backlog/]]
- Decisões: [[02-decisoes/]]
- Entregáveis: [[07-entregaveis/index.md]]

---

## 📝 Notas Livres

> Contexto extra, motivação, restrições conhecidas, dependências externas.