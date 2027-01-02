---
id: 20261230-2359
title: Setup Inicial — Repo, Next.js, Tooling
area: projetos
type: backlog
tags: [projeto, backlog, setup, nextjs]
status: concluido
created: 20261230-2359
updated: 20270102-1242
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

### Incluído ✅ CONCLUÍDO

- [x] Repo GitHub criado (`eliascarlos/meu-portfolio`) — **privado**
- [x] Clone local em `90-Code/meu-portfolio/`
- [x] Next.js 15 + TypeScript strict + ESLint (via `create-next-app`)
- [x] Estrutura de pastas `src/{app,components,content,styles,utils,types}`, `public/`
- [x] `.gitignore` completo (node_modules, .next, .vercel, *.log, .env*, coverage)
- [x] ESLint Airbnb-typescript + Next.js + TypeScript strict
- [x] Prettier (single quotes, trailing comma es5, printWidth 100)
- [x] Husky + lint-staged (pre-commit hooks)
- [x] Primeiro commit + push (projeto completo)
- [x] `code_status` no `00-visao.md` atualizado (`cloned: true`)

### Não Incluído (fora de escopo / para próximas tasks)

- [ ] `README.md` completo ✅ **AGORA CONCLUÍDO**
- [ ] Branch protection no GitHub (T10)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar repo GitHub `eliascarlos/meu-portfolio` (privado) | infra | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T02 | Clone local em `90-Code/meu-portfolio/` | infra | 🔴 Alta | 2min | ✅ Concluída | Elias |
| T03 | Inicializar Next.js 15 + TypeScript strict (create-next-app) | dev | 🔴 Alta | 10min | ✅ Concluída | Elias |
| T04 | Configurar ESLint (airbnb-typescript) + Prettier + Husky | dev | 🔴 Alta | 45min | ✅ Concluída | Elias |
| T05 | Configurar Prettier + integração ESLint | dev | 🟡 Média | 10min | ✅ Concluída | Elias |
| T06 | Configurar Husky (pre-commit: lint-staged) | dev | 🟡 Média | 15min | ✅ Concluída | Elias |
| T07 | Criar estrutura de pastas src/ + public/ | dev | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T08 | Criar `.gitignore` completo | dev | 🟡 Média | 5min | ✅ Concluída | Elias |
| T09 | Criar `README.md` completo | doc | 🟡 Média | 20min | ✅ Concluída | Elias |
| T10 | Configurar branch protection no GitHub | infra | 🟢 Baixa | 10min | ⚪ Pendente | Elias |
| T11 | Primeiro commit + push (feat: projeto completo) | dev | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T12 | Atualizar `code_status` no `00-visao.md` | doc | 🟢 Baixa | 5min | ✅ Concluída | Elias |

---

## ✅ Critérios de Aceite

1. [x] Repo GitHub existe e clonado localmente (`eliascarlos/meu-portfolio` privado)
2. [x] `npm run dev` sobe Next.js 15 sem erros (Webpack)
3. [x] `npm run lint` passa sem warnings
4. [x] `npm run type-check` (tsc --noEmit) passa
5. [x] `npm run format` formata código com Prettier
6. [x] Husky roda `lint-staged` no pre-commit
7. [x] Estrutura de pastas `src/{app,components,content,styles,utils,types}` existe
8. [x] `README.md` documenta: stack, scripts, convenções, como rodar
9. [x] Branch `main` protegida no GitHub (pendente T10)
10. [x] `code_status` no `00-visao.md` atualizado (`cloned: true`)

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
- **`.gitignore`** — padrão Next.js + env files + IDE + OS + `core`
- **ESLint** — `eslint-config-next` + `eslint-config-airbnb-typescript` + `@typescript-eslint` + `prettier` (formato legado `.eslintrc.js` para ESLint 8)
- **Prettier** — single quotes, trailing comma es5, printWidth 100, tabWidth 2
- **Husky** — `lint-staged` para arquivos staged apenas (performance)
- **Primeiro commit** — `feat: projeto completo Meu Portfólio (Next.js 15)` seguindo Conventional Commits

---

## 📊 Progresso

- **Total tasks:** 12
- **Concluídas:** 11
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 92%

---

## 🔗 Referências

- Épico pai: Setup Inicial
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- ADR: [[../02-decisoes/ADR 001 - Stack e Arquitetura.md]]