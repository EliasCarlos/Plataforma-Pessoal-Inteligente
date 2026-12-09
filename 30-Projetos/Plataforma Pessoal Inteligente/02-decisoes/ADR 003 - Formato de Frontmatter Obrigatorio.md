---
id: 20250115-1015
title: ADR 003 — Formato de Frontmatter Obrigatório
area: projetos
type: decisao
tags: [projeto, adr, padrao]
status: ativo
created: 20250115-1015
updated: 20250120-1430
projeto: "Plataforma Pessoal Inteligente"
numero: "003"
---

# ADR 003: Formato de Frontmatter Obrigatório

---

## Contexto

Toda nota no vault precisa de metadados consistentes para:
- Busca e filtragem confiável (area, type, tags, status)
- Roteamento automático pelo agente
- Versionamento e auditoria (id, created, updated)
- Interoperabilidade com plugins (Dataview, Templater)

---

## Opções Consideradas

| Opção | Descrição | Prós | Contras |
|-------|-----------|------|---------|
| A | Frontmatter YAML padronizado com 9 campos obrigatórios | Consistência total, busca precisa, automação confiável | Verboso para notas rápidas |
| B | Frontmatter mínimo (só title + tags) | Simples | Busca fraca, roteamento manual |
| C | Sem frontmatter, só convenção de nome | Zero overhead | Quebra automação, busca limitada |

---

## Decisão

> **Escolha:** Opção A — Frontmatter completo obrigatório
> **Justificativa:** O custo de preencher 9 campos é baixo (templates preenchem auto), e o ganho em automação, busca e rastreabilidade é alto. Notas rápidas usam template `_nota-rapida` que preenche tudo.

---

## Campos Obrigatórios

| Campo | Formato | Exemplo | Responsável |
|-------|---------|---------|-------------|
| id | YYYYMMDD-HHMM | 20250115-1430 | Template/agente |
| title | String | "Minha Nota" | Usuário/agente |
| area | Enum | inbox/trabalho/estudos/projetos/pessoal/daily | Template/agente |
| type | Enum | nota/meeting/decisao/estudo/ideia/daily | Template/agente |
| tags | Array | [tag1, tag2] | Usuário |
| status | Enum | inbox/ativo/arquivado | Template/agente |
| created | YYYYMMDD-HHMM | 20250115-1430 | Template/agente |
| updated | YYYYMMDD-HHMM | 20250115-1430 | Agente (auto ao editar) |

---

## Consequências

### Positivas
- Busca: `area:projetos type:decisao status:ativo`
- Agente roteia direto: "trabalho" → 10-Trabalho/
- Dataview queries funcionam out of the box
- Auditoria completa de criação/edição

### Negativas
- Overhead inicial (mitigado por templates)
- Precisa disciplina no `updated` (regra no AGENTS.md)

---

## Metadados

- **Projeto:** [[../00-visao.md]]
- **Autor:** Elias
- **Relacionadas:** [[ADR 001 - Escolha do Vault Obsidian.md]], [[ADR 004 - Comandos de Agente.md]]
