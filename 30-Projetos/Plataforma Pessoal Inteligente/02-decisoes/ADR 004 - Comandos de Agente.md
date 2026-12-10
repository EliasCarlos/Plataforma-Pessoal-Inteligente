---
id: 20250115-1020
title: ADR 004 — Comandos de Agente (/nr, /nn, /ndc, /nd)
area: projetos
type: decisao
tags: [projeto, adr, automacao, agente]
status: ativo
created: 20250115-1020
updated: 20261210-1910
projeto: "Plataforma Pessoal Inteligente"
numero: "004"
---

# ADR 004: Comandos de Agente (/nr, /nn, /ndc, /nd)

---

## Contexto

Precisamos de uma interface natural (chat) para o agente operar o vault sem:
- Scripts externos
- Plugins complexos
- Sintaxe obscura

O usuário digita comando → agente cria/atualiza arquivo markdown direto no filesystem.

---

## Opções Consideradas

| Opção | Descrição | Prós | Contras |
|-------|-----------|------|---------|
| A | Comandos curtos com separador ` :: ` (/nr Título :: Conteúdo) | Natural, legível, parsável, extensível | Precisa documentação |
| B | JSON estruturado | Preciso, machine-friendly | Não natural para humano |
| C | Plugin QuickAdd / Templater | Nativo Obsidian | Requer config, menos flexível no chat |
| D | CLI externa (obsidian-cli) | Poderosa | Dependência externa, setup |

---

## Decisão

> **Escolha:** Opção A — Comandos em linguagem natural no chat
> **Justificativa:** O agente JÁ está no chat. Aproveitar o contexto conversacional para operar o vault é o caminho de menor atrito. Separador ` :: ` é visual, fácil de digitar, não conflui com texto normal.

---

## Comandos Definidos

| Comando | Sintaxe | Template | Destino Padrão | Tags |
|---------|---------|----------|----------------|------|
| Nota rápida | `/nr Título :: Conteúdo` | `_nota-rapida.md` | 00-Inbox/ | [rapida] |
| Nota estruturada | `/nn Título :: Conteúdo` | `_nota.md` | 00-Inbox/ | — |
| Daily | `/nd` | `_daily.md` | 70-Daily/ | [daily] |
| Decisão | `/ndc Título :: Contexto` | `_decisao.md` | 00-Inbox/ | [decisao] |
| **Novo: Projeto** | `/np Título :: Objetivo` | `_projeto.md` | 30-Projetos/Título/ | [projeto] |

---

## Regras de Parsing

1. Separador: ` :: ` (espaço, dois pontos, espaço)
2. Antes = título (escrita normal, vira filename + frontmatter title)
3. Depois = conteúdo opcional (corpo inicial da nota)
4. Prefixo de área opcional: `/nr trabalho: Título :: Conteúdo` → 10-Trabalho/
5. Agente gera: id, created, updated = now; status = inbox (exceto daily = ativo)

---

## Consequências

### Positivas
- Zero setup no Obsidian (só filesystem)
- Funciona em qualquer cliente de chat
- Extensível: novos comandos = nova linha no AGENTS.md
- Auditoria: cada comando = arquivo criado com timestamp

### Negativas
- Dependente do agente estar online
- Não funciona offline no mobile (mitigação: Git sync)

---

## Metadados

- **Projeto:** [[../00-visao.md]]
- **Autor:** Elias
- **Relacionadas:** [[ADR 003 - Formato de Frontmatter Obrigatorio.md]], [[ADR 005 - Estrutura de Projetos.md]]
