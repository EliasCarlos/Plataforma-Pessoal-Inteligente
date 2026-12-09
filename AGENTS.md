# AGENTS.md — Regras de Operação do Vault

## Tabela de Roteamento (palavra-chave → caminho direto)

| Palavra-chave | Caminho |
|---------------|---------|
| inbox | 00-Inbox/ |
| trabalho | 10-Trabalho/ |
| estudos | 20-Estudos/ |
| projetos | 30-Projetos/ |
| pessoal | 50-Pessoal/ |
| daily | 70-Daily/ |
| templates | 99-Templates/ |

> **Regra:** Quando o usuário falar a palavra-chave, ir **DIRETO** no caminho, sem busca.

---

## Regras de Leitura

1. **Nunca ler o vault inteiro** — usar busca direcionada.
2. **Sempre buscar antes com termos específicos** (grep/glob com padrão).
3. **Ler o frontmatter antes do corpo** e filtrar por ele (area, type, tags, status).
4. **Ler no máximo os 3–5 resultados mais relevantes** por consulta.
5. Priorizar notas com `status: ativo` e `updated` mais recente.

---

## Regras de Escrita

1. **Notas atômicas**: 1 conceito = 1 arquivo.
2. **Nome do arquivo**: **escrita normal** (espaços, acentos, maiúsculas) — igual ao `title`; Obsidian aceita nativamente.
3. **Destino padrão**: nota sem destino explícito nasce em `00-Inbox/` com `status: inbox`.
4. **Conexões**: usar wikilinks `[[assim]]` para conectar notas relacionadas.
5. **Atualização**: ao modificar uma nota, **atualizar o campo `updated`** (formato `YYYYMMDD-HHMM`).

---

## Frontmatter Padrão (obrigatório em toda nota)

```yaml
---
id: YYYYMMDD-HHMM
title: Título da Nota
area: trabalho|estudos|projetos|pessoal|inbox|daily
type: nota|meeting|decisao|estudo|ideia|daily
tags: [tag1, tag2]
status: inbox|ativo|arquivado
created: YYYYMMDD-HHMM
updated: YYYYMMDD-HHMM
---
```

### Valores válidos por campo

| Campo  | Valores aceitos                                                |
| ------ | -------------------------------------------------------------- |
| area   | `trabalho`, `estudos`, `projetos`, `pessoal`, `inbox`, `daily` |
| type   | `nota`, `meeting`, `decisao`, `estudo`, `ideia`, `daily`       |
| status | `inbox`, `ativo`, `arquivado`                                  |

### Exemplos de `id` / `created` / `updated`
- Formato: `20250115-1430` (15 jan 2025, 14:30)
- Gerar no momento da criação/edição.

---

## Comandos do Agente (atalhos para você usar no chat)

| Comando              | Sintaxe                              | Ação                                                                                       |
| -------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------ |
| **Nota rápida**      | `/nr <título> :: <conteúdo opcional>` | Cria nota em `00-Inbox/` com template `_nota-rapida.md`, `status: inbox`, `tags: [rapida]` |
| **Nota estruturada** | `/nn <título> :: <conteúdo>`          | Cria nota em `00-Inbox/` com template `_nota.md`                                           |
| **Daily de hoje**    | `/nd`                                | Cria/abre daily de hoje em `70-Daily/` com template `_daily.md`                            |
| **Decisão**          | `/ndc <título> :: <contexto>`         | Cria nota de decisão em `00-Inbox/` com template `_decisao.md`                             |

### Regras dos comandos
- Separador: ` :: ` (dois pontos com espaços) — tudo antes = título, tudo depois = conteúdo opcional
- **Título**: escrita normal (com espaços, acentos, maiúsculas) — vira `title` no frontmatter **e** nome do arquivo
- **Nome do arquivo**: igual ao título (Obsidian aceita espaços e acentos)
- `id`, `created`, `updated` = timestamp atual (`YYYYMMDD-HHMM`)
- Arquivo nasce em `00-Inbox/` salvo se especificar área: `/nr trabalho: Título :: conteúdo`
- Após criar, **eu te mostro o caminho do arquivo criado**

### Exemplos
```
/nr Teste Novamente :: Agora é um teste mais completo
/nr Ideia de App :: App de tarefas offline-first com sync local
/nr Reunião Cliente :: Alinhar escopo fase 2, prazo 15/01
/nn Estudo Rust :: Resumo ownership e borrowing
/nd
/ndc Escolher DB :: Postgres vs SQLite para projeto X
```