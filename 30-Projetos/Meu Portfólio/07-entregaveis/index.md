---
id: 20261230-2359
title: Index de Entregáveis — Meu Portfólio
area: projetos
type: entregavel
tags: [projeto, entregavel, index, portfolio]
status: ativo
created: 20261230-2359
updated: 20261231-0007
projeto: "Meu Portfólio"
fase: setup
tipo: documento
localizacao: "30-Projetos/Meu Portfólio/07-entregaveis"
versao: "1.1"
---

# Index de Entregáveis — Meu Portfólio

> Lista mestra de todos os outputs do projeto. Atualizado a cada entrega.

---

## 📦 Entregáveis por Fase

### Fase 1 — Setup 🟡

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Charter do Projeto | documento | `../00-visao.md` | 1.0 | ✅ | Revisado |
| Roadmap Detalhado | documento | `../01-roadmap.md` | 1.0 | ✅ | Revisado |
| Matriz de Riscos | documento | `../03-riscos.md` | 1.0 | ✅ | Revisado |
| ADR 001: Stack e Arquitetura | decisão | `../02-decisoes/ADR 001 - Stack e Arquitetura.md` | 1.0 | ✅ | Aprovado |
| Repo GitHub + Clone Local | código | `90-Code/meu-portfolio/` | — | ⚪ | — |
| Next.js + TS + Tooling | código | `90-Code/meu-portfolio/` | — | ⚪ | — |
| Estrutura de Pastas src/ | código | `90-Code/meu-portfolio/src/` | — | ⚪ | — |
| Backlog Épico: Setup Inicial | backlog | `../04-backlog/Setup Inicial.md` | 1.0 | 🟡 | Em andamento |
| Backlog Épico: Design System | backlog | `../04-backlog/Design System.md` | 1.0 | ⚪ | Planejado |
| Backlog Épico: Componentes Base | backlog | `../04-backlog/Componentes Base.md` | 1.0 | ⚪ | Planejado |
| Backlog Épico: Páginas MVP | backlog | `../04-backlog/Paginas MVP.md` | 1.0 | ⚪ | Planejado |
| Backlog Épico: Deploy & Polish | backlog | `../04-backlog/Deploy e Polish.md` | 1.0 | ⚪ | Planejado |

### Fase 2 — Design System ⚪

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Design Tokens (cores, tipografia, spacing) | código | `90-Code/meu-portfolio/src/styles/tokens.css` | 1.0 | ⚪ | — |
| CSS Reset + Utilities | código | `90-Code/meu-portfolio/src/styles/` | 1.0 | ⚪ | — |
| Fonte Inter (next/font) | código | `90-Code/meu-portfolio/src/app/layout.tsx` | 1.0 | ⚪ | — |
| Tipografia Fluida (clamp) | código | `tokens.css` | 1.0 | ⚪ | — |
| Dark Mode Nativo | código | `tokens.css` + `globals.css` | 1.0 | ⚪ | — |
| ThemeProvider + Hook | código | `90-Code/meu-portfolio/src/components/theme/` | 1.0 | ⚪ | — |
| Documentação Tokens | documento | `90-Code/meu-portfolio/docs/design-tokens.md` | 1.0 | ⚪ | — |
| Página Visualização Tokens | código | `90-Code/meu-portfolio/src/app/design-tokens/page.tsx` | 1.0 | ⚪ | — |

### Fase 3 — Componentes Base ⚪

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Layout: Header, Footer, Container, Section, Main | código | `90-Code/meu-portfolio/src/components/layout/` | 1.0 | ⚪ | — |
| UI Primitivos: Button, Link, Input, Textarea, Card | código | `90-Code/meu-portfolio/src/components/ui/` | 1.0 | ⚪ | — |
| Formulário: ContactForm (RHF+Zod), FormField | código | `90-Code/meu-portfolio/src/components/forms/` | 1.0 | ⚪ | — |
| SEO Component + Sitemap + Robots | código | `90-Code/meu-portfolio/src/components/seo/` | 1.0 | ⚪ | — |
| ThemeToggle (preparado) | código | `90-Code/meu-portfolio/src/components/theme/` | 1.0 | ⚪ | — |

### Fase 4 — Páginas MVP ⚪

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Hero Section | código | `90-Code/meu-portfolio/src/app/page.tsx` | 1.0 | ⚪ | — |
| Sobre Section | código | `90-Code/meu-portfolio/src/app/page.tsx` | 1.0 | ⚪ | — |
| Projetos Section + MDX | código | `90-Code/meu-portfolio/src/app/page.tsx` + `content/projects/` | 1.0 | ⚪ | — |
| Contato Section | código | `90-Code/meu-portfolio/src/app/page.tsx` | 1.0 | ⚪ | — |
| Config Site (config.ts) | código | `90-Code/meu-portfolio/src/content/config.ts` | 1.0 | ⚪ | — |
| Projetos Mock (MDX) | conteúdo | `90-Code/meu-portfolio/src/content/projects/` | 1.0 | ⚪ | — |

### Fase 5 — Deploy & Polish ⚪

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Vercel Preview + Production | infra | Vercel Dashboard | — | ⚪ | — |
| Domínio Próprio + SSL | infra | DNS + Vercel | — | ⚪ | — |
| SEO Completo (sitemap, robots, OG, JSON-LD) | código | `90-Code/meu-portfolio/src/app/` | 1.0 | ⚪ | — |
| Otimização Performance (images, fonts, splitting) | código | `90-Code/meu-portfolio/` | 1.0 | ⚪ | — |
| Analytics Privacy-First (Plausible/Umami) | código | `90-Code/meu-portfolio/src/components/analytics/` | 1.0 | ⚪ | — |
| Lighthouse CI (GitHub Actions) | infra | `.github/workflows/lighthouse.yml` | 1.0 | ⚪ | — |
| CI/CD Pipeline (lint, typecheck, build) | infra | `.github/workflows/ci.yml` | 1.0 | ⚪ | — |
| Conteúdo Real (bio, foto, projetos, skills) | conteúdo | `config.ts` + `content/projects/` | 1.0 | ⚪ | — |
| Auditoria Final (Lighthouse ≥ 90) | qa | Relatório Lighthouse | 1.0 | ⚪ | — |
| Documentação Deploy + Rollback | documento | `90-Code/meu-portfolio/README.md` | 1.0 | ⚪ | — |

---

## 📊 Resumo

| Fase | Total | Concluídos | Em Andamento | Pendentes |
|------|-------|------------|--------------|-----------|
| Setup | 12 | 4 | 1 | 7 |
| Design System | 8 | 0 | 0 | 8 |
| Componentes Base | 5 | 0 | 0 | 5 |
| Páginas MVP | 6 | 0 | 0 | 6 |
| Deploy & Polish | 12 | 0 | 0 | 12 |
| **Total** | **43** | **4** | **1** | **38** |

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