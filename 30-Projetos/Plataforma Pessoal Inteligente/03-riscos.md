---
id: 20250115-1100
title: Riscos — Plataforma Pessoal Inteligente
area: projetos
type: risco
tags: [projeto, risco]
status: ativo
created: 20250115-1100
updated: 20261229-0702
projeto: "Plataforma Pessoal Inteligente"
---

# Matriz de Riscos — Plataforma Pessoal Inteligente

> Identificação, avaliação e mitigação de riscos do projeto. Revisar semanalmente ou a cada mudança de fase.

---

## 📊 Matriz Probabilidade × Impacto

| Probabilidade \ Impacto | Baixo (1) | Médio (2) | Alto (3) | Crítico (4) |
|-------------------------|-----------|-----------|----------|-------------|
| **Quase certo (4)** |  | R02 |  |  |
| **Provável (3)** |  | R01 |  |  |
| **Possível (2)** | R04 |  | R05 |  |
| **Raro (1)** |  |  |  |  |

---

## 📋 Registro de Riscos

| ID | Risco | Prob. (1-4) | Impacto (1-4) | Score | Dono | Status | Mitigação | Plano Contingência |
|----|-------|-------------|---------------|-------|------|--------|-----------|-------------------|
| R01 | Escopo cresce além do MVP | 3 | 2 | 6 | Elias | 🟡 Mitigando | Backlog priorizado, decisões registradas, revisão semanal | Congelar escopo, mover para v2 |
| R02 | Tempo disponível limitado | 4 | 2 | 8 | Elias | 🟡 Mitigando | Fases time-boxed (1-2 semanas), MVP bem definido | Reduzir escopo, estender prazo |
| R03 | Agente não executa comandos como esperado | 3 | 3 | 9 | Elias | 🟢 Resolvido | Testes manuais frequentes, exemplos no AGENTS.md | Fallback: criar notas manualmente |
| R04 | Obsidian muda API/formato | 2 | 2 | 4 | Elias | 🟢 Monitorando | Usar apenas recursos core/stable, evitar plugins experimentais | Migrar para outro formato se necessário |
| R05 | Perda de dados do vault | 2 | 4 | 8 | Elias | 🟡 Mitigando | Git sync automático, backup local + nuvem | Restore do backup mais recente |

> **Score** = Probabilidade × Impacto (1–16). ≥9 = Crítico, 6–8 = Alto, 3–5 = Médio, 1–2 = Baixo.

---

## 🎯 Riscos Críticos (Score ≥ 9) — Ação Imediata

| ID | Ação | Responsável | Prazo | Status |
|----|------|-------------|-------|--------|
| R03 | Validar todos os comandos /nr, /nn, /ndc, /nd em cenários reais | Elias | 2025-01-22 | ✅ Resolvido |

---

## 📈 Histórico de Mudanças

| Data | Risco | Mudança | Motivo |
|------|-------|---------|--------|
| 2025-01-15 | Criação | Matriz inicial | Kickoff do projeto |
| 2025-01-20 | Atualização | R03 elevado para crítico | Testes iniciais mostraram gaps |
| 2026-12-29 | Atualização | R03 resolvido | Todos os comandos /nr, /nn, /ndc, /nd, /np validados em cenários reais |

---

## 🔗 Referências

- Charter: [[00-visao.md]]
- Roadmap: [[01-roadmap.md]]
- Decisões relacionadas: [[02-decisoes/]]
