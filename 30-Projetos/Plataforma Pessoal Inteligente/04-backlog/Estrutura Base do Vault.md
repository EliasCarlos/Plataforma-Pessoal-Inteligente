---
id: 20250115-1100
title: Estrutura Base do Vault — Setup Inicial
area: projetos
type: backlog
tags: [projeto, backlog, setup, infra]
status: concluido
created: 20250115-1100
updated: 20250120-1430
projeto: "Plataforma Pessoal Inteligente"
epico: "Setup Inicial"
prioridade: alta
---

# Backlog: Setup Inicial — Estrutura Base do Vault

> Épico/Feature do projeto **Plataforma Pessoal Inteligente**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Criar a estrutura de pastas, templates, AGENTS.md e HOME.md base do vault para servir de fundação para todo o sistema.

---

## 📦 Escopo

### Incluído
- [x] Pastas 00-Inbox a 99-Templates
- [x] AGENTS.md com roteamento, regras, frontmatter, comandos
- [x] HOME.md como índice de entrada
- [x] Templates: _nota.md, _daily.md, _decisao.md, _nota-rapida.md
- [x] Testes dos comandos /nr, /nn, /ndc, /nd

### Não Incluído (fora de escopo)
- [ ] Plugins Obsidian (Templater, Dataview, etc.)
- [ ] Sync Git/GitHub
- [ ] Automações avançadas

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar 7 pastas principais | infra | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T02 | Criar AGENTS.md completo | doc | 🔴 Alta | 30min | ✅ Concluída | Elias |
| T03 | Criar HOME.md | doc | 🟡 Média | 10min | ✅ Concluída | Elias |
| T04 | Criar 4 templates base | doc | 🔴 Alta | 20min | ✅ Concluída | Elias |
| T05 | Testar comando /nr | teste | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T06 | Testar comando /nn | teste | 🟡 Média | 5min | ⚪ Pendente | Elias |
| T07 | Testar comando /ndc | teste | 🟡 Média | 5min | ⚪ Pendente | Elias |
| T08 | Testar comando /nd | teste | 🟡 Média | 5min | ⚪ Pendente | Elias |
| T09 | Ajustar AGENTS.md com feedback | doc | 🟢 Baixa | 10min | ✅ Concluída | Elias |

---

## ✅ Critérios de Aceite

1. [x] Vault abre no Obsidian sem erros
2. [x] Pastas aparecem na ordem 00-99
3. [x] AGENTS.md documenta tudo necessário
4. [x] Templates criam notas com frontmatter válido
5. [x] Comando /nr cria nota em 00-Inbox com título normal

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T04 | T01 | Bloqueia |
| T05 | T02, T04 | Bloqueia |

---

## 📝 Notas & Decisões

- Relacionado: [[../02-decisoes/ADR 001 - Escolha do Vault Obsidian.md]], [[../02-decisoes/ADR 002 - Estrutura de Pastas Padrao.md]], [[../02-decisoes/ADR 003 - Formato de Frontmatter Obrigatorio.md]], [[../02-decisoes/ADR 004 - Comandos de Agente.md]]
- Decisão: nome de arquivo = título normal (com espaços/acentos) — ADR 003
- Decisão: separador ` :: ` para comandos — ADR 004

---

## 📊 Progresso

- **Total tasks:** 9
- **Concluídas:** 7
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 78%

---

## 🔗 Referências

- Épico pai: Setup Inicial
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
