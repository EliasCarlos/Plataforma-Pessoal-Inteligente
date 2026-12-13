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
| **Status código**    | `/code-status [projeto] [--all] [--update]` | Lista clones em `90-Code/` com branch, status (clean/dirty), ahead/behind; `--all` inclui projetos não clonados de `30-Projetos/`; `--update` grava `code_status` no `00-visao.md` |

### Regras dos comandos
- Separador: ` :: ` (dois pontos com espaços) — tudo antes = título, tudo depois = conteúdo opcional
- **Título**: escrita normal (com espaços, acentos, maiúsculas) — vira `title` no frontmatter **e** nome do arquivo
- **Nome do arquivo**: igual ao título (Obsidian aceita espaços e acentos)
- `id`, `created`, `updated` = timestamp atual (`YYYYMMDD-HHMM`)
- Arquivo nasce em `00-Inbox/` salvo se especificar área: `/nr trabalho: Título :: conteúdo`
- Após criar, **eu te mostro o caminho do arquivo criado**

### Busca (`/busca`) — Detalhamento

**Sintaxe — Busca Textual (compatível):**
```
/busca "<termo>"                    # Busca no vault todo
/busca "<termo>" --area projetos    # Busca só em 30-Projetos/
/busca "<termo>" --area inbox       # Busca só em 00-Inbox/
/busca "<termo>" --tipo decisao     # Filtra por type: (nota|decisao|projeto|plano|risco|backlog|meeting|retro|entregavel|daily)
/busca "<termo>" --limit 10         # Máximo de resultados (padrão: 5)
```

**Sintaxe — Queries Estruturadas (NOVO P6):**
```
/busca "campo:valor"                    # Igualdade exata
/busca "campo:>:valor"                  # Maior que (números)
/busca "campo:<:valor"                  # Menor que (números)
/busca "campo:>=:valor"                 # Maior ou igual
/busca "campo:<=:valor"                 # Menor ou igual
/busca "campo:!=:valor"                 # Diferente
/busca "campo:*"                        # Campo existe (não vazio)
/busca "campo:!"                        # Campo não existe (vazio/ausente)
/busca "campo1:valor1 campo2:>valor2"   # Múltiplos filtros (AND implícito)
/busca "campo:valor" --area projetos    # Combina com --area/--tipo/--limit
```

**Operadores Suportados:**

| Operador | Sintaxe | Exemplo | Tipos Aplicáveis |
|----------|---------|---------|------------------|
| Igualdade | `campo:valor` | `code_status.cloned:true` | string, boolean, number |
| Maior que | `campo:>:valor` | `code_status.ahead:>0` | number |
| Menor que | `campo:<:valor` | `code_status.behind:<:5` | number |
| Maior/igual | `campo:>=:valor` | `code_status.ahead:>=:3` | number |
| Menor/igual | `campo:<=:valor` | `code_status.behind:<=:1` | number |
| Diferente | `campo:!=:valor` | `code_status.clean:!=:true` | string, boolean, number |
| Existe | `campo:*` | `repo_url:*` | string |
| Não existe | `campo:!` | `deploy_url:!` | string |

**Campos Disponíveis Para Query (Projetos):**

| Campo | Tipo | Exemplo |
|-------|------|---------|
| `repo_url` | string | `repo_url:*` |
| `repo_branch` | string | `repo_branch:main` |
| `code_folder` | string | `code_folder:meu-app` |
| `code_local_path` | string | `code_local_path:*` |
| `deploy_url` | string | `deploy_url:https://*` |
| `code_status.cloned` | boolean | `code_status.cloned:true` |
| `code_status.path` | string | `code_status.path:*` |
| `code_status.branch` | string | `code_status.branch:main` |
| `code_status.clean` | boolean | `code_status.clean:false` |
| `code_status.ahead` | number | `code_status.ahead:>0` |
| `code_status.behind` | number | `code_status.behind:>0` |
| `code_status.last_check` | string (timestamp) | `code_status.last_check:>20261210` |
| `title` | string | `title:Meu App` |
| `tags` | array | `tags:projeto` (contém tag) |
| `status` | string | `status:ativo` |
| `area` | string | `area:projetos` |
| `type` | string | `type:projeto` |
| `created` | timestamp | `created:>20260101` |
| `updated` | timestamp | `updated:>20261201` |

**O que faz (Queries Estruturadas):**
1. Parseia query estruturada se detectar operadores (`:`, `:>`, `:<`, `:!`, `:*`)
2. Usa `glob` para listar arquivos na área (ou vault todo)
3. Lê frontmatter YAML de cada arquivo
4. Aplica filtros estruturados no objeto frontmatter (acesso aninhado via `.`)
5. Se termo textual também presente: faz `grep` no conteúdo E filtra frontmatter
6. Retorna top N com: caminho, `title`, `area`, `type`, `status`, `tags`, `updated`, matched fields

