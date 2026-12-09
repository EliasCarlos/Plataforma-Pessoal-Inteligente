---
id: 20250120-1100
title: MVP - Comandos de Agente Funcionando
area: projetos
type: backlog
tags: [projeto, backlog, mvp, agente, automacao]
status: planejado
created: 20250120-1100
updated: 20250120-1430
projeto: "Plataforma Pessoal Inteligente"
epico: "MVP"
prioridade: alta
---

# Backlog: MVP — Comandos de Agente Funcionando

> Épico/Feature do projeto **Plataforma Pessoal Inteligente**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Validar que o agente executa todos os comandos (/nr, /nn, /ndc, /nd, /np) corretamente em cenários reais, criando notas com frontmatter válido nos destinos certos.

---

## 📦 Escopo

### Incluído
- [ ] Teste completo de /nr (nota rápida → Inbox)
- [ ] Teste completo de /nr com área (ex: /nr trabalho: ...)
- [ ] Teste completo de /nn (nota estruturada)
- [ ] Teste completo de /ndc (decisão)
- [ ] Teste completo de /nd (daily de hoje)
- [ ] Teste completo de /np (novo projeto)
- [ ] Validação de frontmatter (campos obrigatórios, enums)
- [ ] Validação de nome de arquivo (título normal com espaços)
- [ ] Validação de roteamento (palavra-chave → pasta)
- [ ] Documentação de bugs/limitações encontradas

### Não Incluído (fora de escopo)
- [ ] Interface gráfica no Obsidian
- [ ] Plugins de automação (QuickAdd, etc.)
- [ ] Sync mobile

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Testar /nr simples | teste | 🔴 Alta | 5min | ⚪ Pendente | Elias |
| T02 | Testar /nr com área (trabalho:, estudos:) | teste | 🔴 Alta | 5min | ⚪ Pendente | Elias |
| T03 | Testar /nn nota estruturada | teste | 🟡 Média | 5min | ⚪ Pendente | Elias |
| T04 | Testar /ndc decisão | teste | 🟡 Média | 5min | ⚪ Pendente | Elias |
| T05 | Testar /nd daily | teste | 🟡 Média | 5min | ⚪ Pendente | Elias |
| T06 | Testar /np novo projeto | teste | 🔴 Alta | 10min | ⚪ Pendente | Elias |
| T07 | Validar frontmatter de todos | teste | 🔴 Alta | 15min | ⚪ Pendente | Elias |
| T08 | Validar busca (grep/glob) por área/type/status | teste | 🟡 Média | 10min | ⚪ Pendente | Elias |
| T09 | Documentar gaps/bugs no 03-riscos.md | doc | 🟡 Média | 10min | ⚪ Pendente | Elias |
| T10 | Atualizar AGENTS.md se necessário | doc | 🟢 Baixa | 10min | ⚪ Pendente | Elias |

---

## ✅ Critérios de Aceite

1. [ ] Todos os 6 comandos criam arquivo no local correto
2. [ ] Frontmatter tem 9 campos obrigatórios preenchidos
3. [ ] `id`, `created`, `updated` = timestamp atual
4. [ ] `area` e `type` usam enums válidos
5. [ ] Nome do arquivo = título normal (espaços, acentos)
6. [ ] Wikilinks funcionam entre notas criadas
7. [ ] Busca `area:projetos type:decisao` retorna ADRs

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T01-T10 | Estrutura base pronta | Bloqueia |

---

## 📝 Notas & Decisões

- Relacionado: [[../02-decisoes/ADR 004 - Comandos de Agente.md]], [[../03-riscos.md]] (R03)
- R03 "Agente não executa comandos como esperado" = risco crítico deste épico
- Testes devem cobrir: happy path, área explícita, conteúdo com caracteres especiais

---

## 📊 Progresso

- **Total tasks:** 10
- **Concluídas:** 0
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 0%

---

## 🔗 Referências

- Épico pai: MVP
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
