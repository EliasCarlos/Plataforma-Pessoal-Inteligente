---
id: 20261230-2359
title: Páginas MVP — Hero, Sobre, Projetos, Contato
area: projetos
type: backlog
tags: [projeto, backlog, paginas, mvp, nextjs]
status: planejado
created: 20261230-2359
updated: 20261230-2359
projeto: "Meu Portfólio"
epico: "Páginas MVP"
prioridade: alta
---

# Backlog: Páginas MVP — Hero, Sobre, Projetos, Contato

> Épico/Feature do projeto **Meu Portfólio**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Implementar as 4 páginas/seções do MVP (single-page com anchor links): Hero, Sobre, Projetos, Contato. Conteúdo inicial em mock, substituível via MDX/config.

---

## 📦 Escopo

### Incluído

- [ ] **Hero** (`#hero`): nome, título, bio curta (1-2 linhas), CTA "Ver projetos" (scroll suave), animação de entrada (fade-up), foto/avatar placeholder
- [ ] **Sobre** (`#sobre`): bio longa (2-3 parágrafos), skills (tags clicáveis/filtráveis), stack (ícones tecnologias), foto placeholder, CTA secundário
- [ ] **Projetos** (`#projetos`): grid responsivo (`CardGrid`), cards com imagem, título, descrição curta, stack tags, links (repo + deploy), estado vazio bonito (ilustração + mensagem), carregamento via MDX (`content/projects/`)
- [ ] **Contato** (`#contato`): `ContactForm` integrado, validação RHF+Zod, feedback toast, honeypot, links sociais (GitHub, LinkedIn, Email, Twitter opcional), CTA "Voltar ao topo"
- [ ] **Layout global**: `app/layout.tsx` com `Header`, `Main`, `Footer`, `ThemeProvider`, `SEO` defaults
- [ ] **Navegação**: smooth-scroll via CSS (`scroll-behavior: smooth`) + `Header` links
- [ ] **Conteúdo mock**: dados realistas em `content/config.ts` + `content/projects/*.mdx` (placeholders)
- [ ] **Responsivo**: testado em 375px, 768px, 1024px, 1440px

### Não Incluído (fora de escopo)

- [ ] Blog/artigos (futuro)
- [ ] Animações complexas (Framer Motion — v2)
- [ ] Internacionalização (i18n — futuro)
- [ ] Páginas de projeto individual (futuro)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | `app/layout.tsx` root: providers, Header, Main, Footer, SEO defaults | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T02 | `app/page.tsx` home: composição Hero + Sobre + Projetos + Contato | dev | 🔴 Alta | 20min | ⚪ Pendente | Michel |
| T03 | `content/config.ts` — site config (nome, title, bio, links sociais, skills) | dev | 🔴 Alta | 20min | ⚪ Pendente | Michel |
| T04 | `content/projects/` — 3-4 arquivos `.mdx` mock (placeholder) | dev | 🟡 Média | 30min | ⚪ Pendente | Michel |
| T05 | `src/utils/mdx.ts` — compilação MDX + frontmatter tipado | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T06 | **Hero section**: nome, título, bio curta, CTA, animação entrada | dev | 🔴 Alta | 60min | ⚪ Pendente | Michel |
| T07 | **Sobre section**: bio longa, skills tags, stack ícones, foto placeholder | dev | 🔴 Alta | 60min | ⚪ Pendente | Michel |
| T08 | **Projetos section**: grid + cards MDX + estado vazio | dev | 🔴 Alta | 60min | ⚪ Pendente | Michel |
| T09 | **Contato section**: ContactForm integrado + links sociais + back to top | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T10 | Smooth-scroll CSS + offset para Header fixo | dev | 🟡 Média | 15min | ⚪ Pendente | Michel |
| T11 | Meta tags dinâmicas por seção (Open Graph, Twitter) | dev | 🟡 Média | 30min | ⚪ Pendente | Michel |
| T12 | Testes responsivos: 375, 768, 1024, 1440px (devtools + real device) | qa | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T13 | Lighthouse local: Performance, A11y, SEO, Best Practices ≥ 90 | qa | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T14 | Substituir mocks por conteúdo real (quando disponível) | doc | 🟢 Baixa | contínuo | ⚪ Pendente | Michel |

---

## ✅ Critérios de Aceite

1. [ ] Single-page carrega em `< 3s` (3G lento) — Lighthouse Performance ≥ 90
2. [ ] Hero: animação entrada suave (fade-up), CTA scrolla para `#projetos`
3. [ ] Sobre: bio longa legível, skills como tags, stack com ícones (SVG inline)
4. [ ] Projetos: grid responsivo (1/2/3 col), cards com hover sutil, estado vazio amigável
5. [ ] Contato: formulário funcional, validação client + server, feedback visual, honeypot
6. [ ] Navegação smooth-scroll funciona em todos links internos
7. [ ] Header fixo com backdrop blur (tokens), links ativos destacados
8. [ ] Footer com copyright dinâmico, links sociais com `rel="me noopener noreferrer"`
9. [ ] Dark mode nativo funciona sem flash (tokens + `prefers-color-scheme`)
10. [ ] Lighthouse: Performance ≥ 90, Acessibilidade ≥ 90, SEO ≥ 90, Best Practices ≥ 90

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T01-T05 | Componentes Base + Design System | Bloqueia |
| T06-T09 | T01-T05 | Bloqueia |
| T10 | T01, T03 | Bloqueia |
| T11 | T06-T09 | Bloqueia |
| T12-T13 | T06-T11 | Bloqueia |
| T14 | Conteúdo real disponível | Bloqueia |

---

## 📝 Notas & Decisões

- **Single-page** com `id` anchors: `#hero`, `#sobre`, `#projetos`, `#contato`
- **MDX para projetos**: `content/projects/projeto-1.mdx` com frontmatter tipado
- **Config centralizada**: `content/config.ts` exporta `siteConfig` (nome, bio, links, skills)
- **Imagens**: `next/image` com `priority` no Hero, `placeholder="blur"` nos cards
- **Animação Hero**: CSS `@keyframes fadeUp` + `animation: fadeUp 0.6s ease-out forwards`
- **Estado vazio Projetos**: ilustração SVG + "Nenhum projeto ainda — acompanhe no GitHub"
- **Mock data**: realista (nomes de projetos plausíveis, stacks reais, descrições coerentes)
- **Acessibilidade**: `section` semântica, `aria-labelledby`, focus order lógico

---

## 📊 Progresso

- **Total tasks:** 14
- **Concluídas:** 0
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 0%

---

## 🔗 Referências

- Épico pai: Páginas MVP
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- Componentes: [[Componentes Base.md]]
- Design System: [[Design System.md]]