---
id: 20250115-1010
title: ADR 002 — Estrutura de Pastas Padrão
area: projetos
type: decisao
tags: [projeto, adr, estrutura]
status: ativo
created: 20250115-1010
updated: 20261210-1910
projeto: "Plataforma Pessoal Inteligente"
numero: "002"
---

# ADR 002: Estrutura de Pastas Padrão (00-99)

---

## Contexto

Precisamos de uma convenção numérica de pastas que:
- Ordene logicamente (Inbox → Trabalho → Estudos → Projetos → Pessoal → Daily → Templates)
- Seja expansível (gaps para futuras áreas)
- Seja intuitiva e roteável por palavra-chave

---

## Opções Consideradas

| Opção | Descrição | Prós | Contras |
|-------|-----------|------|---------|
| A | 00-Inbox, 10-Trabalho, 20-Estudos, 30-Projetos, 50-Pessoal, 70-Daily, 99-Templates | Ordenação numérica = ordem lógica, gaps para expansão, roteamento direto por palavra-chave | Números não sequenciais |
| B | Pastas alfabéticas simples | Simples | Ordem aleatória, sem prioridade visual |
| C | Por data (2025-01, 2025-02) | Cronológico | Não reflete área de vida |

---

## Decisão

> **Escolha:** Opção A — Numeração 00/10/20/30/50/70/99
> **Justificativa:** Ordem visual = ordem de fluxo (captura → processa → executa → arquiva). Gaps permitem inserir 40-Recursos, 60-Finanças, 80-Arquivo no futuro sem renumerar.

---

## Consequências

### Positivas
- Roteamento direto: "trabalho" → 10-Trabalho/
- Expansível sem breaking changes
- Visual scan imediato da prioridade

### Negativas
- Números "mágicos" precisam documentação (resolvido no AGENTS.md)

---

## Metadados

- **Projeto:** [[../00-visao.md]]
- **Autor:** Elias
- **Relacionadas:** [[ADR 001 - Escolha do Vault Obsidian.md]], [[ADR 003 - Formato de Frontmatter Obrigatorio.md]]
