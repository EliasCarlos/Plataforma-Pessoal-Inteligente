---
id: 20261230-2359
title: Meu Portfólio
area: projetos
type: projeto
tags: [portfolio, nextjs, typescript, css-modules, vercel]
status: ativo
created: 20261230-2359
updated: 20270102-1242
objetivo: "Portfólio pessoal minimalista com sistema de design próprio, mobile-first, deploy na Vercel"
sucesso: "Site no ar com Hero, Sobre, Projetos, Contato; design tokens funcionando; código versionado e documentado"
stakeholders: ["Elias Carlos"]
area_responsavel: pessoal
data_inicio: 2026-12-30
data_fim_prevista: 2027-02-28
fase_atual: setup
repo_url: "git@github.com:EliasCarlos/meu-portfolio.git"
repo_branch: "main"
code_folder: "meu-portfolio"
code_local_path: "90-Code/meu-portfolio"
deploy_url: ""
code_status:
  cloned: true
  path: "90-Code/meu-portfolio"
  branch: "main"
  clean: true
  ahead: 0
  behind: 0
  last_check: "20261231-0135"
---

# Meu Portfólio

> **Charter do Projeto** — Portfólio pessoal minimalista, mobile-first, com sistema de design próprio (tokens), construído com Next.js + TypeScript + CSS Modules.

---

## 🎯 Objetivo

Criar um portfólio pessoal profissional, performático e de fácil manutenção, que sirva como vitrine de projetos e habilidades técnicas. O foco é **qualidade de código**, **design system consistente** e **experiência mobile-first**.

---

## ✅ Critérios de Sucesso

- [x] Site rodando localmente (Next.js 15 + Webpack)
- [x] Hero, Sobre, Projetos, Contato funcionando
- [x] Design tokens (cores, tipografia, spacing) implementados e documentados
- [x] Mobile-first responsivo em todos os breakpoints
- [x] Dark mode nativo via `prefers-color-scheme`
- [x] Código versionado no GitHub com histórico limpo
- [x] Documentação técnica no vault (ADRs, decisões, roadmap)
- [ ] Site deployado na Vercel com domínio próprio
- [ ] Lighthouse ≥ 90 em Performance, Acessibilidade, SEO
- [ ] Conteúdo mock substituído por conteúdo real

---

## 👥 Stakeholders

| Papel | Nome | Responsabilidade |
|-------|------|------------------|
| Sponsor | Elias Carlos | Decisão final, priorização, conteúdo |
| Lead | Elias Carlos | Arquitetura, desenvolvimento, deploy |
| Design | Elias Carlos | Tokens, componentes, estilo visual |

---

## 📅 Cronograma Macro

| Fase | Início Previsto | Fim Previsto | Status |
|------|-----------------|--------------|--------|
| Setup | 2026-12-30 | 2027-01-10 | ✅ Concluída |
| Design System | 2027-01-10 | 2027-01-24 | ✅ Concluída |
| Componentes Base | 2027-01-24 | 2027-02-07 | 🟡 Em andamento |
| Páginas MVP | 2027-02-07 | 2027-02-21 | ✅ Concluída (MVP inline) |
| Deploy & Polish | 2027-02-21 | 2027-02-28 | ⚪ Pendente |

---

## 📂 Estrutura do Projeto

```
Meu Portfólio/
├── 00-visao.md           ← ESTE ARQUIVO (charter)
├── 01-roadmap.md         ← Fases, marcos, dependências
├── 02-decisoes/          ← ADRs (um por decisão arquitetural)
├── 03-riscos.md          ← Matriz de riscos
├── 04-backlog/           ← Um arquivo por épico/feature
├── 05-reunioes/          ← Meeting notes (auto-reuniões de planejamento)
├── 06-retrospectivas/    ← Retrospectivas por fase
├── 07-entregaveis/       ← Index + outputs
└── 99-arquivo/           ← Coisas encerradas/obsoletas
```

---

## 🔗 Links Rápidos

- Roadmap: [[01-roadmap.md]]
- Riscos: [[03-riscos.md]]
- Decisões: [[02-decisoes/]]
- Backlog: [[04-backlog/]]
- Entregáveis: [[07-entregaveis/index.md]]

---

## 📝 Notas Livres

Projeto nasceu da necessidade de ter um portfólio próprio bem construído, que demonstre habilidades técnicas (Next.js, TypeScript, CSS Modules, design systems) e sirva de base para evolução contínua. O vault é a memória do projeto — decisões, riscos, backlog e retrospectivas ficam aqui. O código fica em `90-Code/meu-portfolio/` com seu próprio repo Git.

**Stack definida:** Next.js 15 (App Router), TypeScript strict, CSS Modules, MDX para conteúdo, React Hook Form + Zod, Vercel deploy.

**Princípios:** Mobile-first, minimalista, tokens first, acessibilidade nativa, performance first.

**Conquistas até agora (2027-01-02):**
- ✅ Repo GitHub privado: `eliascarlos/meu-portfolio`
- ✅ Next.js 15.5.31 (Webpack) + React 18 + TypeScript strict
- ✅ Design System completo (tokens, reset, utilities, globals)
- ✅ Página MVP: Hero, Sobre, Projetos (3 mocks MDX), Contato
- ✅ Dev server funcional (Next.js 15 Webpack — sem bugs do Turbopack)
- ✅ Dark mode nativo, mobile-first, responsivo
- ✅ **ESLint Airbnb + Prettier + Husky + lint-staged** — checks passam
- ✅ **README.md completo** — documentação de stack, scripts, deploy
- ✅ **Todos checks passam:** `npm run check` (type-check + lint + format:check)