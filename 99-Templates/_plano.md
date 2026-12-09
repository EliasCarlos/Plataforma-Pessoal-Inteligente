---
id: {{date:YYYYMMDD}}-{{time:HHmm}}
title: Roadmap — {{title}}
area: projetos
type: plano
tags: [projeto, roadmap]
status: ativo
created: {{date:YYYYMMDD}}-{{time:HHmm}}
updated: {{date:YYYYMMDD}}-{{time:HHmm}}
projeto: {{title}}
---

# Roadmap — {{title}}

> Plano operacional: fases, marcos, entregas, dependências. Atualizado a cada mudança de escopo/data.

---

## 🗓️ Fases & Marcos

| Fase | Marco | Entrega | Data Alvo | Status | Dependências |
|------|-------|---------|-----------|--------|--------------|
| Descoberta | Kickoff | Charter aprovado |  | 🟡 | — |
| Descoberta | Levantamento | Requisitos + riscos |  | ⚪ | Kickoff |
| Planejamento | Arquitetura | ADRs iniciais |  | ⚪ | Levantamento |
| Planejamento | Setup | Vault + templates + comandos |  | ⚪ | Arquitetura |
| Execução | MVP | Agente cria/busca/atualiza notas |  | ⚪ | Setup |
| Execução | Projetos | Estrutura 30-Projetos funcionando |  | ⚪ | MVP |
| Encerramento | Documentação | Guia de uso + templates |  | ⚪ | Projetos |

---

## 📦 Entregas por Fase

### Fase 1 — Descoberta
- [ ] Charter (00-visao.md)
- [ ] Riscos iniciais (03-riscos.md)
- [ ] Stakeholders alinhados

### Fase 2 — Planejamento
- [ ] ADRs de arquitetura (02-decisoes/)
- [ ] Setup do vault (templates, comandos, AGENTS.md)
- [ ] Backlog inicial (04-backlog/)

### Fase 3 — Execução
- [ ] Comandos /nr, /nn, /ndc, /nd funcionando
- [ ] Estrutura de projetos operacional
- [ ] Primeiro projeto real (este) rodando

### Fase 4 — Encerramento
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