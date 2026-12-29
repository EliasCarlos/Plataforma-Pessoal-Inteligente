---
id: 20250115-1030
title: Roadmap — Plataforma Pessoal Inteligente
area: projetos
type: plano
tags: [projeto, roadmap]
status: ativo
created: 20250115-1030
updated: 20261229-0702
projeto: Plataforma Pessoal Inteligente
---

# Roadmap — Plataforma Pessoal Inteligente

> Plano operacional: fases, marcos, entregas, dependências. Atualizado a cada mudança de escopo/data.

---

## 🗓️ Fases & Marcos

| Fase | Marco | Entrega | Data Alvo | Status | Dependências |
|------|-------|---------|-----------|--------|--------------|
| Descoberta | Kickoff | Charter aprovado | 2025-01-15 | ✅ | — |
| Descoberta | Levantamento | Requisitos + riscos | 2025-01-16 | ✅ | Kickoff |
| Planejamento | Arquitetura | ADRs iniciais | 2025-01-18 | 🟡 | Levantamento |
| Planejamento | Setup | Vault + templates + comandos | 2025-01-20 | 🟡 | Arquitetura |
| Execução | MVP | Agente cria/busca/atualiza notas | 2025-01-27 | ✅ | Setup |
| Execução | Projetos | Estrutura 30-Projetos funcionando | 2025-02-10 | ⚪ | MVP |
| Execução | Automações | Scripts/integrações avançadas | 2025-02-24 | ⚪ | Projetos |
| Encerramento | Documentação | Guia de uso + templates | 2025-03-01 | ⚪ | Automações |
| Encerramento | Handoff | Operação autônoma | 2025-03-15 | ⚪ | Documentação |

---

## 📦 Entregas por Fase

### Fase 1 — Descoberta ✅

- [x] Charter (00-visao.md)
- [x] Riscos iniciais (03-riscos.md)
- [x] Stakeholders alinhados

### Fase 2 — Planejamento 🟡

- [x] ADR 001: Escolha do vault Obsidian
- [x] ADR 002: Estrutura de pastas padrão
- [x] ADR 003: Formato de frontmatter obrigatório
- [x] ADR 004: Comandos de agente (/nr, /nn, /ndc, /nd)
- [x] ADR 005: Estrutura de projetos (esta pasta)
- [ ] Setup do vault (templates, comandos, AGENTS.md) — **EM ANDAMENTO**
- [ ] Backlog inicial (04-backlog/)

### Fase 3 — Execução ⚪

- [x] Comandos /nr, /nn, /ndc, /nd funcionando — **VALIDADO**
- [ ] Estrutura de projetos operacional
- [ ] Primeiro projeto real (este) rodando
- [ ] Integração com ferramentas externas (opcional)

### Fase 4 — Encerramento ⚪

- [ ] Documentação de uso
- [ ] Retrospectiva final
- [ ] Handoff / manutenção

---

## ⚠️ Riscos ao Cronograma

| Risco | Impacto no Prazo | Mitigação |
|-------|------------------|-----------|
| Escopo cresce | Alto | Backlog priorizado, decisões registradas |
| Tempo limitado | Médio | Fases time-boxed, MVP bem definido |
| Dependência externa | Baixo | Identificar cedo no 03-riscos.md |

---

## 🔗 Referências

- Charter: [[00-visao.md]]
- Riscos: [[03-riscos.md]]
- Decisões: [[02-decisoes/]]
- Backlog: [[04-backlog/]]
