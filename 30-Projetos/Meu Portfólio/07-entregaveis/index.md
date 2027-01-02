---
id: 20261230-2359
title: Index de Entregáveis — Meu Portfólio
area: projetos
type: entregavel
tags: [projeto, entregavel, index, portfolio]
status: ativo
created: 20261230-2359
updated: 20270102-1242
projeto: "Meu Portfólio"
fase: setup
tipo: documento
localizacao: "30-Projetos/Meu Portfólio/07-entregaveis"
versao: "1.3"
---

# Index de Entregáveis — Meu Portfólio

> Lista mestra de todos os outputs do projeto. Atualizado a cada entrega.

---

## 📦 Entregáveis por Fase

### Fase 1 — Setup ✅

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Charter do Projeto | documento | `../00-visao.md` | 1.0 | ✅ | Revisado |
| Roadmap Detalhado | documento | `../01-roadmap.md` | 1.0 | ✅ | Revisado |
| Matriz de Riscos | documento | `../03-riscos.md` | 1.0 | ✅ | Revisado |
| ADR 001: Stack e Arquitetura | decisão | `../02-decisoes/ADR 001 - Stack e Arquitetura.md` | 1.0 | ✅ | Aprovado |
| Repo GitHub + Clone Local | código | `90-Code/meu-portfolio/` | 1.0 | ✅ | Testado |
| Next.js 15 + TS + ESLint + Prettier + Husky | código | `90-Code/meu-portfolio/` | 1.0 | ✅ | Testado |
| Estrutura de Pastas src/ | código | `90-Code/meu-portfolio/src/` | 1.0 | ✅ | Testado |
| .gitignore completo | código | `90-Code/meu-portfolio/.gitignore` | 1.0 | ✅ | Testado |
| README.md completo | documento | `90-Code/meu-portfolio/README.md` | 1.0 | ✅ | Revisado |
| Primeiro commit + push | código | `git log --oneline` | 1.0 | ✅ | Revisado |
| code_status atualizado | config | `../00-visao.md` | 1.0 | ✅ | Testado |
| Backlog Épico: Setup Inicial | backlog | `../04-backlog/Setup Inicial.md` | 1.0 | ✅ | Concluído (92%) |
| Backlog Épico: Design System | backlog | `../04-backlog/Design System.md` | 1.0 | ✅ | Concluído (79%) |
| Backlog Épico: Componentes Base | backlog | `../04-backlog/Componentes Base.md` | 1.0 | 🟡 | Em andamento |
| Backlog Épico: Páginas MVP | backlog | `../04-backlog/Paginas MVP.md` | 1.0 | ✅ | Concluído (MVP inline) |
| Backlog Épico: Deploy & Polish | backlog | `../04-backlog/Deploy e Polish.md` | 1.0 | ⚪ | Planejado |

### Fase 2 — Design System ✅

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Design Tokens (cores, tipografia, spacing, radius, transitions) | código | `90-Code/meu-portfolio/src/styles/tokens.css` | 1.0 | ✅ | Testado |
| CSS Reset (modern-normalize) | código | `90-Code/meu-portfolio/src/styles/reset.css` | 1.0 | ✅ | Testado |
| CSS Utilities (container, sr-only, spacing, typography, etc.) | código | `90-Code/meu-portfolio/src/styles/utilities.css` | 1.0 | ✅ | Testado |
| Globals CSS (importa tokens + reset + utilities) | código | `90-Code/meu-portfolio/src/styles/globals.css` | 1.0 | ✅ | Testado |
| Fonte Inter (next/font self-hosted, preload, variável) | código | `90-Code/meu-portfolio/src/app/layout.tsx` | 1.0 | ✅ | Testado |
| Tipografia Fluida (clamp) | código | `tokens.css` | 1.0 | ✅ | Testado |
| Dark Mode Nativo (prefers-color-scheme + .dark) | código | `tokens.css` + `globals.css` | 1.0 | ✅ | Testado |
| ThemeProvider (Context + hook useTheme preparado) | código | `globals.css` / `layout.tsx` | 1.0 | 🟡 | Preparado |
| Documentação Tokens | documento | `90-Code/meu-portfolio/docs/design-tokens.md` | — | ⚪ | Pendente |
| Página Visualização Tokens | código | `90-Code/meu-portfolio/src/app/design-tokens/page.tsx` | — | ⚪ | Pendente |

### Fase 3 — Componentes Base 🟡

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Layout: Header, Footer, Container, Section, Main | código | `90-Code/meu-portfolio/src/app/page.tsx` (inline) | 1.0 | 🟡 | Para extrair |
| UI Primitivos: Button, Link, Input, Textarea, Card | código | `90-Code/meu-portfolio/src/app/page.tsx` (inline) | 1.0 | 🟡 | Para extrair |
| Formulário: ContactForm (HTML5 + honeypot) | código | `90-Code/meu-portfolio/src/app/page.tsx` (inline) | 1.0 | 🟡 | Para extrair |
| SEO Component + Sitemap + Robots | código | `90-Code/meu-portfolio/src/app/layout.tsx` | 1.0 | ✅ | Parcial |
| ThemeToggle (preparado) | código | — | — | ⚪ | Pendente |

