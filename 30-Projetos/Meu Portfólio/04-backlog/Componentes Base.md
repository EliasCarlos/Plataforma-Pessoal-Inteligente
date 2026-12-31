---
id: 20261230-2359
title: Componentes Base — Layout, UI Primitivos, Formulário, SEO
area: projetos
type: backlog
tags: [projeto, backlog, componentes, ui, react]
status: planejado
created: 20261230-2359
updated: 20261230-2359
projeto: "Meu Portfólio"
epico: "Componentes Base"
prioridade: alta
---

# Backlog: Componentes Base — Layout, UI Primitivos, Formulário, SEO

> Épico/Feature do projeto **Meu Portfólio**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Construir a biblioteca de componentes reutilizáveis: layout (Header, Footer, Container), UI primitivos (Button, Input, Card), formulário de contato (RHF + Zod), e componentes de SEO.

---

## 📦 Escopo

### Incluído

- [ ] **Layout**: `Header` (nav, logo, links smooth-scroll), `Footer` (copyright, links sociais), `Container` (max-width + padding), `Section` (semântica + spacing), `Main` (wrapper)
- [ ] **UI Primitivos**: `Button` (variants: primary, secondary, ghost, sizes), `Link` (estilizado, focus-visible), `Input` + `Label`, `Textarea`, `Card` (projeto, blog, genérico), `CardGrid` (responsivo: 1/2/3 colunas)
- [ ] **Formulário**: `ContactForm` (React Hook Form + Zod schema), `FormField` (wrapper label+input+error), validação client-side, toast/sucesso/erro, honeypot anti-spam
- [ ] **SEO**: `SEO` component (meta tags, OG, Twitter, JSON-LD Person/WebSite), `sitemap.ts` dinâmico, `robots.txt`
- [ ] **Theme**: `ThemeProvider` (já no Design System), `ThemeToggle` (UI preparada, hidden até implementar)
- [ ] **Acessibilidade**: focus-visible em todos, ARIA labels, semântica HTML, contraste validado

### Não Incluído (fora de escopo)

- [ ] Páginas completas (épico separado)
- [ ] Animações de entrada (Framer Motion — futuro)
- [ ] Blog/MDX components (futuro)

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | `Container` component (max-width + padding responsivo) | dev | 🔴 Alta | 15min | ⚪ Pendente | Michel |
| T02 | `Section` component (semântica + spacing tokens) | dev | 🔴 Alta | 15min | ⚪ Pendente | Michel |
| T03 | `Header` fixo + nav links smooth-scroll + logo | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T04 | `Footer` (copyright + links sociais + back to top) | dev | 🟡 Média | 30min | ⚪ Pendente | Michel |
| T05 | `Main` wrapper (layout principal) | dev | 🟢 Baixa | 10min | ⚪ Pendente | Michel |
| T06 | `Button` (primary, secondary, ghost, sizes, loading state) | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T07 | `Link` component (estilizado, focus-visible, underline hover) | dev | 🟡 Média | 20min | ⚪ Pendente | Michel |
| T08 | `Input` + `Label` + `Textarea` (CSS Modules + tokens) | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T09 | `Card` genérico + `ProjectCard` + `CardGrid` responsivo | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T10 | `FormField` wrapper (label + input + error message + hint) | dev | 🔴 Alta | 30min | ⚪ Pendente | Michel |
| T11 | Zod schema: `contactSchema` (nome, email, assunto, mensagem) | dev | 🔴 Alta | 20min | ⚪ Pendente | Michel |
| T12 | `ContactForm` com RHF + Zod + validação + submit handler | dev | 🔴 Alta | 60min | ⚪ Pendente | Michel |
| T13 | Toast/feedback (sucesso, erro, loading) — CSS only | dev | 🟡 Média | 30min | ⚪ Pendente | Michel |
| T14 | Honeypot anti-spam no formulário | dev | 🟢 Baixa | 15min | ⚪ Pendente | Michel |
| T15 | `SEO` component (title, description, OG, Twitter, JSON-LD) | dev | 🔴 Alta | 45min | ⚪ Pendente | Michel |
| T16 | `sitemap.ts` dinâmico (Next.js metadata API) | dev | 🟡 Média | 20min | ⚪ Pendente | Michel |
| T17 | `robots.txt` (next.js metadata API) | dev | 🟢 Baixa | 10min | ⚪ Pendente | Michel |
| T18 | `ThemeToggle` component (hidden, preparado para futuro) | dev | 🟢 Baixa | 20min | ⚪ Pendente | Michel |
| T19 | Auditoria a11y: focus-visible, ARIA, semântica, contraste | qa | 🔴 Alta | 30min | ⚪ Pendente | Michel |

---

## ✅ Critérios de Aceite

1. [ ] `Header` fixo, navegação smooth-scroll para `#hero`, `#sobre`, `#projetos`, `#contato`
2. [ ] `Footer` com copyright ano dinâmico, links GitHub/LinkedIn/Email
3. [ ] `Container` limita largura em `72rem` com padding responsivo
4. [ ] `Button` tem 3 variants + 3 sizes + loading disabled state + focus-visible
5. [ ] `Input`/`Textarea` usam tokens, mostram erro/validação, têm `Label` associada
6. [ ] `CardGrid`: 1 col (mobile) → 2 col (tablet) → 3 col (desktop)
6. [ ] `ContactForm`: validação Zod (required, email, minLength), submit assíncrono, feedback visual
7. [ ] Honeypot field invisível previne spam básico
8. [ ] `SEO` component gera: title, description, canonical, OG (title, desc, image, type), Twitter, JSON-LD Person/WebSite
9. [ ] `sitemap.ts` inclui todas as rotas estáticas + dinâmicas (projetos)
10. [ ] Todos componentes passam auditoria a11y (axe/lighthouse ≥ 90)

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T01-T05 | Design System concluído | Bloqueia |
| T06-T10 | T01-T05 | Bloqueia |
| T11-T14 | T10, Design System | Bloqueia |
| T15-T17 | Design System | Bloqueia |
| T18 | ThemeProvider (Design System) | Bloqueia |
| T19 | T01-T18 | Bloqueia |

---

## 📝 Notas & Decisões

- **CSS Modules** para cada componente: `[Component].module.css` + tokens via `var(--token)`
- **Variants** via `data-attribute` ou props mapeadas para classes CSS
- **Focus-visible** obrigatório em todos elementos interativos
- **RHF + Zod**: `useForm` + `zodResolver`; schema em `src/utils/validation.ts`
- **Submit**: `fetch` para API Route (`app/api/contact/route.ts`) ou Formspree/Netlify Forms
- **Toast**: CSS-only (keyframes) + portal no `ContactForm`; sem lib externa
- **SEO**: `metadata` export no `layout.tsx` + `page.tsx` + `generateMetadata` para dinâmicas
- **JSON-LD**: `Person` (home) + `WebSite` (todas) + `Project` (futuro)

---

## 📊 Progresso

- **Total tasks:** 19
- **Concluídas:** 0
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 0%

---

## 🔗 Referências

- Épico pai: Componentes Base
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
- ADR: [[../02-decisoes/ADR 001 - Stack e Arquitetura.md]]
- Design System: [[Design System.md]]