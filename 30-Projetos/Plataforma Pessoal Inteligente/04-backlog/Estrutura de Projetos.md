---
id: 20250120-1000
title: Estrutura de Projetos — 30-Projetos/ Operacional
area: projetos
type: backlog
tags: [projeto, backlog, projetos, estrutura]
status: concluido
created: 20250120-1000
updated: 20251210-1145
projeto: "Plataforma Pessoal Inteligente"
epico: "Estrutura de Projetos"
prioridade: alta
---

# Backlog: Estrutura de Projetos — 30-Projetos/ Operacional

> Épico/Feature do projeto **Plataforma Pessoal Inteligente**. Uma feature = um arquivo em `04-backlog/`.

---

## 🎯 Objetivo da Feature

Implementar a estrutura padronizada de projetos (ADR 005) com templates, pastas e arquivos iniciais do primeiro projeto real (este próprio).

---

## 📦 Escopo

### Incluído
- [x] Templates de projeto: _projeto.md, _plano.md, _decisao-projeto.md, _risco.md, _backlog-epico.md, _meeting-projeto.md, _retro.md, _entregavel.md
- [x] Pasta do projeto "Plataforma Pessoal Inteligente" com subpastas
- [x] 00-visao.md (charter)
- [x] 01-roadmap.md
- [x] 03-riscos.md
- [x] 5 ADRs iniciais em 02-decisoes/
- [x] 3 backlog épicos em 04-backlog/
- [x] Comando `/np` para criar novo projeto (testado com "Projeto Teste")
- [x] Index de entregáveis (07-entregaveis/index.md)
- [x] Validação com cenário real: projeto teste criado, estrutura completa verificada

### Não Incluído (fora de escopo)
- [ ] Integração com ferramentas externas (GitHub, Linear, etc.)
- [ ] Dashboard Dataview de projetos

---

## 🧩 Tasks / Histórias

| ID | Task | Tipo | Prioridade | Estimativa | Status | Responsável |
|----|------|------|------------|------------|--------|-------------|
| T01 | Criar 8 templates de projeto | doc | 🔴 Alta | 45min | ✅ Concluída | Elias |
| T02 | Criar estrutura de pastas do projeto | infra | 🔴 Alta | 5min | ✅ Concluída | Elias |
| T03 | Criar 00-visao.md (charter) | doc | 🔴 Alta | 15min | ✅ Concluída | Elias |
| T04 | Criar 01-roadmap.md | doc | 🔴 Alta | 15min | ✅ Concluída | Elias |
| T05 | Criar 03-riscos.md | doc | 🔴 Alta | 15min | ✅ Concluída | Elias |
| T06 | Criar 5 ADRs iniciais | doc | 🔴 Alta | 30min | ✅ Concluída | Elias |
| T07 | Criar 3 backlog épicos | doc | 🔴 Alta | 20min | ✅ Concluída | Elias |
| T08 | Implementar comando `/np` | dev | 🟡 Média | 30min | ✅ Concluída | Elias |
| T09 | Criar 07-entregaveis/index.md | doc | 🟢 Baixa | 10min | ✅ Concluída | Elias |
| T10 | Validar estrutura com cenários reais | teste | 🔴 Alta | 20min | ✅ Concluída | Elias |

---

## ✅ Critérios de Aceite

1. [x] Templates criam arquivos com frontmatter correto
2. [x] Projeto "Plataforma Pessoal Inteligente" tem estrutura completa
3. [x] ADRs rastreiam decisões chave
4. [x] Backlog tem épicos com tasks rastreáveis
5. [x] Comando `/np` cria projeto novo em < 10 seg (validado com "Projeto Teste")
6. [x] Busca `area:projetos type:decisao` retorna ADRs do projeto (validado via /busca)

---

## 🔗 Dependências

| Task | Depende de | Tipo |
|------|------------|------|
| T02 | T01 | Bloqueia |
| T03-T07 | T02 | Bloqueia |
| T08 | T01, ADR 004 | Bloqueia |

---

## 📝 Notas & Decisões

- Relacionado: [[../02-decisoes/ADR 005 - Estrutura de Projetos.md]]
- Decisão: 1 arquivo por épico em 04-backlog/, 1 ADR por decisão em 02-decisoes/
- Decisão: nome da pasta = título normal com espaços
- Este próprio backlog é o segundo épico do projeto

---

## 📊 Progresso

- **Total tasks:** 10
- **Concluídas:** 10
- **Em andamento:** 0
- **Bloqueadas:** 0
- **% Concluído:** 100%

---

## 🔗 Referências

- Épico pai: Estrutura de Projetos
- Roadmap: [[../01-roadmap.md]]
- Projeto: [[../00-visao.md]]
