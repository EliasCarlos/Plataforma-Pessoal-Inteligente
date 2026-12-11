---
id: 20250115-1030
title: Roadmap — Plataforma Pessoal Inteligente
area: projetos
type: plano
tags: [projeto, roadmap]
status: ativo
created: 20250115-1030
updated: 20261210-1910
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
| Planejamento | Arquitetura | ADRs iniciais | 2025-01-18 | ✅ | Levantamento |
| Planejamento | Setup | Vault + templates + comandos base | 2025-01-20 | ✅ | Arquitetura |
| Planejamento | Comandos estendidos | /busca, /acha, /move, /abre, /link, /tag, /status, /projetos, /inbox, /hoje | 2025-01-20 | ✅ | Setup |
| Execução | MVP | Agente cria/busca/atualiza notas (/nr, /nn, /ndc, /nd, /np, /busca) | 2025-01-22 | ✅ | Setup |
| Execução | Projetos | Estrutura 30-Projetos operacional + projeto teste validado | 2025-01-22 | ✅ | MVP |
| Execução | Automações | Git sync, retrospectivas, meeting notes | 2025-02-10 | 🟡 | Projetos |
| Encerramento | Documentação | Guia de uso + templates | 2025-03-01 | ⚪ | Automações |
| Encerramento | Handoff | Operação autônoma | 2025-03-15 | ⚪ | Documentação |

---

## 📦 Entregas por Fase

### Fase 1 — Descoberta ✅
- [x] Charter (00-visao.md)
- [x] Riscos iniciais (03-riscos.md)
- [x] Stakeholders alinhados

### Fase 2 — Planejamento ✅
- [x] ADR 001: Escolha do vault Obsidian
- [x] ADR 002: Estrutura de pastas padrão
- [x] ADR 003: Formato de frontmatter obrigatório
- [x] ADR 004: Comandos de agente (/nr, /nn, /ndc, /nd)
- [x] ADR 005: Estrutura de projetos (esta pasta)
- [x] Setup do vault (pastas, AGENTS.md, HOME.md, 4 templates base)
- [x] 8 templates de projeto (_projeto, _plano, _decisao-projeto, _risco, _backlog-epico, _meeting-projeto, _retro, _entregavel)
- [x] Backlog inicial: 3 épicos em 04-backlog/
- [x] Comandos estendidos: /busca, /acha, /move, /abre, /link, /tag, /status, /projetos, /inbox, /hoje

### Fase 3 — Execução 🟡
- [x] Comandos base: /nr, /nn, /ndc, /nd, /np testados e funcionando
- [x] Comando /busca testado e funcionando
- [x] Estrutura 30-Projetos operacional
- [x] Projeto teste "Projeto Teste" criado e validado
- [x] Retrospectiva Fase 2 (06-retrospectivas/fase-2-planejamento.md)
- [x] Git sync local (commit) — `1ab50ba` — R05
- [ ] Git push remoto (rodar `git push` no terminal)
- [ ] Meeting notes reais (05-reunioes/)
- [ ] Integração com ferramentas externas (opcional)

### Fase 4 — Encerramento ⚪
- [ ] Documentação de uso
- [ ] Retrospectiva final
- [ ] Handoff / manutenção

---

## ⚠️ Riscos ao Cronograma

| Risco | Impacto no Prazo | Mitigação | Status |
|-------|------------------|-----------|--------|
| Escopo cresce | Alto | Backlog priorizado, decisões registradas | 🟡 Mitigando |
| Tempo limitado | Médio | Fases time-boxed, MVP bem definido | 🟡 Mitigando |
| Dependência externa | Baixo | Identificar cedo no 03-riscos.md | 🟢 Monitorando |
| Perda de dados (R05) | Crítico | Git sync automático + backup | 🟡 Em implementação |

---

## 🔗 Referências

- Charter: [[00-visao.md]]
- Riscos: [[03-riscos.md]]
- Decisões: [[02-decisoes/]]
- Backlog: [[04-backlog/]]
