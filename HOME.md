# 🏠 Home — Índice do Vault

Bem-vindo ao seu sistema de memória para agente de IA. Use os links abaixo para navegar.

---

## 📂 Estrutura de Pastas

| Pasta | Descrição | Quando usar |
|-------|-----------|-------------|
| [[00-Inbox/]] | **Inbox** — Captura rápida, triagem inicial | Tudo que chega sem destino definido; `status: inbox` |
| [[10-Trabalho/]] | **Trabalho** — Notas profissionais, reuniões, entregas | Contexto de trabalho, clientes, tarefas profissionais |
| [[20-Estudos/]] | **Estudos** — Aprendizado, cursos, anotações de livros | Conceitos estudados, resumos, flashcards |
| [[30-Projetos/]] | **Projetos** — Iniciativas com começo, meio e fim | Planejamento, decisões, acompanhamento de projetos |
| [[50-Pessoal/]] | **Pessoal** — Vida pessoal, saúde, finanças, hobbies | Assuntos fora do trabalho/estudos |
| [[70-Daily/]] | **Daily Notes** — Registro diário, foco, revisão | Uma nota por dia (`type: daily`) |
| [[99-Templates/]] | **Templates** — Modelos de nota, daily, decisão | Use para criar novas notas padronizadas |

---

## 🚀 Início Rápido

1. **Captura rápida** → Crie em `00-Inbox/` (padrão)
2. **Nova nota atômica** → Use template `99-Templates/_nota.md`
3. **Nova daily** → Use template `99-Templates/_daily.md` (ou crie em `70-Daily/`)
4. **Nova decisão** → Use template `99-Templates/_decisao.md`
5. **Triagem** → Mova de `00-Inbox/` para a pasta de área (`area:` no frontmatter)

---

## 📋 Regras Essenciais

> Consulte [[AGENTS.md]] para regras completas de roteamento, leitura e escrita.

- **1 conceito = 1 arquivo** (notas atômicas)
- **Nome**: `kebab-case` sem acento
- **Frontmatter obrigatório** em toda nota
- **Wikilinks** `[[assim]]` para conectar
- **Atualize `updated`** ao editar

---

## 🔍 Busca Recomendada

- Por **area**: `area:trabalho`
- Por **type**: `type:decisao`
- Por **status**: `status:ativo`
- Por **tag**: `tag:#projeto-x`
- Combinados: `area:projetos type:nota status:ativo`

---

*Vault configurado seguindo padrão AGENTS.md — [[AGENTS.md|Ver regras completas]]*