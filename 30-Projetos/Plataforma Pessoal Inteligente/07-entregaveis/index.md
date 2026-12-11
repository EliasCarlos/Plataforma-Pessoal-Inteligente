---
id: 20250120-1400
title: Index de Entregáveis — Plataforma Pessoal Inteligente
area: projetos
type: entregavel
tags: [projeto, entregavel, index]
status: ativo
created: 20250120-1400
updated: 20261211-0905
projeto: "Plataforma Pessoal Inteligente"
fase: execucao
tipo: documento
localizacao: "30-Projetos/Plataforma Pessoal Inteligente/07-entregaveis"
versao: "1.4"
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

### Fase 2 — Planejamento ✅

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Roadmap Detalhado | documento | `../01-roadmap.md` | 1.1 | ✅ | Atualizado |
| ADR 001: Vault Obsidian | decisão | `../02-decisoes/ADR 001 - Escolha do Vault Obsidian.md` | 1.0 | ✅ | Aprovado |
| ADR 002: Estrutura Pastas | decisão | `../02-decisoes/ADR 002 - Estrutura de Pastas Padrao.md` | 1.0 | ✅ | Aprovado |
| ADR 003: Frontmatter | decisão | `../02-decisoes/ADR 003 - Formato de Frontmatter Obrigatorio.md` | 1.0 | ✅ | Aprovado |
| ADR 004: Comandos Agente | decisão | `../02-decisoes/ADR 004 - Comandos de Agente.md` | 1.0 | ✅ | Aprovado |
| ADR 005: Estrutura Projetos | decisão | `../02-decisoes/ADR 005 - Estrutura de Projetos.md` | 1.0 | ✅ | Aprovado |
| Templates de Projeto (8) | template | `../../99-Templates/_projeto.md` etc | 1.0 | ✅ | Testados |
| Backlog Épico: Setup Inicial | backlog | `../04-backlog/Estrutura Base do Vault.md` | 1.0 | ✅ | Concluído |
| Backlog Épico: Estrutura Projetos | backlog | `../04-backlog/Estrutura de Projetos.md` | 1.1 | ✅ | Concluído (100%) |
| Backlog Épico: MVP Comandos | backlog | `../04-backlog/MVP - Comandos de Agente Funcionando.md` | 1.1 | 🟡 | 90% (falta T09) |

### Fase 3 — Execução 🟡

| Entregável | Tipo | Localização | Versão | Status | Validação |
|------------|------|-------------|--------|--------|-----------|
| Comandos /nr, /nn, /ndc, /nd, /np validados | teste | — | — | ✅ | Testados |
| Comando /busca validado | teste | — | — | ✅ | Testado |
| Vault operacional com projeto real | sistema | — | — | ✅ | Projeto teste validado |
| Retrospectiva Fase 2 | retrospectiva | `../06-retrospectivas/fase-2-planejamento.md` | 1.0 | ✅ | Concluída |
| Git sync completo (`/sync`) | infra | — | — | ✅ | `95ed311` (commit+push via agente) |
| Meeting notes reais | meeting | `../05-reunioes/` | — | ⚪ | — |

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
| Execução | 6 | 6 | 0 | 0 |
| Encerramento | 2 | 0 | 0 | 2 |
| **Total** | **22** | **20** | **0** | **2** |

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

### v1.4 (2026-12-11)
- Git sync completo (`/sync`) — commit + push via agente (SSH config custom)
- R05 resolvido — nenhum risco crítico restante
- 20/22 entregáveis concluídos — Fase 3 100%
- Roadmap, riscos, entregáveis sincronizados: sync completo ✅

### v1.3 (2026-12-11)
- Sync status esclarecido: commit local ✅ (`1ab50ba`), push remoto ⚪
- Roadmap, riscos e entregáveis atualizados: Git sync local concluído
- 20/23 entregáveis concluídos
- Fase 3: Git sync local ✅, push remoto pendente (terminal do usuário)

### v1.2 (2026-12-10)
- Retrospectiva Fase 2 concluída (06-retrospectivas/fase-2-planejamento.md)
- 19/23 entregáveis concluídos
- Fase 3: Retrospectiva ✅, Git sync (`/sync`) ⚪, Meeting notes ⚪
- Roadmap atualizado: Retrospectiva ✅, `/sync` pendente

### v1.1 (2026-12-10)
- Documentação sincronizada com realidade: Fase 2 ✅, Fase 3 🟡
- 18/23 entregáveis concluídos
- 6 comandos base + /busca + 9 comandos extras testados
- Projeto teste "Projeto Teste" validado estrutura completa
- Backlog "Estrutura de Projetos" 100%, MVP 90%

### v1.0 (2025-01-20)
- Index criado com todos entregáveis das Fases 1-2 mapeados
- 11/18 entregáveis concluídos ou em andamento
- Fase 2 quase completa — faltam comando `/np` e validação MVP
