---
id: 20261230-2359
title: Setup Inicial — Repo, Next.js, Tooling
area: projetos
type: backlog
tags: [projeto, backlog, setup, nextjs]
status: concluido
created: 20261230-2359
updated: 20261231-0135
projeto: "Meu Portfólio"
epico: "Setup Inicial"
prioridade: alta
---

# Backlog: Setup Inicial — Repo, Next.js, Tooling

> Épico/Feature do projeto **Meu Portfólio**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Criar o repositório GitHub, inicializar projeto Next.js com TypeScript strict, configurar tooling (ESLint, Prettier, Husky) e estabelecer estrutura de pastas base.

---

## 📦 Escopo

### Incluído

- [x] Repo GitHub criado (`eliascarlos/meu-portfolio`) — **privado**
- [x] Clone local em `90-Code/meu-portfolio/`
- [x] Next.js 15 + TypeScript strict + ESLint (via `create-next-app`)
- [x] Estrutura de pastas `src/{app,components,content,styles,utils,types}`, `public/`
- [x] `.gitignore` completo (node_modules, .next, .vercel, *.log, .env*, coverage)
- [x] Primeiro commit + push (projeto completo)
- [x] `code_status` no `00-visao.md` atualizado (`cloned: true`)

### Não Incluído (fora de escopo / para próximas tasks)

- [ ] ESLint airbnb-typescript + Prettier + Husky (T04-T06)
- [ ] `README.md` completo (T09)
- [ ] Branch protection no GitHub (T10)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar repo GitHub `eliascarlos/meu-portfolio` (privado) | infra | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T02 | Clone local em `90-Code/meu-portfolio/` | infra | 🔴 Alta | 2min | ✅ Concluída | Elias |
| T03 | Inicializar Next.js 15 + TypeScript strict (create-next-app) | dev | 🔴 Alta | 10min | ✅ Concluída | Elias |
| T04 | Configurar ESLint (airbnb-typescript) + Prettier + Husky | dev | 🔴 Alta | 30min | ⚪ Pendente | Elias |
| T05 | Configurar Prettier + integração ESLint | dev | 🟡 Média | 10min | ⚪ Pendente | Elias |
| T06 | Configurar Husky (pre-commit: lint-staged) | dev | 🟡 Média | 15min | ⚪ Pendente | Elias |
| T07 | Criar estrutura de pastas src/ + public/ | dev | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T08 | Criar `.gitignore` completo | dev | 🟡 Média | 5min | ✅ Concluída | Elias |
| T09 | Criar `README.md` completo | doc | 🟡 Média | 20min | ⚪ Pendente | Elias |
| T10 | Configurar branch protection no GitHub | infra | 🟢 Baixa | 10min | ⚪ Pendente | Elias |
| T11 | Primeiro commit + push (feat: projeto completo) | dev | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T12 | Atualizar `code_status` no `00-visao.md` | doc | 🟢 Baixa | 5min | ✅ Concluída | Elias |

---

## ✅ Critérios de Aceite

1. [x] Repo GitHub existe e clonado localmente (`eliascarlos/meu-portfolio` privado)
2. [x] `npm run dev` sobe Next.js 15 sem erros (Webpack)
3. [x] Estrutura de pastas `src/{app,components,content,styles,utils,types}` existe
4. [x] `.gitignore` completo (node_modules, .next, .vercel, .env*, etc.)
5. [x] Primeiro commit + push realizado (`feat: projeto completo Meu Portfólio`)
6. [x] `code_status` no `00-visao.md` atualizado (`cloned: true`)

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T04-T06 | T03 | Bloqueia |
| T11 | T04-T10 | Bloqueia |
| T12 | T11 | Bloqueia |

---

## 📝 Notas & Decisões

- **Next.js 15** (não 14) — usa Webpack por padrão, evita bugs do Turbopack do Next.js 16
- **TypeScript strict mode** — `strict: true`, `noUncheckedIndexedAccess: true`
- **CSS Modules** — não usar Tailwind (configurado manualmente)
- **`.gitignore`** — padrão Next.js + env files + IDE + OS
- **Primeiro commit** — `feat: projeto completo Meu Portfólio (Next.js 15)` seguindo Conventional Commits

---

## 📊 Progresso

- **Total tasks:** 12
- **Concluídas:** 8
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 67%

---

## 🔗 Referências

- Épico pai: Setup Inicial
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- ADR: [[../02-decisoes/ADR 001 - Stack e Arquitetura.md]]