---
id: 20261230-2359
title: ADR 001 — Stack e Arquitetura do Portfólio
area: projetos
type: decisao
tags: [projeto, adr, arquitetura, stack, nextjs]
status: ativo
created: 20261230-2359
updated: 20261230-2359
projeto: "Meu Portfólio"
numero: "001"
---

# ADR 001: Stack e Arquitetura do Portfólio

---

## Contexto

Precisamos definir a stack tecnológica e decisões arquiteturais fundamentais para o portfólio pessoal. Critérios: performance, manutenibilidade, demonstração de habilidades técnicas, facilidade de deploy, custo zero/baixo.

---

## Opções Consideradas

| Camada | Opção Escolhida | Alternativas | Justificativa |
|--------|-----------------|--------------|---------------|
| **Framework** | **Next.js 14+ (App Router)** | Remix, Astro, Vite+React | Conhecimento prévio; App Router + RSC; otimizações nativas (Image, Font, Script); ecossistema maduro |
| **Linguagem** | **TypeScript (strict)** | JavaScript | Type safety; documentação viva; refactoring seguro; padrão mercado |
| **Styling** | **CSS Modules + Design Tokens** | Tailwind, Styled Components, Emotion | Controle total; zero runtime; tokens first; manutenível; demonstra habilidade CSS nativa |
| **Conteúdo** | **MDX local (`content/`)** | CMS headless (Sanity, Contentful), Notion API | Versionado no Git; zero custo; flexível; build-time; sem dependência externa |
| **Formulário** | **React Hook Form + Zod** | Formik, React Hook Form + Yup | Performance (uncontrolled); validação schema-first; type-safe; DX excelente |
| **Deploy** | **Vercel** | Netlify, Cloudflare Pages | Integração nativa Next.js; preview deployments; edge functions; free tier generoso |
| **Fontes** | **Inter (via `next/font`)** | System fonts, outras Google Fonts | Performance (self-hosted, preload); design moderno; variável; acessível |
| **Animações** | **CSS nativo + `view-transition` (futuro)** | Framer Motion, Motion One | Zero dependência; performance nativa; progressivo |
| **Analytics** | **Plausible/Umami (privacy-first)** | GA4, Vercel Analytics | LGPD/GDPR compliant; sem cookies; simples; open source |
| **Lint/Format** | **ESLint (next/core-web-vitals) + Prettier + Husky** | Biome, Rome | Padrão Next.js; pre-commit garante qualidade; CI ready |

---

## Decisão

> **Escolha:** Stack definida acima.
> **Justificativa:** Equilibra performance, manutenibilidade, custo zero e demonstração de competências técnicas (Next.js, TypeScript, CSS Modules, Design Systems, MDX, RHF+Zod). Mobile-first e acessibilidade nativas.

---

## Arquitetura de Pastas (Código)

```
90-Code/meu-portfolio/
├── src/
│   ├── app/                    # App Router pages
│   │   ├── layout.tsx          # Root layout + providers
│   │   ├── page.tsx            # Home (Hero + Sobre + Projetos + Contato)
│   │   ├── globals.css         # CSS reset + tokens import
│   │   └── sitemap.ts          # Sitemap dinâmico
│   ├── components/
│   │   ├── layout/             # Header, Footer, Container, Section, Main
│   │   ├── ui/                 # Button, Link, Input, Textarea, Card, Label
│   │   ├── forms/              # ContactForm, FormField
│   │   ├── seo/                # SEO, JSON-LD
│   │   └── theme/              # ThemeProvider, ThemeToggle
│   ├── content/
│   │   ├── projects/           # .mdx files (um por projeto)
│   │   └── config.ts           # Site config (nome, links, etc.)
│   ├── styles/
│   │   ├── tokens.css          # Design tokens (CSS custom properties)
│   │   ├── reset.css           # CSS reset normalizado
│   │   └── utilities.css       # Classes utilitárias (sr-only, container, etc.)
│   ├── utils/
│   │   ├── mdx.ts              # Compilação MDX + frontmatter
│   │   ├── cn.ts               # classnames helper
│   │   └── validation.ts       # Zod schemas
│   └── types/
│       └── index.ts            # Tipos globais (Project, SiteConfig, etc.)
├── public/
│   ├── images/                 # Imagens estáticas (og, favicon, placeholders)
│   └── fonts/                  # Fontes self-hosted (se não usar next/font)
├── .github/
│   └── workflows/              # CI/CD (lint, typecheck, lighthouse)
├── package.json
├── tsconfig.json
├── next.config.js
├── .eslintrc.js
├── .prettierrc
├── README.md
└── .env.example
```

---

## Convenções

| Área | Regra |
|------|-------|
| **Componentes** | PascalCase, um por arquivo, `index.ts` barrel export |
| **CSS Modules** | `[Component].module.css`; tokens via `var(--token-name)` |
| **Tokens** | Prefixo semântico: `--color-*`, `--text-*`, `--space-*`, `--radius-*`, `--transition-*` |
| **Dark mode** | `prefers-color-scheme` no `:root` + class `.dark` para toggle futuro |
| **Mobile-first** | Breakpoints ascendentes: `sm: 640px`, `md: 768px`, `lg: 1024px`, `xl: 1280px` |
| **TypeScript** | `strict: true`; `noUncheckedIndexedAccess`; interfaces para props |
| **Commits** | Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`) |
| **Branches** | `main` (protegida) + `feat/*`, `fix/*`, `chore/*` via PR |

---

## Consequências

### Positivas

- Stack moderna, performática, alinhada com mercado
- Design system próprio demonstra habilidade CSS/arquitetura
- MDX local = zero custo, versionado, flexível
- Vercel + Next.js = deploy trivial, preview automático
- TypeScript strict + ESLint = qualidade de código garantida
- Mobile-first + a11y nativo = profissional desde o dia 1

### Negativas

- Curva de aprendizado: App Router + RSC (mitigado: conhecimento prévio)
- CSS Modules exige mais disciplina que Tailwind (mitigado: tokens + documentação)
- MDX local = build necessário para ver mudanças (mitigado: `next dev` hot reload)
- Duas fontes de verdade: vault (docs) + repo (código) (mitigado: ADRs no vault, código no repo)

---

## Metadados

- **Projeto:** [[../00-visao.md]]
- **Autor:** Michel Fiquene
- **Relacionadas:** ADR 002 (Design Tokens), ADR 003 (Estratégia de Conteúdo MDX), ADR 004 (Formulários e Validação)