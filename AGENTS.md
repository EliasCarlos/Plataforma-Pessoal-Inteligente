# AGENTS.md — Regras de Operação do Vault

## Tabela de Roteamento (palavra-chave → caminho direto)

| Palavra-chave | Caminho |
|---------------|---------|
| inbox | 00-Inbox/ |
| trabalho | 10-Trabalho/ |
| estudos | 20-Estudos/ |
| projetos | 30-Projetos/ |
| referencia | 40-Referencia/ |
| pessoal | 50-Pessoal/ |
| entidades | 60-Entidades/ |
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

| Campo  | Valores aceitos                                                                 |
| ------ | ------------------------------------------------------------------------------- |
| area   | `trabalho`, `estudos`, `projetos`, `referencia`, `pessoal`, `entidades`, `inbox`, `daily` |
| type   | `nota`, `meeting`, `decisao`, `estudo`, `ideia`, `daily`, `projeto`, `plano`, `risco`, `backlog`, `retro`, `entregavel`, `conceito`, `ferramenta`, `pessoa`, `organizacao`, `empresa` |
| status | `inbox`, `ativo`, `arquivado`, `concluido`, `cancelado`, `pausado`              |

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
| **Novo projeto**     | `/np <título> :: <objetivo>`          | Cria projeto em `30-Projetos/<título>/` com estrutura completa (visão, roadmap, riscos)    |
| **Nova referência**  | `/nref <título> :: <conteúdo>`        | Cria nota em `40-Referencia/` (conceito/ferramenta) com template `_conceito.md` ou `_ferramenta.md` |
| **Nova entidade**    | `/nent <título> :: <conteúdo>`        | Cria nota em `60-Entidades/` (pessoa/org/empresa) com template `_pessoa.md`, `_organizacao.md` ou `_empresa.md` |
| **Clona código**     | `/ncode <projeto> :: <repo_url>`      | Clona repo Git em `90-Code/<code_folder>/` (kebab-case) e preenche `repo_url`, `code_folder`, `code_local_path` no `00-visao.md` do projeto |
| **Busca**            | `/busca "<termo>" [opções]`           | Busca no vault via grep + filtro frontmatter; retorna top 5 arquivos com metadados         |
| **Lista área**       | `/acha <palavra-chave>`               | Lista arquivos da área via Tabela de Roteamento (ex: `/acha projetos`)                     |
| **Move para área**   | `/move "<nota>" <área>`               | Move nota do Inbox para área: atualiza `area:`, `status: ativo`, `updated:`, move arquivo  |
| **Abre nota**        | `/abre "<caminho ou título>"`         | Lê e mostra conteúdo completo da nota no chat                                              |
| **Link bidirecional**| `/link "<nota A>" "<nota B>"`         | Adiciona `[[B]]` em A e `[[A]]` em B na seção Conexões + atualiza `updated`                |
| **Gerencia tags**    | `/tag "<nota>" +tag1 -tag2`           | Adiciona/remove tags no frontmatter + atualiza `updated`                                   |
| **Muda status**      | `/status "<nota>" <novo>`             | Muda `status:` (inbox|ativo|arquivado|concluido) + `updated`; move se `arquivado`       |
| **Lista projetos**   | `/projetos`                           | Mostra projetos ativos com fase, marcos, status (lê `00-visao.md` de cada)                 |
| **Mostra inbox**     | `/inbox`                              | Lista `00-Inbox/` com idade (via `created`) + flag > 7 dias                                |
| **Daily de hoje**    | `/hoje`                               | Cria (se não existe) + mostra daily de hoje                                                |
| **Sync (git)**       | `/sync ["mensagem"]`                  | Executa `git add -A && git commit -m "msg" && GIT_SSH_COMMAND="ssh -F /tmp/ssh_config" git push` — commit+push pelo agente (com SSH config custom para sandbox) |

### Regras dos comandos
- Separador: ` :: ` (dois pontos com espaços) — tudo antes = título, tudo depois = conteúdo opcional
- **Título**: escrita normal (com espaços, acentos, maiúsculas) — vira `title` no frontmatter **e** nome do arquivo
- **Nome do arquivo**: igual ao título (Obsidian aceita espaços e acentos)
- `id`, `created`, `updated` = timestamp atual (`YYYYMMDD-HHMM`)
- Arquivo nasce em `00-Inbox/` salvo se especificar área: `/nr trabalho: Título :: conteúdo`
- Após criar, **eu te mostro o caminho do arquivo criado**

