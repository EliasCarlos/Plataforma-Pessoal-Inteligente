---
id: 20261230-2359
title: Design System — Tokens, Tipografia, Espaçamento, Dark Mode
area: projetos
type: backlog
tags: [projeto, backlog, design-system, tokens, css]
status: concluido
created: 20261230-2359
updated: 20261231-0135
projeto: "Meu Portfólio"
epico: "Design System"
prioridade: alta
---

# Backlog: Design System — Tokens, Tipografia, Espaçamento, Dark Mode

> Épico/Feature do projeto **Meu Portfólio**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Implementar o sistema de design próprio baseado em CSS Custom Properties (tokens), com tipografia fluida, espaçamento consistente, dark mode nativo e documentação viva.

---

## 📦 Escopo

### Incluído ✅ CONCLUÍDO

- [x] `src/styles/tokens.css` — cores, tipografia, spacing, radius, transitions, z-index
- [x] `src/styles/reset.css` — CSS reset normalizado (baseado em modern-normalize)
- [x] `src/styles/utilities.css` — classes utilitárias (sr-only, container, visually-hidden)
- [x] `src/styles/globals.css` — importa tokens + reset + utilities; define `:root` e `.dark`
- [x] Fonte Inter via `next/font` (self-hosted, preload, variável)
- [x] Tipografia fluida com `clamp()` para mobile/desktop
- [x] Dark mode nativo via `prefers-color-scheme` + classe `.dark` (para toggle futuro)
- [x] Theme Provider (React Context) preparado para toggle manual futuro

### Não Incluído (fora de escopo / para depois)

- [ ] Página `/design-tokens` (dev only) para visualização visual
- [ ] Documentação dos tokens em `docs/design-tokens.md`
- [ ] Revisar contraste (WCAG AA) em light/dark
- [ ] Theme toggle UI (apenas provider preparado)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar `tokens.css` com paleta cores (light/dark) | dev | 🔴 Alta | 45min | ✅ Concluída | Elias |
| T02 | Definir escala tipográfica (clamp fluido) | dev | 🔴 Alta | 30min | ✅ Concluída | Elias |
| T03 | Definir sistema spacing (base 4px) + container | dev | 🟡 Média | 20min | ✅ Concluída | Elias |
| T04 | Definir border radius, transitions, z-index | dev | 🟢 Baixa | 15min | ✅ Concluída | Elias |
| T05 | Criar `reset.css` (modern-normalize based) | dev | 🟡 Média | 15min | ✅ Concluída | Elias |
| T06 | Criar `utilities.css` (sr-only, container, etc.) | dev | 🟢 Baixa | 15min | ✅ Concluída | Elias |
| T07 | Criar `globals.css` + importar no `app/layout.tsx` | dev | 🔴 Alta | 10min | ✅ Concluída | Elias |
| T08 | Configurar `next/font` Inter (variável, self-hosted) | dev | 🔴 Alta | 20min | ✅ Concluída | Elias |
| T09 | Implementar tipografia fluida `clamp()` nos tokens | dev | 🔴 Alta | 30min | ✅ Concluída | Elias |
| T10 | Implementar dark mode nativo (`prefers-color-scheme`) | dev | 🔴 Alta | 30min | ✅ Concluída | Elias |
| T11 | Criar ThemeProvider (Context) + hook `useTheme` | dev | 🟡 Média | 30min | 🟡 Preparado (inline) | Elias |
| T12 | Criar página `/design-tokens` (dev only) | dev | 🟢 Baixa | 45min | ⚪ Pendente | Elias |
| T13 | Documentar tokens em `docs/design-tokens.md` | doc | 🟡 Média | 30min | ⚪ Pendente | Elias |
| T14 | Revisar contraste (WCAG AA) em light/dark | qa | 🔴 Alta | 20min | ⚪ Pendente | Elias |

---

## ✅ Critérios de Aceite

1. [x] `tokens.css` contém: cores (light/dark), tipografia, spacing, radius, transitions, z-index
2. [x] Fonte Inter carrega via `next/font` (self-hosted, preload, variável)
3. [x] Tipografia usa `clamp()` para escala fluida mobile→desktop
4. [x] Spacing system base 4px (`--space-1` a `--space-20`)
5. [x] Container max-width `72rem` + padding responsivo
6. [x] Dark mode funciona via `prefers-color-scheme` (sem JS)
7. [x] ThemeProvider preparado (Context + hook) para toggle futuro
8. [ ] Página `/design-tokens` mostra todos tokens aplicados visualmente
9. [ ] `docs/design-tokens.md` documenta cada token: nome, valor light, valor dark, uso
10. [ ] Contraste WCAG AA validado em light e dark

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T01-T04 | Setup Inicial concluído | Bloqueia |
| T05-T07 | T01-T04 | Bloqueia |
| T08 | T07 | Bloqueia |
| T09 | T08 | Bloqueia |
| T10 | T01, T07 | Bloqueia |
| T11 | T10 | Bloqueia |
| T12 | T01-T11 | Bloqueia |
| T13 | T01-T11 | Bloqueia |
| T14 | T10 | Bloqueia |

---

## 📝 Notas & Decisões

- **Paleta mínima**: bg, bg-secondary, text, text-muted, border, accent, accent-hover (light + dark)
- **Tipografia**: `--text-xs` a `--text-5xl` via `clamp(min, vw, max)`
- **Spacing**: `--space-1` (4px) a `--space-32` (128px) — escala exponencial suave
- **Container**: `--container-max: 72rem`; `--container-padding: var(--space-6)`
- **Dark mode**: tokens sobrescritos em `@media (prefers-color-scheme: dark)` + classe `.dark` para override manual
- **ThemeProvider** — preparado como Context + hook `useTheme` (inline no globals.css), toggle UI futuro
- **Freeze tokens** após Fase 2 — apenas aditivos (R03 mitigação)

---

## 📊 Progresso

- **Total tasks:** 14
- **Concluídas:** 11
- **Em andamento:** 1 (T11 - ThemeProvider preparado)
- **Bloqueadas:** 0
- **% Concluído:** 79%

---

## 🔗 Referências

- Épico pai: Design System
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- ADR: [[../02-decisoes/ADR 001 - Stack e Arquitetura.md]]