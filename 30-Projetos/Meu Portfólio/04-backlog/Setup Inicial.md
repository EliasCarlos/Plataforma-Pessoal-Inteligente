---
id: 20261230-2359
title: Setup Inicial — Repo, Next.js, Tooling
area: projetos
type: backlog
tags: [projeto, backlog, setup, nextjs]
status: em_andamento
created: 20261230-2359
updated: 20261230-2359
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

- [x] Repo GitHub criado (`michelfiquene/meu-portfolio`)
- [x] Clone local em `90-Code/meu-portfolio/`
- [ ] `npx create-next-app@latest` com TypeScript, App Router, ESLint, Tailwind: **não** (usaremos CSS Modules)
- [ ] Configuração manual: Next.js + TS strict + ESLint (airbnb/next) + Prettier + Husky
- [ ] Estrutura de pastas `src/{app,components,content,styles,utils,types}`, `public/`
- [ ] `.gitignore` completo (node_modules, .next, .vercel, *.log, .env*, coverage)
- [ ] `README.md` inicial com scripts, comandos, convenções
- [ ] Branch `main` protegida + regras de PR (1 aprovação, CI passing)

### Não Incluído (fora de escopo)

- [ ] Design tokens (épico separado)
- [ ] Componentes UI (épico separado)
- [ ] Páginas (épico separado)
- [ ] Deploy Vercel (épico separado)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar repo GitHub `michelfiquene/meu-portfolio` | infra | 🔴 Alta | 5min | ⚪ Pendente | Michel |
| T02 | Clone local em `90-Code/meu-portfolio/` | infra | 🔴 Alta | 2min | ⚪ Pendente | Michel |
| T03 | Inicializar Next.js 14+ + TypeScript strict (manual) | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T04 | Configurar ESLint (next/core-web-vitals + airbnb-typescript) | dev | 🔴 Alta | 20min | ⚪ Pendente | Michel |
| T05 | Configurar Prettier + integração ESLint | dev | 🟡 Média | 10min | ⚪ Pendente | Michel |
| T06 | Configurar Husky (pre-commit: lint-staged) | dev | 🟡 Média | 15min | ⚪ Pendente | Michel |
| T07 | Criar estrutura de pastas src/ + public/ | dev | 🔴 Alta | 10min | ⚪ Pendente | Michel |
| T08 | Criar `.gitignore` completo | dev | 🟡 Média | 5min | ⚪ Pendente | Michel |
| T09 | Criar `README.md` com scripts e convenções | doc | 🟡 Média | 15min | ⚪ Pendente | Michel |
| T10 | Configurar branch protection no GitHub | infra | 🟢 Baixa | 10min | ⚪ Pendente | Michel |
| T11 | Primeiro commit + push (chore: initial setup) | dev | 🔴 Alta | 5min | ⚪ Pendente | Michel |
| T12 | Atualizar `code_status` no `00-visao.md` via `/code-status --update` | doc | 🟢 Baixa | 5min | ⚪ Pendente | Michel |

---

## ✅ Critérios de Aceite

1. [ ] Repo GitHub existe e clonado localmente
2. [ ] `npm run dev` sobe Next.js sem erros
3. [ ] `npm run lint` passa sem warnings
4. [ ] `npm run type-check` (tsc --noEmit) passa
5. [ ] `npm run format` formata código com Prettier
6. [ ] Husky roda `lint-staged` no pre-commit
7. [ ] Estrutura de pastas `src/{app,components,content,styles,utils,types}` existe
8. [ ] `README.md` documenta: stack, scripts, convenções, como rodar
9. [ ] Branch `main` protegida no GitHub
10. [ ] `code_status` no `00-visao.md` atualizado (`cloned: true`)

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T03 | T01, T02 | Bloqueia |
| T04-T06 | T03 | Bloqueia |
| T07 | T03 | Bloqueia |
| T11 | T04-T10 | Bloqueia |
| T12 | T11 | Bloqueia |

---

## 📝 Notas & Decisões

- **Não usar `create-next-app` com Tailwind** — vamos configurar CSS Modules do zero
- **TypeScript strict mode** — `strict: true`, `noUncheckedIndexedAccess: true`
- **ESLint** — `eslint-config-next` + `eslint-config-airbnb-typescript` + `eslint-plugin-import` + `eslint-plugin-jsx-a11y`
- **Prettier** — single quotes, trailing comma es5, printWidth 100, tabWidth 2
- **Husky** — `lint-staged` para arquivos staged apenas (performance)
- **Primeiro commit** — `chore: initial project setup` seguindo Conventional Commits

---

## 📊 Progresso

- **Total tasks:** 12
- **Concluídas:** 0
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 0%

---

## 🔗 Referências

- Épico pai: Setup Inicial
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- ADR: [[../02-decisoes/ADR 001 - Stack e Arquitetura.md]]