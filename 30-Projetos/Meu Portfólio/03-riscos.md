---
id: 20261230-2359
title: Riscos — Meu Portfólio
area: projetos
type: risco
tags: [projeto, risco, portfolio]
status: ativo
created: 20261230-2359
updated: 20261231-0007
projeto: "Meu Portfólio"
---

# Matriz de Riscos — Meu Portfólio

> Identificação, avaliação e mitigação de riscos do projeto. Revisar a cada fase.

---

## 📊 Matriz Probabilidade × Impacto

| Probabilidade \ Impacto | Baixo (1) | Médio (2) | Alto (3) | Crítico (4) |
|-------------------------|-----------|-----------|----------|-------------|
| **Quase certo (4)** |  | R02, R05 |  |  |
| **Provável (3)** |  | R01, R04 | R03 |  |
| **Possível (2)** | R06 |  |  |  |
| **Raro (1)** |  |  |  |  |

---

## 📋 Registro de Riscos

| ID | Risco | Prob. (1-4) | Impacto (1-4) | Score | Dono | Status | Mitigação | Plano Contingência |
|----|-------|-------------|---------------|-------|------|--------|-----------|-------------------|
| R01 | Escopo cresce além do MVP (blog, animações, features extras) | 3 | 2 | 6 | Elias | 🟡 Mitigando | Definir MVP congelado; backlog v2 separado; revisão semanal | Congelar escopo; mover extras para v2 |
| R02 | Tempo disponível limitado (trabalho, estudos, vida) | 4 | 2 | 8 | Elias | 🟡 Mitigando | Time-boxed: 2h/semana mínimas; foco em uma task por sessão | Reduzir escopo; estender prazo; priorizar deploy |
| R03 | Design tokens inconsistentes / refatoração constante | 3 | 3 | 9 | Elias | 🔴 Crítico | Tokens first; documentar cada token; revisão semanal de design; PRs pequenos | Freeze tokens na Fase 2; apenas aditivos depois |
| R04 | Conteúdo real (projetos, bio, fotos) não fica pronto a tempo | 3 | 2 | 6 | Elias | 🟡 Mitigando | Mocks realistas desde o início; placeholders visuais; deploy com mocks | Deploy MVP com mocks; substituir iterativamente |
| R05 | Vercel/Deploy: custos inesperados ou limites do free tier | 4 | 1 | 4 | Elias | 🟢 Monitorando | Monitorar usage dashboard; otimizar build size; ISR para páginas estáticas | Migrar para Netlify/Cloudflare Pages se necessário |
| R06 | Acessibilidade/SEO negligenciados no rush do MVP | 2 | 3 | 6 | Elias | 🟡 Mitigando | Checklist a11y/SEO por componente; Lighthouse CI no PR | Auditoria completa na Fase 5; corrigir antes do launch |

> **Score** = Probabilidade × Impacto (1–16). ≥9 = Crítico, 6–8 = Alto, 3–5 = Médio, 1–2 = Baixo.

---

## 🎯 Riscos Críticos (Score ≥ 9) — Ação Imediata

| ID | Ação | Responsável | Prazo | Status |
|----|------|-------------|-------|--------|
| R03 | Definir e congelar tokens base (cores, tipografia, spacing) na Fase 2 | Elias | 2027-01-24 | ⚪ Pendente |

---

## 📈 Histórico de Mudanças

| Data | Risco | Mudança | Motivo |
|------|-------|---------|--------|
| 2026-12-30 | Criação | Matriz inicial | Kickoff do projeto |
| 2026-12-31 | Atualização | Substituição de responsável Michel → Elias | Correção de identidade do projeto |

---

## 🔗 Referências

- Charter: [[00-visao.md]]
- Roadmap: [[01-roadmap.md]]
- Decisões relacionadas: [[02-decisoes/]]