**Áreas válidas:** `projetos`, `trabalho`, `estudos`, `referencia`, `pessoal`, `entidades`, `inbox`, `daily`, `templates`
**Tipos válidos:** `nota`, `meeting`, `decisao`, `estudo`, `ideia`, `daily`, `projeto`, `plano`, `risco`, `backlog`, `meeting`, `retro`, `entregavel`, `conceito`, `ferramenta`, `pessoa`, `organizacao`, `empresa`

**Exemplos — Queries Estruturadas:**
```
/busca "code_status.cloned:true" --area projetos --tipo projeto
# Projetos com clone local em 90-Code/

/busca "code_status.clean:false" --area projetos --tipo projeto
# Projetos com código sujo (precisam commit)

/busca "code_status.ahead:>0" --area projetos --tipo projeto
# Projetos precisando push (commits locais não enviados)

/busca "code_status.behind:>0" --area projetos --tipo projeto
# Projetos precisando pull (atrasados vs remote)

/busca "code_status.clean:true code_status.ahead:0 code_status.behind:0" --area projetos --tipo projeto
# Projetos perfeitamente sincronizados

/busca "repo_url:!" --area projetos --tipo projeto
# Projetos sem repo configurado

/busca "deploy_url:*" --area projetos --tipo projeto
# Projetos com deploy configurado

/busca "code_status.clean:false OR code_status.ahead:>0" --area projetos --tipo projeto
# Projetos problemáticos (sujo OU precisam push) — OR futuro

/busca "rust" --area projetos --tipo projeto
# Busca textual tradicional (compatível)

/busca "rust code_status.cloned:true" --area projetos --tipo projeto
# Híbrido: textual "rust" E query estruturada
```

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

---

### Comando `/code-status` — Detalhamento

**Sintaxe:**
```
/code-status
/code-status "Nome do Projeto"
/code-status --all
/code-status --update
/code-status "Nome do Projeto" --update
/code-status --all --update
```

**O que faz:**
1. **Sem `--all`**: Lista apenas pastas em `90-Code/` (projetos clonados)
2. **Com `--all`**: Lista TODOS os projetos de `30-Projetos/` + status do clone local
   - Projetos clonados: mostra branch, status, ahead/behind (como antes)
   - Projetos NÃO clonados: mostra ❌ Não clonado, com `code_folder` sugerido (kebab-case do título)
3. Para cada pasta clonada, executa `git status`, `git branch`, `git log` para obter:
   - **Branch atual**
   - **Status**: ✅ Clean / ⚠️ Dirty (arquivos modificados/não rastreados)
   - **Ahead**: commits locais não pushados
   - **Behind**: commits remotos não pullados
4. Se `--update` informado: atualiza `code_status` no `00-visao.md` do projeto correspondente
5. Retorna tabela formatada no chat

**Exemplos:**
```
/code-status
# Lista apenas projetos CLONADOS em 90-Code/

/code-status --all
# Lista TODOS os projetos (30-Projetos/) + status do clone
# Inclui projetos não clonados com ❌ e code_folder sugerido

/code-status "Meu App Web"
# Detalha apenas o projeto "Meu App Web" (precisa estar clonado)

/code-status --update
# Atualiza code_status em todos os 00-visao.md dos projetos CLONADOS

/code-status --all --update
# Atualiza code_status em TODOS os projetos (clonados + não clonados)
# Não clonados recebem: cloned: false, path: null, etc.

/code-status "Meu App Web" --update
# Atualiza apenas o projeto especificado
```

**Saída esperada — `/code-status` (apenas clonados):**
```
┌──────────────────┬──────────────────────┬─────────┬────────┬───────┬────────┬────────────────────┐
│ Projeto          │ Pasta Local          │ Branch  │ Status │ Ahead │ Behind │ Última Verificação │
├──────────────────┼──────────────────────┼─────────┼────────┼───────┼────────┼────────────────────┤
│ Meu App Web      │ 90-Code/meu-app-web/ │ main    │ ✅     │ 3     │ 0      │ 20261212-1625      │
│ API Backend      │ 90-Code/api-backend/ │ develop │ ⚠️ 2   │ 1     │ 2      │ 20261212-1620      │
└──────────────────┴──────────────────────┴─────────┴────────┴───────┴────────┴────────────────────┘
```

