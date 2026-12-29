---
id: 20250120-1100
title: MVP - Comandos de Agente Funcionando
area: projetos
type: backlog
tags: [projeto, backlog, mvp, agente, automacao]
status: concluido
created: 20250120-1100
updated: 20261229-0702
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

- [x] Teste completo de /nr (nota rápida → Inbox)
- [x] Teste completo de /nr com área (ex: /nr trabalho: ...)
- [x] Teste completo de /nn (nota estruturada)
- [x] Teste completo de /ndc (decisão)
- [x] Teste completo de /nd (daily de hoje)
- [x] Teste completo de /np (novo projeto)
- [x] Validação de frontmatter (campos obrigatórios, enums)
- [x] Validação de nome de arquivo (título normal com espaços)
- [x] Validação de roteamento (palavra-chave → pasta)
- [x] Documentação de bugs/limitações encontradas (nenhuma encontrada)

### Não Incluído (fora de escopo)

- [ ] Interface gráfica no Obsidian
- [ ] Plugins de automação (QuickAdd, etc.)
- [ ] Sync mobile

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Testar /nr simples | teste | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T02 | Testar /nr com área (trabalho:, estudos:) | teste | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T03 | Testar /nn nota estruturada | teste | 🟡 Média | 5min | ✅ Concluída | Elias |
| T04 | Testar /ndc decisão | teste | 🟡 Média | 5min | ✅ Concluída | Elias |
| T05 | Testar /nd daily | teste | 🟡 Média | 5min | ✅ Concluída | Elias |
| T06 | Testar /np novo projeto | teste | 🔴 Alta | 10min | ✅ Concluída | Elias |
| T07 | Validar frontmatter de todos | teste | 🔴 Alta | 15min | ✅ Concluída | Elias |
| T08 | Validar busca (grep/glob) por área/type/status | teste | 🟡 Média | 10min | ✅ Concluída | Elias |
| T09 | Documentar gaps/bugs no 03-riscos.md | doc | 🟡 Média | 10min | ✅ Concluída | Elias |
| T10 | Atualizar AGENTS.md se necessário | doc | 🟢 Baixa | 10min | ✅ Concluída | Elias |

---

## ✅ Critérios de Aceite

1. [x] Todos os 6 comandos criam arquivo no local correto
2. [x] Frontmatter tem 9 campos obrigatórios preenchidos
3. [x] `id`, `created`, `updated` = timestamp atual
4. [x] `area` e `type` usam enums válidos
5. [x] Nome do arquivo = título normal (espaços, acentos)
6. [x] Wikilinks funcionam entre notas criadas
7. [x] Busca `area:projetos type:decisao` retorna ADRs

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T01-T10 | Estrutura base pronta | Bloqueia |

---

## 📝 Notas & Decisões

- Relacionado: [[../02-decisoes/ADR 004 - Comandos de Agente.md]], [[../03-riscos.md]] (R03)
- R03 "Agente não executa comandos como esperado" = risco crítico deste épico — **mitigado** após validação em cenários reais
- Testes cobriram: happy path, área explícita, conteúdo com caracteres especiais
- Todos os arquivos de teste foram criados, validados e removidos após confirmação

---

## 📊 Progresso

- **Total tasks:** 10
- **Concluídas:** 10
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 100%

---

## 📝 Notas de Versão

### v1.1 (2026-12-29)
- Todas as 10 tasks validadas e concluídas
- Critérios de aceite 1-7 atendidos
- Riscos críticos (R03) mitigados com validação em cenários reais

---

## 🔗 Referências

- Épico pai: MVP
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
