---
id: 20261211-0952
title: Git
area: referencia
type: ferramenta
tags: [ferramenta, referencia, versionamento, cli]
status: ativo
created: 20261211-0952
updated: 20261211-0952
---

# Git

> **Ferramenta de Referência** — Sistema de controle de versões distribuído e gratuito.

---

## 🛠️ O que é

O Git é um sistema de controle de versões distribuído e gratuito que registra o histórico de alterações de arquivos — geralmente códigos de programação — para você voltar atrás quando algo quebra e trabalhar em equipe sem atropelos.

Criado por Linus Torvalds em 2005 para o kernel do Linux, ele roda direto no seu computador (mesmo offline) e é o motor por trás de plataformas como o GitHub.

---

## 🎯 Para que serve

- Controle de versão de código e arquivos
- Histórico completo de mudanças (quem, quando, o quê)
- Trabalho em paralelo via branches
- Colaboração em equipe (merge, pull requests)
- Backup distribuído (cada clone é um backup completo)
- Funciona offline (repositório local completo)

---

## ⚙️ Conceitos Principais

| Conceito | Descrição |
|----------|-----------|
| **Repositório** | A pasta do projeto monitorada pelo Git, com todo o histórico de mudanças. |
| **Commit** | Um "ponto salvo" (instantâneo) das alterações feitas em um momento, acompanhado de uma mensagem explicando o que mudou. |
| **Branch** | Um ramo paralelo de desenvolvimento, ótimo para testar uma nova funcionalidade ou corrigir um bug sem mexer na versão principal. |
| **Merge** | A união das alterações de um branch em outro. |
| **Repositório Remoto** | A versão do projeto hospedada na nuvem (como no GitHub) para sincronizar código entre pessoas e máquinas. |

---

## ⚙️ Como usar / Configuração

### Instalação
```bash
# Ubuntu/Debian
sudo apt install git

# macOS
brew install git

# Windows
winget install Git.Git
```

### Configuração Inicial
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
git config --global init.defaultBranch main
```

---

## 📋 Comandos do Dia a Dia

| Comando | Descrição |
|---------|-----------|
| `git init` | Inicia um repositório Git na pasta atual. |
| `git status` | Mostra quais arquivos foram modificados ou preparados. |
| `git add .` | Envia as alterações para a área de preparação (stage). |
| `git commit -m "mensagem"` | Grava as alterações preparadas no histórico. |
| `git push` | Envia seus commits para o repositório remoto. |
| `git pull` | Baixa novidades do repositório remoto. |
| `git log` | Mostra histórico de commits. |
| `git diff` | Mostra diferenças entre arquivos/commits. |
| `git branch` | Lista branches. |
| `git checkout -b nova-branch` | Cria e muda para nova branch. |
| `git merge branch` | Une branch atual com outra. |

---

## 🔗 Relacionadas

- [[GitHub]] — Plataforma de hospedagem de repositórios Git
- [[GitLab]] — Alternativa ao GitHub
- [[Conventional Commits]] — Padrão de mensagens de commit
- [[Git Flow]] — Modelo de branching

---

## 📋 Minha Configuração / Workflow

### Aliases Úteis
```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --all"
```

---

## 📚 Documentação / Recursos

- [Docs Oficiais](https://git-scm.com/doc)
- [Pro Git Book (gratuito)](https://git-scm.com/book/pt-br/v2)
- [Git Cheatsheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Oh Shit, Git!?!](https://ohshitgit.com/) — Resolvendo problemas comuns

---

## ⭐ Avaliação Pessoal

| Critério | Nota (1-5) | Comentário |
|----------|------------|------------|
| Utilidade | 5 | Essencial para qualquer dev |
| Facilidade | 3 | Curva de aprendizado média |
| Documentação | 5 | Excelente, abundante |
| Ecossistema | 5 | Padrão da indústria |