### Fase 4 — Páginas MVP ✅ (MVP inline no page.tsx)

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Hero Section | código | `90-Code/meu-portfolio/src/app/page.tsx` | 1.0 | ✅ | Testado |
| Sobre Section | código | `90-Code/meu-portfolio/src/app/page.tsx` | 1.0 | ✅ | Testado |
| Projetos Section + MDX (3 mocks) | código | `page.tsx` + `content/projects/` | 1.0 | ✅ | Testado |
| Contato Section | código | `90-Code/meu-portfolio/src/app/page.tsx` | 1.0 | ✅ | Testado |
| Config Site (config.ts) | código | `90-Code/meu-portfolio/src/content/config.ts` | 1.0 | ✅ | Testado |
| Projetos Mock (MDX) | conteúdo | `90-Code/meu-portfolio/src/content/projects/` | 1.0 | ✅ | Testado |

### Fase 5 — Deploy & Polish ⚪

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Vercel Preview + Production | infra | Vercel Dashboard | — | ⚪ | — |
| Domínio Próprio + SSL | infra | DNS + Vercel | — | ⚪ | — |
| SEO Completo (sitemap, robots, OG, JSON-LD) | código | `90-Code/meu-portfolio/src/app/` | — | ⚪ | — |
| Otimização Performance (images, fonts, splitting) | código | `90-Code/meu-portfolio/` | — | ⚪ | — |
| Analytics Privacy-First (Plausible/Umami) | código | — | — | ⚪ | — |
| Lighthouse CI (GitHub Actions) | infra | `.github/workflows/lighthouse.yml` | — | ⚪ | — |
| CI/CD Pipeline (lint, typecheck, build) | infra | `.github/workflows/ci.yml` | — | ⚪ | — |
| Conteúdo Real (bio, foto, projetos, skills) | conteúdo | `config.ts` + `content/projects/` | — | ⚪ | — |
| Auditoria Final (Lighthouse ≥ 90) | qa | Relatório Lighthouse | — | ⚪ | — |
| Documentação Deploy + Rollback | documento | `90-Code/meu-portfolio/README.md` | — | ⚪ | — |

---

## 📊 Resumo

| Fase | Total | Concluídos | Em Andamento | Pendentes |
|------|-------|------------|--------------|-----------|
| Setup | 12 | 12 | 0 | 0 |
| Design System | 10 | 9 | 1 | 0 |
| Componentes Base | 5 | 0 | 1 | 4 |
| Páginas MVP | 6 | 6 | 0 | 0 |
| Deploy & Polish | 12 | 0 | 0 | 12 |
| **Total** | **45** | **27** | **2** | **16** |

---

## 🔗 Rastreabilidade Rápida

- **Charter:** [[../00-visao.md]]
- **Roadmap:** [[../01-roadmap.md]]
- **Riscos:** [[../03-riscos.md]]
- **Decisões:** [[../02-decisoes/]]
- **Backlog:** [[../04-backlog/]]
- **Retrospectivas:** [[../06-retrospectivas/]]
- **Código:** `90-Code/meu-portfolio/`

---

## 📝 Notas de Versão

### v1.0 (2026-12-30)
- Index criado com todos entregáveis das 5 fases mapeados
- Fase 1 (Setup) iniciada — charter, roadmap, riscos, ADR 001 concluídos
- 5 backlog épicos criados
- Projeto pronto para iniciar desenvolvimento

### v1.1 (2026-12-31)
- Correção de identidade: Michel Fiquene → Elias Carlos em todos os arquivos
- Atualização de timestamps (updated: 20261231-0007)
- Repo GitHub: `eliascarlos/meu-portfolio`
- Domínio sugerido: `eliascarlos.dev`

### v1.2 (2026-12-31)
- **Setup:** Repo criado, Next.js 15 instalado, estrutura completa, push realizado
- **Design System:** Tokens, reset, utilities, globals, Inter font, dark mode — 90% concluído
- **Páginas MVP:** Hero, Sobre, Projetos (3 MDX), Contato — 100% funcional inline
- **Dev server:** Next.js 15.5.31 (Webpack) rodando sem erros
- **Próximo:** Extrair componentes do page.tsx, ESLint/Prettier/Husky, README

### v1.3 (2027-01-02)
- **Setup 100%:** ESLint Airbnb + Prettier + Husky + lint-staged + README.md — 100% concluído
- **Design System 90%:** Tokens, reset, utilities, globals, Inter font, dark mode — 90% concluído
- **Páginas MVP 100%:** Hero, Sobre, Projetos (3 MDX), Contato — 100% funcional inline
- **Dev server:** Next.js 15.5.31 (Webpack) rodando sem erros
- **Checks:** `npm run check` (type-check + lint + format:check) — todos passam
- **Próximo:** Extrair componentes do page.tsx para src/components/, CI/CD, Deploy Vercel