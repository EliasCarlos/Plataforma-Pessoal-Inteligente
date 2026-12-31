---
id: 20261230-2359
title: Roadmap — Meu Portfólio
area: projetos
type: plano
tags: [projeto, roadmap, portfolio]
status: ativo
created: 20261230-2359
updated: 20261231-0007
projeto: Meu Portfólio
---

# Roadmap — Meu Portfólio

> Plano operacional: fases, marcos, entregas, dependências. Atualizado a cada mudança de escopo/data.

---

## 🗓️ Fases & Marcos

| Fase | Marco | Entrega | Data Alvo | Status | Dependências |
|------|-------|---------|-----------|--------|--------------|
| Setup | Kickoff | Charter + ADR 001 + Repo GitHub | 2026-12-30 | 🟡 | — |
| Setup | Ambiente | Next.js + TS + ESLint + Prettier + Husky | 2027-01-03 | ⚪ | Kickoff |
| Setup | Estrutura | Pastas src/, content/, public/, tokens/ | 2027-01-05 | ⚪ | Ambiente |
| Design System | Tokens | tokens.css + theme provider + dark mode | 2027-01-17 | ⚪ | Estrutura |
| Design System | Tipografia | Inter font + clamp() fluido + escala | 2027-01-20 | ⚪ | Tokens |
| Design System | Espaçamento | Sistema 4px + container + utilities | 2027-01-24 | ⚪ | Tipografia |
| Componentes Base | Layout | Header, Footer, Container, Section | 2027-01-31 | ⚪ | Design System |
| Componentes Base | UI Primitivos | Button, Link, Input, Textarea, Card | 2027-02-03 | ⚪ | Layout |
| Componentes Base | Formulário | ContactForm com RHF + Zod + validação | 2027-02-07 | ⚪ | UI Primitivos |
| Páginas MVP | Hero | Hero section com CTA + animação entrada | 2027-02-10 | ⚪ | Componentes Base |
| Páginas MVP | Sobre | About section com bio, skills, stack | 2027-02-14 | ⚪ | Hero |
| Páginas MVP | Projetos | Grid + cards MDX + fallback vazio | 2027-02-18 | ⚪ | Sobre |
| Páginas MVP | Contato | Formulário funcional + links sociais | 2027-02-21 | ⚪ | Projetos |
| Deploy & Polish | Vercel | Deploy preview + production + domínio | 2027-02-24 | ⚪ | Páginas MVP |
| Deploy & Polish | Qualidade | Lighthouse ≥ 90 + a11y + SEO + meta tags | 2027-02-26 | ⚪ | Vercel |
| Deploy & Polish | Conteúdo | Substituir mocks por conteúdo real | 2027-02-28 | ⚪ | Qualidade |

---

## 📦 Entregas por Fase

### Fase 1 — Setup 🟡

- [x] Charter (00-visao.md)
- [x] Roadmap (01-roadmap.md)
- [x] Riscos (03-riscos.md)
- [x] ADR 001: Stack e Arquitetura
- [ ] Repo GitHub criado + clone local
- [ ] Next.js 14+ App Router + TypeScript strict
- [ ] ESLint (airbnb/next) + Prettier + Husky (pre-commit)
- [ ] Estrutura de pastas: `src/{app,components,content,styles,utils}`, `public/`

### Fase 2 — Design System ⚪

- [ ] `src/styles/tokens.css` com cores, tipografia, spacing, radius, transitions
- [ ] Theme provider (React Context) para dark mode
- [ ] Dark mode nativo via `prefers-color-scheme` + toggle manual (futuro)
- [ ] Fonte Inter (self-hosted via `next/font` ou Google Fonts)
- [ ] Tipografia fluida com `clamp()` para mobile/desktop
- [ ] Sistema de spacing 4px base + container max-width 72rem
- [ ] Border radius scale + transition tokens
- [ ] Documentação dos tokens em `docs/design-tokens.md`

### Fase 3 — Componentes Base ⚪

- [ ] Layout: `Header`, `Footer`, `Container`, `Section`, `Main`
- [ ] Primitivos: `Button` (variants: primary, secondary, ghost), `Link`, `Input`, `Textarea`, `Label`
- [ ] `Card` (projeto, blog, genérico) + `CardGrid` responsivo
- [ ] `ContactForm` com React Hook Form + Zod schema + toast feedback
- [ ] `SEO` component (meta tags, OG, Twitter, JSON-LD)
- [ ] `ThemeToggle` (preparado para futura implementação)

### Fase 4 — Páginas MVP ⚪

- [ ] **Hero**: nome, título, bio curta, CTA "Ver projetos", animação de entrada
- [ ] **Sobre**: bio longa, skills (tags), stack (ícones), foto placeholder
- [ ] **Projetos**: grid responsivo, cards com imagem, título, descrição, stack tags, links (repo/deploy), estado vazio bonito
- [ ] **Contato**: formulário (nome, email, assunto, mensagem) + validação + feedback + links sociais (GitHub, LinkedIn, Email)
- [ ] **Layout global**: Header fixo com navegação smooth-scroll, Footer com copyright + links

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