---
id: 20261230-2359
title: Roadmap — Meu Portfólio
area: projetos
type: plano
tags: [projeto, roadmap, portfolio]
status: ativo
created: 20261230-2359
updated: 20270102-1242
projeto: Meu Portfólio
---

# Roadmap — Meu Portfólio

> Plano operacional: fases, marcos, entregas, dependências. Atualizado a cada mudança de escopo/data.

---

## 🗓️ Fases & Marcos

| Fase | Marco | Entrega | Data Alvo | Status | Dependências |
|------|-------|---------|-----------|--------|--------------|
| Setup | Kickoff | Charter + ADR 001 + Repo GitHub | 2026-12-30 | ✅ | — |
| Setup | Ambiente | Next.js 15 + TS + ESLint + Prettier + Husky | 2026-12-31 | ✅ | Kickoff |
| Setup | Estrutura | Pastas src/, content/, public/, tokens/ | 2026-12-31 | ✅ | Ambiente |
| Setup | Tooling | ESLint Airbnb + Prettier + Husky + README | 2027-01-02 | ✅ | Estrutura |
| Design System | Tokens | tokens.css + theme provider + dark mode | 2026-12-31 | ✅ | Estrutura |
| Design System | Tipografia | Inter font + clamp() fluido + escala | 2026-12-31 | ✅ | Tokens |
| Design System | Espaçamento | Sistema 4px + container + utilities | 2026-12-31 | ✅ | Tipografia |
| Componentes Base | Layout | Header, Footer, Container, Section | 2027-01-07 | 🟡 | Design System |
| Componentes Base | UI Primitivos | Button, Link, Input, Textarea, Card | 2027-01-10 | 🟡 | Layout |
| Componentes Base | Formulário | ContactForm com RHF + Zod + validação | 2027-01-14 | 🟡 | UI Primitivos |
| Páginas MVP | Hero | Hero section com CTA + animação entrada | 2026-12-31 | ✅ | Componentes Base (inline) |
| Páginas MVP | Sobre | About section com bio, skills, stack | 2026-12-31 | ✅ | Hero |
| Páginas MVP | Projetos | Grid + cards MDX + fallback vazio | 2026-12-31 | ✅ | Sobre |
| Páginas MVP | Contato | Formulário funcional + links sociais | 2026-12-31 | ✅ | Projetos |
| Deploy & Polish | Vercel | Deploy preview + production + domínio | 2027-02-14 | ⚪ | Páginas MVP |
| Deploy & Polish | Qualidade | Lighthouse ≥ 90 + a11y + SEO + meta tags | 2027-02-16 | ⚪ | Vercel |
| Deploy & Polish | Conteúdo | Substituir mocks por conteúdo real | 2027-02-21 | ⚪ | Qualidade |

---

## 📦 Entregas por Fase

### Fase 1 — Setup ✅

- [x] Charter (00-visao.md)
- [x] Roadmap (01-roadmap.md)
- [x] Riscos (03-riscos.md)
- [x] ADR 001: Stack e Arquitetura
- [x] Repo GitHub criado + clone local (`eliascarlos/meu-portfolio`)
- [x] Next.js 15 + TS strict + ESLint (create-next-app)
- [x] ESLint Airbnb + Prettier + Husky + lint-staged
- [x] Estrutura de pastas: `src/{app,components,content,styles,utils,types}`, `public/`
- [x] `.gitignore` completo
- [x] `README.md` completo
- [x] Primeiro commit + push (projeto completo)

### Fase 2 — Design System ✅

- [x] `src/styles/tokens.css` com cores, tipografia, spacing, radius, transitions
- [x] `src/styles/reset.css` — CSS reset normalizado
- [x] `src/styles/utilities.css` — classes utilitárias
- [x] `src/styles/globals.css` — importa tokens + reset + utilities; `:root` + `.dark`
- [x] Fonte Inter via `next/font` (self-hosted, preload, variável)
- [x] Tipografia fluida com `clamp()` para mobile/desktop
- [x] Dark mode nativo via `prefers-color-scheme` + classe `.dark`
- [x] Theme Provider (React Context) preparado para toggle futuro

### Fase 3 — Componentes Base 🟡

- [ ] Layout: `Header`, `Footer`, `Container`, `Section`, `Main` (extrair do page.tsx)
- [ ] UI Primitivos: `Button`, `Link`, `Input`, `Textarea`, `Card` (extrair do page.tsx)
- [ ] Formulário: `ContactForm` com RHF + Zod + validação (extrair do page.tsx)
- [ ] `SEO` component (meta tags, OG, Twitter, JSON-LD) — parcial no layout.tsx
- [ ] `ThemeToggle` (preparado para futura implementação)

### Fase 4 — Páginas MVP ✅ (MVP inline no page.tsx)

- [x] **Hero**: nome, título, bio curta, CTA "Ver projetos", animação entrada (fade-up)
- [x] **Sobre**: bio longa, skills (tags), stack (ícones), links sociais, placeholder foto
- [x] **Projetos**: grid responsivo, cards MDX (3 mocks), estado vazio bonito
- [x] **Contato**: formulário (nome, email, assunto, mensagem) + validação HTML5 + honeypot + links sociais
- [x] **Layout global**: Header fixo (no page.tsx), Footer com copyright + links, smooth-scroll
- [x] **Conteúdo mock**: config.ts + 3 projetos MDX em `content/projects/`

### Fase 5 — Deploy & Polish ⚪

- [ ] Vercel: preview deployments + production + domínio personalizado
- [ ] Analytics: Plausible/Umami (privacy-friendly)
- [ ] SEO: sitemap.xml, robots.txt, meta tags completas, OG images dinâmicas
- [ ] Performance: otimização images (next/image), fonts, code splitting
- [ ] Lighthouse CI: ≥ 90 Performance, Acessibilidade, SEO, Best Practices
- [ ] Acessibilidade: semântica HTML, focus visible, ARIA labels, contraste
- [ ] Conteúdo real: substituir todos os mocks por dados reais

---

## ⚠️ Riscos ao Cronograma

| Risco | Impacto | Probabilidade | Mitigação |
|-------|---------|---------------|-----------|
| Escopo cresce (blog, animações complexas) | Alto | Média | Congelar MVP; features extras → backlog v2 |
| Tempo limitado (trabalho/estudos) | Médio | Alta | Time-boxed: 2h/semana mínimas; foco no MVP |
| Vercel custos inesperados | Baixo | Baixa | Monitorar uso; free tier cobre portfolio |
| Design tokens inconsistentes | Médio | Média | Revisão semanal; documentar decisões |
| Conteúdo real não fica pronto | Médio | Alta | Mocks realistas; iterar após deploy |

---

## 🔗 Referências

- Charter: [[00-visao.md]]
- Riscos: [[03-riscos.md]]
- Decisões: [[02-decisoes/]]
- Backlog: [[04-backlog/]]