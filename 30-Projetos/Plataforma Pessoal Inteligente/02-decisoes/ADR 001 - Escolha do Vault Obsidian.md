---
id: 20250115-1005
title: ADR 001 — Escolha do Vault Obsidian
area: projetos
type: decisao
tags: [projeto, adr, arquitetura]
status: ativo
created: 20250115-1005
updated: 20261210-1910
projeto: "Plataforma Pessoal Inteligente"
numero: "001"
---

# ADR 001: Escolha do Vault Obsidian

> **Architecture Decision Record** — Decisão técnica/estratégica registrada para rastreabilidade.

---

## Contexto

Precisamos de um sistema de armazenamento de conhecimento que seja:
- Local (privacidade, controle)
- Legível por humanos (markdown)
- Extensível (plugins, templates, automações)
- Com ecossistema maduro
- Gratuito para uso pessoal

Opções consideradas: Notion, Roam Research, Logseq, Obsidian, VS Code + markdown, sistema custom.

---

## Opções Consideradas

| Opção | Descrição | Prós | Contras | Esforço |
|-------|-----------|------|---------|---------|
| A | Obsidian | Local-first, markdown nativo, plugins, templates, gráfico, grátis pessoal, API via plugins | Curva de aprendizado, mobile pago (sync) | Baixo |
| B | Logseq | Local-first, outliner, grátis, open source | Menos plugins, menos maduro, outliner ≠ notas atômicas | Baixo |
| C | Notion | Cloud, rico, colaboração | Não local, API limitada, custo, lock-in | Baixo |
| D | VS Code + markdown | Controle total, extensível | Sem gráfico, sem daily nativo, mais setup | Médio |
| E | Sistema custom (SQLite + CLI) | Total controle | Reinventar roda, manutenção alta | Alto |

---

## Decisão

> **Escolha:** Opção A — Obsidian
> **Justificativa:** Melhor equilíbrio entre local-first, ecossistema de plugins/templates, gratuidade para uso pessoal, e suporte nativo a wikilinks, frontmatter, templates e daily notes. O próprio vault vira o "banco de dados" do agente.

---

## Consequências

### Positivas
- Vault portável (pasta com markdown)
- Templates nativos + Templater plugin
- Graph view para descoberta
- Daily notes nativas
- Plugins para automação (QuickAdd, Templater, Dataview)

### Negativas / Riscos
- Sync mobile pago (contornável com Git/GitHub)
- Curva de aprendizado de plugins
- Dependência de app proprietário (mas arquivo aberto)

### Ações Necessárias
- [x] Criar vault vazio
- [x] Definir estrutura de pastas (00-99)
- [x] Criar AGENTS.md com regras
- [x] Criar templates base (_nota, _daily, _decisao, _nota-rapida)
- [x] Definir comandos de agente (/nr, /nn, /ndc, /nd)

---

## Validação

- **Revisar em:** 2027-03-10 (sugestão: 90 dias)
- **Critério de revisão:** Vault operacional, agente criando notas, estrutura de projetos funcionando

---

## Metadados

- **Projeto:** [[../00-visao.md]]
- **Autor:** Elias
- **Aprovador:** Elias
- **Relacionadas:** [[ADR 002 - Estrutura de Pastas Padrao.md]], [[ADR 003 - Formato de Frontmatter Obrigatorio.md]]
