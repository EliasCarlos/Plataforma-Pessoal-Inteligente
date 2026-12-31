---
id: 20261230-2359
title: Deploy & Polish — Vercel, Domínio, SEO, Performance, Analytics
area: projetos
type: backlog
tags: [projeto, backlog, deploy, vercel, seo, performance]
status: planejado
created: 20261230-2359
updated: 20261230-2359
projeto: "Meu Portfólio"
epico: "Deploy & Polish"
prioridade: alta
---

# Backlog: Deploy & Polish — Vercel, Domínio, SEO, Performance, Analytics

> Épico/Feature do projeto **Meu Portfólio**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Deploy em produção na Vercel com domínio próprio, SEO completo, performance otimizada, analytics privacy-friendly, e substituição de mocks por conteúdo real.

---

## 📦 Escopo

### Incluído

- [ ] **Vercel**: projeto conectado ao GitHub, preview deployments, production deploy
- [ ] **Domínio**: domínio próprio configurado (ex: `michelfiquene.dev`), DNS, SSL automático
- [ ] **SEO completo**: sitemap.xml, robots.txt, meta tags por página, OG images dinâmicas, JSON-LD
- [ ] **Performance**: `next/image` otimizado, fonts self-hosted, code splitting, ISR para projetos
- [ ] **Analytics**: Plausible/Umami (privacy-first, sem cookies, LGPD compliant)
- [ ] **Lighthouse CI**: GitHub Action rodando em PRs (≥ 90 em todas categorias)
- [ ] **Conteúdo real**: substituir todos mocks por dados reais (bio, projetos, foto, skills)
- [ ] **Monitoramento**: Vercel Analytics + Speed Insights (gratuito)
- [ ] **PWA** (opcional): manifest, service worker, instalável

### Não Incluído (fora de escopo)

- [ ] Blog/artigos (v2)
- [ ] Internacionalização (v2)
- [ ] CMS headless (v2)
- [ ] Testes E2E (Playwright — v2)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar projeto Vercel + conectar repo GitHub | infra | 🔴 Alta | 10min | ⚪ Pendente | Michel |
| T02 | Configurar variáveis de ambiente na Vercel (se houver) | infra | 🟡 Média | 10min | ⚪ Pendente | Michel |
| T03 | Deploy preview funcionando em PRs | infra | 🔴 Alta | 5min | ⚪ Pendente | Michel |
| T04 | Deploy production + domínio próprio + SSL | infra | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T05 | `sitemap.ts` dinâmico (todas rotas + projetos MDX) | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T06 | `robots.txt` via metadata API | dev | 🟡 Média | 10min | ⚪ Pendente | Michel |
| T07 | OG images dinâmicas (`app/opengraph-image.tsx`) | dev | 🟡 Média | 45min | ⚪ Pendente | Michel |
| T08 | JSON-LD: Person (home), WebSite (todas), Project (projetos) | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T09 | Otimização imagens: `next/image` + blur placeholders + AVIF/WebP | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T10 | Fontes: `next/font` Inter self-hosted + preload + `font-display: swap` | dev | 🔴 Alta | 20min | ⚪ Pendente | Michel |
| T11 | Code splitting: dynamic imports para componentes pesados | dev | 🟡 Média | 30min | ⚪ Pendente | Michel |
| T12 | ISR para projetos (`revalidate: 3600` ou `on-demand`) | dev | 🟢 Baixa | 30min | ⚪ Pendente | Michel |
| T13 | Integrar Plausible/Umami (script async, sem cookies) | dev | 🟡 Média | 20min | ⚪ Pendente | Michel |
| T14 | GitHub Action: Lighthouse CI em PRs (threshold ≥ 90) | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T15 | GitHub Action: typecheck + lint + build em PRs | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T16 | Substituir mocks: bio real, foto real, skills reais, projetos reais | doc | 🔴 Alta | contínuo | ⚪ Pendente | Michel |
| T17 | Auditoria final: Lighthouse ≥ 90 (Perf, A11y, SEO, BP) | qa | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T18 | Teste cross-browser: Chrome, Firefox, Safari (mobile + desktop) | qa | 🟡 Média | 45min | ⚪ Pendente | Michel |
| T19 | Documentar processo de deploy + rollback no `README.md` | doc | 🟢 Baixa | 20min | ⚪ Pendente | Michel |
| T20 | (Opcional) PWA: manifest + service worker + instalável | dev | 🟢 Baixa | 60min | ⚪ Pendente | Michel |

---

## ✅ Critérios de Aceite

1. [ ] Site acessível em domínio próprio com HTTPS válido
2. [ ] Preview deployments automáticos em todos PRs
3. [ ] `sitemap.xml` gerado dinamicamente + `robots.txt` correto
4. [ ] OG images dinâmicas funcionando (compartilhamento social bonito)
5. [ ] JSON-LD válido (testado no Rich Results Test)
6. [ ] Imagens otimizadas: AVIF/WebP, responsive, blur placeholder, lazy load
7. [ ] Fontes self-hosted, preload, `font-display: swap`, sem layout shift
8. [ ] Lighthouse CI passa em PRs (≥ 90 nas 4 categorias)
9. [ ] Analytics privacy-first rodando (Plausible/Umami)
10. [ ] Conteúdo 100% real (sem placeholders/mocks)
11. [ ] Cross-browser testado (Chrome, Firefox, Safari)
12. [ ] `README.md` documenta: deploy, rollback, env vars, comandos úteis

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T01-T04 | Páginas MVP concluídas | Bloqueia |
| T05-T08 | T04 | Bloqueia |
| T09-T12 | T04 | Bloqueia |
| T13 | T04 | Bloqueia |
| T14-T15 | T01 | Bloqueia |
| T16 | Conteúdo real pronto | Bloqueia |
| T17-T18 | T16 | Bloqueia |
| T19 | T01-T18 | Bloqueia |
| T20 | T17 | Bloqueia |

---

## 📝 Notas & Decisões

- **Domínio**: sugerido `michelfiquene.dev` ou `michelfiquene.tech` (`.dev` requer HTTPS)
- **DNS**: Vercel nameservers ou A/CNAME records
- **OG Images**: `app/opengraph-image.tsx` gera SVG dinâmico com título da página
- **ISR**: `export const revalidate = 3600` em `app/projetos/[slug]/page.tsx` (futuro)
- **Plausible**: self-hosted ou cloud (plano grátis até 10k pageviews/mês)
- **Umami**: alternative, self-hosted grátis
- **Lighthouse CI**: `lighthouse-ci` GitHub Action; budgets em `lighthouse-ci.js`
- **Rollback**: Vercel → Deployments → "Promote to Production" anterior
- **Env vars**: `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_GA_ID` (se usar), `PLAUSIBLE_DOMAIN`

---

## 📊 Progresso

- **Total tasks:** 20
- **Concluídas:** 0
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 0%

---

## 🔗 Referências

- Épico pai: Deploy & Polish
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- Páginas: [[Paginas MVP.md]]
- Componentes: [[Componentes Base.md]]