**Saída esperada — `/code-status --all` (todos os projetos):**
```
┌──────────────────┬──────────────────────┬─────────┬────────┬───────┬────────┬────────────────────┐
│ Projeto          │ Pasta Local          │ Branch  │ Status │ Ahead │ Behind │ Última Verificação │
├──────────────────┼──────────────────────┼─────────┼────────┼───────┼────────┼────────────────────┤
│ Meu App Web      │ 90-Code/meu-app-web/ │ main    │ ✅     │ 3     │ 0      │ 20261212-1625      │
│ API Backend      │ 90-Code/api-backend/ │ develop │ ⚠️ 2   │ 1     │ 2      │ 20261212-1620      │
│ Site Pessoal     │ *não clonado*        │ —       │ ❌     │ —     │ —      │ —                  │
│ Dashboard Admin  │ *não clonado*        │ —       │ ❌     │ —     │ —      │ —                  │
└──────────────────┴──────────────────────┴─────────┴────────┴───────┴────────┴────────────────────┘
```
> **Nota:** Projetos não clonados mostram `code_folder` sugerido (kebab-case do título) na coluna "Pasta Local" quando há `code_folder` preenchido no `00-visao.md`.

**Frontmatter `code_status` (quando `--update`):**
```yaml
code_status:
  cloned: true
  path: "90-Code/meu-app-web"
  branch: "main"
  clean: true
  ahead: 3
  behind: 0
  last_check: "20261212-1625"
```

**Pré-requisitos:**
- Pasta `90-Code/` existe (criada automaticamente)
- Projetos com clone local têm seu próprio `.git/` dentro de `90-Code/<code_folder>/`
- Git disponível no ambiente

**Casos de uso:**
- **Antes de `/sync`**: Verifica se há código sujo (dirty) em algum projeto
- **Início do dia**: Identifica projetos `ahead` (precisam push) ou `behind` (precisam pull)
- **Limpeza**: Encontra clones órfãos não usados há semanas

---

### Estrutura do Objeto `code_status` (Frontmatter)

Preenchido automaticamente por `/code-status --update` no `00-visao.md` de cada projeto.

```yaml
code_status:
  cloned: true              # boolean — projeto tem clone local em 90-Code/
  path: "90-Code/meu-app"   # string — caminho relativo do clone local
  branch: "main"            # string — branch atual do repo local
  clean: true               # boolean — true = sem mudanças não commitadas; false = dirty
  ahead: 3                  # number — commits locais não pushados (0 = sincronizado)
  behind: 0                 # number — commits remotos não pullados (0 = sincronizado)
  last_check: "20261212-1635"  # string — timestamp YYYYMMDD-HHMM da última verificação
```

#### Detalhamento dos Campos

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `cloned` | `boolean` | ✅ | `true` se pasta existe em `90-Code/` com `.git/`; `false` se não clonado |
| `path` | `string` | ✅ se `cloned=true` | Caminho relativo: `90-Code/<code_folder>/` |
| `branch` | `string` | ✅ se `cloned=true` | Nome da branch atual (`git rev-parse --abbrev-ref HEAD`) |
| `clean` | `boolean` | ✅ se `cloned=true` | `true` = `git status --porcelain` vazio; `false` = há mudanças |
| `ahead` | `number` (int ≥ 0) | ✅ se `cloned=true` | Commits à frente do remote (`git log --oneline @{u}..HEAD \| wc -l`) |
| `behind` | `number` (int ≥ 0) | ✅ se `cloned=true` | Commits atrás do remote (`git log --oneline HEAD..@{u} \| wc -l`) |
| `last_check` | `string` | ✅ | Timestamp da execução do `/code-status --update` (formato `YYYYMMDD-HHMM`) |

#### Valores Quando NÃO Clonado (`cloned: false`)

```yaml
code_status:
  cloned: false
  path: null
  branch: null
  clean: null
  ahead: null
  behind: null
  last_check: "20261212-1635"
```

> **Regra:** Campos `null` quando `cloned: false` — facilita queries (ex: `code_status.cloned = true`).

---

#### Exemplos de Uso em Buscas (Futuro: `/busca` com Queries Estruturadas)

```bash
# Projetos com clone local
/busca "code_status.cloned:true" --area projetos --tipo projeto

# Projetos com código sujo (dirty)
/busca "code_status.clean:false" --area projetos --tipo projeto

# Projetos precisando push (ahead > 0)
/busca "code_status.ahead:>0" --area projetos --tipo projeto

# Projetos precisando pull (behind > 0)
/busca "code_status.behind:>0" --area projetos --tipo projeto

# Projetos não clonados
/busca "code_status.cloned:false" --area projetos --tipo projeto
```

> **Nota:** Requer suporte a queries numéricas/booleanas no `/busca` (planejado para P6).