---
id: 20250115-1025
title: ADR 005 — Estrutura de Projetos (30-Projetos/)
area: projetos
type: decisao
tags: [projeto, adr, estrutura, processo]
status: ativo
created: 20250115-1025
updated: 20250120-1430
projeto: "Plataforma Pessoal Inteligente"
numero: "005"
---

# ADR 005: Estrutura de Projetos

---

## Contexto

Projetos precisam de estrutura padronizada para:
- Onboarding rápido (qualquer projeto = mesma estrutura)
- Rastreabilidade (decisões, riscos, backlog, entregas)
- Automação (agente sabe onde criar cada coisa)
- Auditoria e retrospectiva

---

## Opções Consideradas

| Opção | Descrição | Prós | Contras |
|-------|-----------|------|---------|
| A | Pasta por projeto com 10 arquivos/pastas fixos (00-visao a 99-arquivo) | Padronizado, previsível, automatizável | Rigido para projetos simples |
| B | Estrutura livre por projeto | Flexível | Caos, não automatizável |
| C | Hybrid: estrutura mínima obrigatória + opcional | Equilíbrio | Mais complexo de validar |

---

## Decisão

> **Escolha:** Opção A — Estrutura fixa com 10 itens numerados
> **Justificativa:** O ganho de padronização e automação supera a rigidez. Projetos simples usam só o que precisam; pastas vazias não custam nada. Número = ordem de leitura/criação.

---

## Estrutura Obrigatória

```
30-Projetos/<Nome do Projeto>/
├── 00-visao.md           # Charter (tipo: projeto) — OBRIGATÓRIO
├── 01-roadmap.md         # Fases, marcos (tipo: plano) — OBRIGATÓRIO
├── 02-decisoes/          # ADRs (tipo: decisao) — 1 arquivo por decisão
├── 03-riscos.md          # Matriz de riscos (tipo: risco) — OBRIGATÓRIO
├── 04-backlog/           # Backlog (tipo: backlog) — 1 arquivo por épico/feature
├── 05-reunioes/          # Meeting notes (tipo: meeting)
├── 06-retrospectivas/    # Retros (tipo: retro) — 1 por fase
├── 07-entregaveis/       # Index + outputs (tipo: entregavel)
│   └── index.md
└── 99-arquivo/           # Coisas encerradas/obsoletas
```

---

## Regras

1. **Pasta do projeto** = nome normal com espaços (ex: "Plataforma Pessoal Inteligente")
2. **00-visao.md** = charter imutável (muda só via ADR)
3. **ADRs** = numeração sequencial 001, 002... no filename
4. **Backlog** = 1 arquivo por épico/feature em `04-backlog/`
5. **Retrospectivas** = 1 arquivo por fase em `06-retrospectivas/`
6. **Entregáveis** = index.md lista tudo; cada entregável = arquivo em `07-entregaveis/`
7. **Comando `/np`** cria pasta + 00-visao.md + 01-roadmap.md + 03-riscos.md

---

## Templates Associados (99-Templates/)

| Template | Gera |
|----------|------|
| `_projeto.md` | 00-visao.md |
| `_plano.md` | 01-roadmap.md |
| `_decisao-projeto.md` | 02-decisoes/ADR XXX.md |
| `_risco.md` | 03-riscos.md |
| `_backlog-epico.md` | 04-backlog/<epico>.md |
| `_meeting-projeto.md` | 05-reunioes/... |
| `_retro.md` | 06-retrospectivas/... |
| `_entregavel.md` | 07-entregaveis/... |

---

## Consequências

### Positivas
- Agente sabe EXATAMENTE onde criar cada coisa
- Busca consistente: `area:projetos type:decisao projeto:"Plataforma Pessoal Inteligente"`
- Onboarding instantâneo em qualquer projeto
- Retrospectiva comparável entre projetos

### Negativas
- Overhead inicial (mitigado: templates + comando `/np`)
- Projetos micro podem achar pesado (regra: use Inbox para micro)

---

## Metadados

- **Projeto:** [[../00-visao.md]]
- **Autor:** Elias
- **Relacionadas:** [[ADR 001 - Escolha do Vault Obsidian.md]], [[ADR 004 - Comandos de Agente.md]]
