---
id: 20250115-1100
title: Riscos — Plataforma Pessoal Inteligente
area: projetos
type: risco
tags: [projeto, risco]
status: ativo
created: 20250115-1100
updated: 20261210-1910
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
| **Possível (2)** | R04 | R03 | R05 |  |
| **Raro (1)** |  |  |  |  |

---

## 📋 Registro de Riscos

| ID | Risco | Prob. (1-4) | Impacto (1-4) | Score | Dono | Status | Mitigação | Plano Contingência |
|----|-------|-------------|---------------|-------|------|--------|-----------|-------------------|
| R01 | Escopo cresce além do MVP | 3 | 2 | 6 | Elias | 🟡 Mitigando | Backlog priorizado, decisões registradas, revisão semanal | Congelar escopo, mover para v2 |
| R02 | Tempo disponível limitado | 4 | 2 | 8 | Elias | 🟡 Mitigando | Fases time-boxed (1-2 semanas), MVP bem definido | Reduzir escopo, estender prazo |
| R03 | Agente não executa comandos como esperado | 2 | 2 | 4 | Elias | 🟢 Resolvido | 6 comandos testados + /busca + 9 extras; AGENTS.md documentado | Fallback: criar notas manualmente |
| R04 | Obsidian muda API/formato | 2 | 2 | 4 | Elias | 🟢 Monitorando | Usar apenas recursos core/stable, evitar plugins experimentais | Migrar para outro formato se necessário |
| R05 | Perda de dados do vault | 2 | 4 | 8 | Elias | 🟡 Em implementação | Git sync automático (GitHub Actions), backup local + nuvem | Restore do backup mais recente |

> **Score** = Probabilidade × Impacto (1–16). ≥9 = Crítico, 6–8 = Alto, 3–5 = Médio, 1–2 = Baixo.

---

## 🎯 Riscos Críticos (Score ≥ 9) — Ação Imediata

| ID | Ação | Responsável | Prazo | Status |
|----|------|-------------|-------|--------|
| R05 | Git push remoto (rodar `git push` no terminal) | Elias | 2026-12-15 | 🟡 Commit local ✅ — Falta push |

> **Nota:** R03 rebaixado para Score 4 (Prob 2 × Impacto 2) após validação completa de 10+ comandos.

---

## 📈 Histórico de Mudanças

| Data | Risco | Mudança | Motivo |
|------|-------|---------|--------|
| 2026-12-10 | Criação | Matriz inicial | Kickoff do projeto |
| 2026-12-10 | Atualização | R03 elevado para crítico | Testes iniciais mostraram gaps |
| 2026-12-10 | Atualização | R03 rebaixado para resolvido (Score 4) | 10+ comandos validados em cenários reais |
| 2026-12-10 | Atualização | R05 promovido a crítico | Único risco ≥ 9; Git sync em implementação |
| 2026-12-10 | Atualização | Retrospectiva Fase 2 concluída | Ações: `/sync`, `/revisao-semanal`, meeting notes ad-hoc |

---

## 🔗 Referências

- Charter: [[00-visao.md]]
- Roadmap: [[01-roadmap.md]]
- Decisões relacionadas: [[02-decisoes/]]