### Busca (`/busca`) — Detalhamento

**Sintaxe:**
```
/busca "<termo>"                    # Busca no vault todo
/busca "<termo>" --area projetos    # Busca só em 30-Projetos/
/busca "<termo>" --area inbox       # Busca só em 00-Inbox/
/busca "<termo>" --tipo decisao     # Filtra por type: (nota|decisao|projeto|plano|risco|backlog|meeting|retro|entregavel|daily)
/busca "<termo>" --limit 10         # Máximo de resultados (padrão: 5)
```

**O que faz:**
1. Usa `grep -r -i` no caminho resolvido pela `--area` (ou vault todo)
2. Lê frontmatter de cada arquivo único encontrado
3. Filtra por `--tipo` se informado (compara `type:` do frontmatter)
4. Retorna top N com: caminho relativo, `title`, `area`, `type`, `status`, `tags`, `updated`, preview da linha que casou

**Áreas válidas:** `projetos`, `trabalho`, `estudos`, `referencia`, `pessoal`, `entidades`, `inbox`, `daily`, `templates`
**Tipos válidos:** `nota`, `meeting`, `decisao`, `estudo`, `ideia`, `daily`, `projeto`, `plano`, `risco`, `backlog`, `meeting`, `retro`, `entregavel`, `conceito`, `ferramenta`, `pessoa`, `organizacao`, `empresa`

### Exemplos
```
/nr Teste Novamente :: Agora é um teste mais completo
/nr Ideia de App :: App de tarefas offline-first com sync local
/nr Reunião Cliente :: Alinhar escopo fase 2, prazo 15/01
/nn Estudo Rust :: Resumo ownership e borrowing
/nd
/ndc Escolher DB :: Postgres vs SQLite para projeto X
/np Site Pessoal :: Portfolio + blog com Astro
/nref Google :: Empresa de tecnologia, buscador, fundada 1998...
/nref Git :: Sistema de controle de versão distribuído
/nent Google (empresa) :: Empresa de tecnologia, Alphabet Inc.
/nent Elias :: Desenvolvedor, criador desta plataforma
/ncode Meu App :: git@github.com:elias/meu-app.git
/busca "rust"
/busca "frontmatter" --area projetos --tipo decisao
/busca "mvp" --area projetos --limit 10
/acha projetos
/acha inbox
/move "Teste NR via agente" projetos
/abre "30-Projetos/Plataforma Pessoal Inteligente/00-visao.md"
/link "Plataforma Pessoal Inteligente" "Site Pessoal"
/tag "Teste NR via agente" +ia +automacao -rapida
/status "Teste NR via agente" ativo
/projetos
/inbox
/hoje
/sync "feat: nova funcionalidade"
/sync
```

### Comando `/ncode` — Detalhamento

**Sintaxe:**
```
/ncode <nome-do-projeto> :: <repo_url>
/ncode <nome-do-projeto> :: <repo_url> --branch <branch>
/ncode <nome-do-projeto> :: <repo_url> --folder <code_folder>
```

**O que faz:**
1. Verifica se projeto existe em `30-Projetos/<nome-do-projeto>/`
2. Gera `code_folder` = **kebab-case** do título (ex: "Meu App" → `meu-app`) — ou usa `--folder` se informado
3. Executa `git clone <repo_url> 90-Code/<code_folder>/`
4. Atualiza `00-visao.md` do projeto com:
   - `repo_url`: URL informada
   - `repo_branch`: branch (padrão: `main` ou via `--branch`)
   - `code_folder`: kebab-case gerado (ex: `meu-app`)
   - `code_local_path`: derivado → `90-Code/{{code_folder}}` (ex: `90-Code/meu-app`)
5. Mostra confirmação com próximos passos

**Exemplos:**
```
/ncode Meu App :: git@github.com:elias/meu-app.git
# → code_folder: "meu-app", clona em 90-Code/meu-app/

/ncode Meu App :: https://github.com/elias/meu-app.git --branch develop
# → branch: develop

/ncode Meu App :: git@github.com:elias/meu-app.git --folder meu-app-custom
# → code_folder: "meu-app-custom" (sobrescreve kebab-case automático)
```

**Pré-requisitos:**
- Projeto já criado via `/np` (tem `00-visao.md` em `30-Projetos/`)
- Git disponível no ambiente
- Acesso ao repo (SSH key ou HTTPS token)

**Regra importante:** `code_folder` **sempre kebab-case** — evita bugs de path com espaços em scripts, configs, URLs.