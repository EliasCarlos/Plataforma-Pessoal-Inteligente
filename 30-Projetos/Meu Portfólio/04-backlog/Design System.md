---
id: 20261230-2359
title: Design System — Tokens, Tipografia, Espaçamento, Dark Mode
area: projetos
type: backlog
tags: [projeto, backlog, design-system, tokens, css]
status: planejado
created: 20261230-2359
updated: 20261230-2359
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

### Incluído

- [ ] `src/styles/tokens.css` — cores, tipografia, spacing, radius, transitions, z-index
- [ ] `src/styles/reset.css` — CSS reset normalizado (baseado em modern-normalize)
- [ ] `src/styles/utilities.css` — classes utilitárias (sr-only, container, visually-hidden)
- [ ] `src/styles/globals.css` — importa tokens + reset + utilities; define `:root` e `.dark`
- [ ] Fonte Inter via `next/font` (self-hosted, preload, variável)
- [ ] Tipografia fluida com `clamp()` para mobile/desktop
- [ ] Dark mode nativo via `prefers-color-scheme` + classe `.dark` (para toggle futuro)
- [ ] Theme Provider (React Context) para toggle manual futuro
- [ ] Documentação dos tokens em `docs/design-tokens.md` (tabela com nome, valor, uso)
- [ ] Testes visuais: Storybook ou página `/design-tokens` no dev

### Não Incluído (fora de escopo)

- [ ] Componentes UI (épico separado)
- [ ] Animações complexas (Framer Motion — futuro)
- [ ] Theme toggle UI (apenas provider preparado)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar `tokens.css` com paleta cores (light/dark) | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T02 | Definir escala tipográfica (clamp fluido) | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T03 | Definir sistema spacing (base 4px) + container | dev | 🟡 Média | 20min | ⚪ Pendente | Michel |
| T04 | Definir border radius, transitions, z-index | dev | 🟢 Baixa | 15min | ⚪ Pendente | Michel |
| T05 | Criar `reset.css` (modern-normalize based) | dev | 🟡 Média | 15min | ⚪ Pendente | Michel |
| T06 | Criar `utilities.css` (sr-only, container, etc.) | dev | 🟢 Baixa | 15min | ⚪ Pendente | Michel |
| T07 | Criar `globals.css` + importar no `app/layout.tsx` | dev | 🔴 Alta | 10min | ⚪ Pendente | Michel |
| T08 | Configurar `next/font` Inter (variável, self-hosted) | dev | 🔴 Alta | 20min | ⚪ Pendente | Michel |
| T09 | Implementar tipografia fluida `clamp()` nos tokens | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T10 | Implementar dark mode nativo (`prefers-color-scheme`) | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T11 | Criar ThemeProvider (Context) + hook `useTheme` | dev | 🟡 Média | 30min | ⚪ Pendente | Michel |
| T12 | Criar página `/design-tokens` (dev only) para visualização | dev | 🟢 Baixa | 45min | ⚪ Pendente | Michel |
| T13 | Documentar tokens em `docs/design-tokens.md` | doc | 🟡 Média | 30min | ⚪ Pendente | Michel |
| T14 | Revisar contraste (WCAG AA) em light/dark | qa | 🔴 Alta | 20min | ⚪ Pendente | Michel |

---

## ✅ Critérios de Aceite

1. [ ] `tokens.css` contém: cores (light/dark), tipografia, spacing, radius, transitions, z-index
2. [ ] Fonte Inter carrega via `next/font` (self-hosted, preload, variável)
3. [ ] Tipografia usa `clamp()` para escala fluida mobile→desktop
4. [ ] Spacing system base 4px (`--space-1` a `--space-20`)
5. [ ] Container max-width `72rem` + padding responsivo
6. [ ] Dark mode funciona via `prefers-color-scheme` (sem JS)
7. [ ] ThemeProvider expõe `theme` + `toggleTheme` (preparado para UI futura)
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
- **Tipografia**: `--text-xs` a `--text-4xl` via `clamp(min, vw, max)`
- **Spacing**: `--space-1` (4px) a `--space-20` (80px) — escala exponencial suave
- **Container**: `--container-max: 72rem`; `--container-padding: var(--space-6)`
- **Dark mode**: tokens sobrescritos em `@media (prefers-color-scheme: dark)` + classe `.dark` para override manual
- **Freeze tokens** após Fase 2 — apenas aditivos (R03 mitigação)
- **Documentação viva** — `docs/design-tokens.md` atualizado a cada mudança

---

## 📊 Progresso

- **Total tasks:** 14
- **Concluídas:** 0
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 0%

---

## 🔗 Referências

- Épico pai: Design System
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- ADR: [[../02-decisoes/ADR 001 - Stack e Arquitetura.md]]