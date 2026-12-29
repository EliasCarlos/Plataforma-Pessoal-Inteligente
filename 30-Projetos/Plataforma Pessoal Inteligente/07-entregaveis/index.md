---
id: 20250120-1400
title: Index de Entregáveis — Plataforma Pessoal Inteligente
area: projetos
type: entregavel
tags: [projeto, entregavel, index]
status: ativo
created: 20250120-1400
updated: 20261229-0720
projeto: "Plataforma Pessoal Inteligente"
fase: planejamento
tipo: documento
localizacao: "30-Projetos/Plataforma Pessoal Inteligente/07-entregaveis"
versao: "1.3"
---

# Index de Entregáveis — Plataforma Pessoal Inteligente

> Lista mestra de todos os outputs do projeto. Atualizado a cada entrega.

---

## 📦 Entregáveis por Fase

### Fase 1 — Descoberta ✅

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Charter do Projeto | documento | `../00-visao.md` | 1.0 | ✅ | Revisado |
| Matriz de Riscos Inicial | documento | `../03-riscos.md` | 1.0 | ✅ | Revisado |

### Fase 2 — Planejamento ✅ Concluída

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Roadmap Detalhado | documento | `../01-roadmap.md` | 1.0 | ✅ | Revisado |
| ADR 001: Vault Obsidian | decisão | `../02-decisoes/ADR 001 - Escolha do Vault Obsidian.md` | 1.0 | ✅ | Aprovado |
| ADR 002: Estrutura Pastas | decisão | `../02-decisoes/ADR 002 - Estrutura de Pastas Padrao.md` | 1.0 | ✅ | Aprovado |
| ADR 003: Frontmatter | decisão | `../02-decisoes/ADR 003 - Formato de Frontmatter Obrigatorio.md` | 1.0 | ✅ | Aprovado |
| ADR 004: Comandos Agente | decisão | `../02-decisoes/ADR 004 - Comandos de Agente.md` | 1.0 | ✅ | Aprovado |
| ADR 005: Estrutura Projetos | decisão | `../02-decisoes/ADR 005 - Estrutura de Projetos.md` | 1.0 | ✅ | Aprovado |
| Templates de Projeto (8) | template | `../../99-Templates/_projeto.md` etc | 1.0 | ✅ | Testados |
| Backlog Épico: Setup Inicial | backlog | `../04-backlog/Estrutura Base do Vault.md` | 1.0 | ✅ | Concluído |
| Backlog Épico: Estrutura Projetos | backlog | `../04-backlog/Estrutura de Projetos.md` | 1.0 | ✅ | Concluído |
| Backlog Épico: MVP Comandos | backlog | `../04-backlog/MVP - Comandos de Agente Funcionando.md` | 1.1 | ✅ | Concluído |

### Fase 3 — Execução ⚪

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Comandos /nr, /nn, /ndc, /nd, /np validados | teste | — | 1.1 | ✅ | Validado em cenários reais |
| Vault operacional com projeto real | sistema | — | — | ⚪ | — |

### Fase 4 — Encerramento ⚪

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Documentação de Uso | documento | — | — | ⚪ | — |
| Retrospectiva Final | retrospectiva | `../06-retrospectivas/` | — | ⚪ | — |

---

## 📊 Resumo

| Fase | Total | Concluídos | Em Andamento | Pendentes |
|------|-------|------------|--------------|-----------|
| Descoberta | 2 | 2 | 0 | 0 |
| Planejamento | 12 | 12 | 0 | 0 |
| Execução | 2 | 1 | 0 | 1 |
| Encerramento | 2 | 0 | 0 | 2 |
| **Total** | **18** | **15** | **0** | **3** |

---

## 🔗 Rastreabilidade Rápida

- **Charter:** [[../00-visao.md]]
- **Roadmap:** [[../01-roadmap.md]]
- **Riscos:** [[../03-riscos.md]]
- **Decisões:** [[../02-decisoes/]]
- **Backlog:** [[../04-backlog/]]
- **Retrospectivas:** [[../06-retrospectivas/]]

---

## 📝 Notas de Versão

### v1.0 (2025-01-20)
- Index criado com todos entregáveis das Fases 1-2 mapeados
- 11/18 entregáveis concluídos ou em andamento
- Fase 2 quase completa — faltam comando `/np` e validação MVP

### v1.1 (2026-12-29)
- Backlog Épico: MVP Comandos marcado como concluído (validação de todos os comandos)
- Comandos /nr, /nn, /ndc, /nd, /np validados em cenários reais
- 13/18 entregáveis concluídos ou em andamento
- R03 (risco crítico) mitigado

### v1.2 (2026-12-29)
- Comando /np validado em cenário real (projeto teste criado e removido)
- Backlog Épico: Estrutura Projetos marcado como concluído
- Fase 3 marco "Estrutura 30-Projetos funcionando" marcado como concluído no roadmap
- 14/18 entregáveis concluídos ou em andamento

### v1.3 (2026-12-29)
- Fase 2 — Planejamento marcada como concluída no roadmap e index
- Roadmap Detalhado de "Em revisão" para "Revisado"
- Resumo de entregáveis ajustado: 15/18 concluídos, 3 pendentes
