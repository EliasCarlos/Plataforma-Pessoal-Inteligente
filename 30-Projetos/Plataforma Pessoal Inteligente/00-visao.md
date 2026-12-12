---
id: 20250115-1000
title: Plataforma Pessoal Inteligente
area: projetos
type: projeto
tags: [plataforma, ia, obsidian, produtividade, agente]
status: ativo
created: 20250115-1000
updated: 20261212-1635
objetivo: "Vault Obsidian como memória de agente IA + automações via comandos de chat"
sucesso: "Agente cria/busca/atualiza notas via /nr, /nn, /ndc, /nd, /np, /busca + 9 comandos extras; estrutura de projetos operacional; primeiro projeto real (este) rodando"
stakeholders: ["Elias"]
area_responsavel: pessoal
data_inicio: 2025-01-15
data_fim_prevista: 2025-03-15
fase_atual: execucao
repo_url: "https://github.com/elias/Plataforma-Pessoal-Inteligente"
repo_branch: "main"
code_folder: "plataforma-pessoal-inteligente"
code_local_path: "90-Code/plataforma-pessoal-inteligente"
deploy_url: ""
code_status: {}
---

# Plataforma Pessoal Inteligente

> **Charter do Projeto** — Visão única, compartilhada e imutável (muda só com decisão registrada).

---

## 🎯 Objetivo

Vault Obsidian como memória de agente IA + automações via comandos de chat.

> Uma frase que responde: *o que este projeto entrega?*

---

## ✅ Critérios de Sucesso

Agente cria/busca/atualiza notas via /nr, /nn, /ndc, /nd; estrutura de projetos operacional; primeiro projeto real (este) rodando.

> Como sabemos que "está pronto"? Mensurável, binário, verificável.

---

## 👥 Stakeholders

| Papel | Nome | Responsabilidade |
|-------|------|------------------|
| Sponsor | Elias | Decisão final, priorização |
| Lead | Elias | Execução, arquitetura, docs |
| Contribuidores | — | — |

---

## 📅 Cronograma Macro

| Fase | Início Previsto | Fim Previsto | Status |
|------|-----------------|--------------|--------|
| Descoberta | 2025-01-15 | 2025-01-20 | ✅ Concluída |
| Planejamento | 2025-01-20 | 2025-01-27 | 🟡 Em andamento |
| Execução | 2025-01-27 | 2025-03-01 | ⚪ Pendente |
| Encerramento | 2025-03-01 | 2025-03-15 | ⚪ Pendente |

---

## 💻 Código & Deploy

> **Convenção:** Documentação versionada no vault (`30-Projetos/`); código versionado em repo próprio (GitHub/GitLab).
> Clone local em `90-Code/<code_folder>/` (gitignored no vault) com seu próprio `.git/`.
> **Regra:** `code_folder` = **kebab-case obrigatório** (ex: `meu-app-web`).

| Campo | Valor | Descrição |
|-------|-------|-----------|
| **Repo URL** | `https://github.com/elias/Plataforma-Pessoal-Inteligente` | GitHub (este próprio vault) |
| **Branch Principal** | `main` | Branch de produção |
| **Pasta Código (kebab-case)** | `plataforma-pessoal-inteligente` | Nome da pasta em `90-Code/` (kebab-case) |
| **Caminho Local** | `90-Code/plataforma-pessoal-inteligente` | Derivado: `90-Code/{{code_folder}}` — *(vault é o próprio repo)* |
| **Deploy URL** | — | N/A (vault local) |

> **Nota:** Este projeto é o próprio vault (dogfooding). O "código" são os arquivos markdown, templates, AGENTS.md versionados neste mesmo repo. O `code_folder` segue a convenção para consistência com futuros projetos.

---

## 📂 Estrutura do Projeto

```
Plataforma Pessoal Inteligente/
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

Projeto nasceu da necessidade de ter um "segundo cérebro" operado por agente de IA, com comandos naturais (/nr, /nn, /ndc, /nd) e estrutura de projetos rigorosa. O próprio vault é o primeiro projeto real — dogfooding desde o dia 1.
