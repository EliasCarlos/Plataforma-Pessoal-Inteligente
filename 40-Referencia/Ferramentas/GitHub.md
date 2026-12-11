---
id: 20261211-0955
title: GitHub
area: referencia
type: ferramenta
tags: [ferramenta, referencia, git, hospedagem, colaboracao, ci-cd]
status: ativo
created: 20261211-0955
updated: 20261211-0955
---

# GitHub

> **Ferramenta de Referência** — Plataforma na nuvem para hospedar código, controlar versões e colaborar em projetos de software usando o sistema Git.

---

## 🛠️ O que é

O GitHub é uma plataforma na nuvem para hospedar código, controlar versões e colaborar em projetos de software usando o sistema Git. Pense nele como uma mistura de armazenamento na nuvem para código com espaço de trabalho colaborativo para times e comunidades de programação.

Você pode consultar os detalhes oficiais diretamente no [GitHub](https://github.com) ou na [documentação do GitHub](https://docs.github.com).

---

## ⚠️ Git e GitHub não são a mesma coisa

| Ferramenta | O que é | Onde roda |
|------------|---------|-----------|
| **Git** | Sistema de controle de versões distribuído (histórico, commits, branches) | Seu computador (local) |
| **GitHub** | Plataforma de hospedagem, colaboração e automação na nuvem | Nuvem (remote) |

> **Resumo:** Git = motor local; GitHub = garagem na nuvem + ferramentas de colaboração.

---

## 🎯 Para que serve no dia a dia

- **Guardar e versionar projetos:** Salva o código na nuvem e consegue voltar a versões anteriores se algo quebrar.
- **Colaborar em equipe:** Várias pessoas podem trabalhar no mesmo projeto sem sobrescrever o trabalho umas das outras.
- **Participar de código aberto:** Explora projetos públicos, envia melhorias (PRs) e acompanha problemas (Issues).
- **Automatizar tarefas:** Com **Actions**, **Pull Requests** e **Copilot**, dá para revisar código, rodar testes automáticos e publicar aplicações.

---

## ⚙️ Como funciona na prática

| Conceito | Descrição |
|----------|-----------|
| **Repositório** | É a pasta do seu projeto na plataforma, que pode ser pública ou privada. |
| **Branch** | É uma ramificação paralela para testar uma ideia ou criar uma funcionalidade sem mexer na versão principal. |
| **Commit** | É o registro de uma alteração salva no histórico do projeto. |
| **Pull Request (PR)** | É o pedido para revisar e unir as mudanças de uma branch ao código principal. |

---

## 🔧 Como usar / Configuração

### Primeiros Passos
```bash
# 1. Criar conta em github.com
# 2. Gerar SSH key (recomendado)
ssh-keygen -t ed25519 -C "seu@email.com"
# 3. Adicionar chave pública em Settings > SSH and GPG keys
```

### Clonar Repositório
```bash
# HTTPS
git clone https://github.com/usuario/repo.git

# SSH (recomendado)
git clone git@github.com:usuario/repo.git
```

### Workflow Básico
```bash
# 1. Criar branch para feature
git checkout -b feature/nova-funcionalidade

# 2. Fazer alterações e commitar
git add .
git commit -m "feat: adiciona nova funcionalidade"

# 3. Enviar para GitHub
git push origin feature/nova-funcionalidade

# 4. Abrir Pull Request no site
```

---

## 🔗 Relacionadas

- [[Git]] — O motor por trás do GitHub
- [[GitLab]] — Alternativa open source
- [[GitHub Actions]] — CI/CD nativo
- [[GitHub Copilot]] — IA para código
- [[Pull Request]] — Fluxo de revisão
- [[Issues]] — Rastreamento de tarefas/bugs

---

## 📋 Meu Workflow / Uso Pessoal

### Repositórios Principais
- `EliasCarlos/Plataforma-Pessoal-Inteligente` — Este vault
- `EliasCarlos/outros-projetos` — ...

### Configurações Úteis
- **Branch protection** na `main` (requer PR + review)
- **Dependabot** para atualizações de segurança
- **Codespaces** para dev rápido no navegador

---

## 📚 Documentação / Recursos

- [GitHub Docs](https://docs.github.com) — Documentação oficial completa
- [GitHub Skills](https://skills.github.com) — Cursos interativos gratuitos
- [GitHub Cheatsheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [GitHub CLI (gh)](https://cli.github.com) — GitHub no terminal

---

## ⭐ Avaliação Pessoal

| Critério | Nota (1-5) | Comentário |
|----------|------------|------------|
| Utilidade | 5 | Padrão da indústria |
| Facilidade | 4 | UI intuitiva, curva suave |
| Funcionalidades | 5 | Actions, Copilot, Codespaces, etc. |
| Ecossistema | 5 | Maior comunidade open source |
| Preço | 4 | Gratuito generoso, pago para features avançadas |
