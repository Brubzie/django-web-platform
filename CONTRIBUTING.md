# Como contribuir para o projeto django-web-platform

Obrigado por contribuir! Siga estas orientações para mantermos o projeto organizado e fácil de evoluir.

---

## 🔀 Fluxo de Trabalho

1. **Crie uma branch para sua tarefa** (ver modelo abaixo).
2. Faça suas alterações sempre dentro da sua branch.
3. Antes de enviar, teste tudo localmente.
4. Abra um **Pull Request (PR)** explicando claramente o que fez.
5. Aguarde revisão de outro membro da equipe.

---

## 🧱 Padrão de Branches

Use sempre este formato:

```
feature/nome-da-feature
fix/descricao-da-correção
refactor/parte-reestruturada
style/ajustes-de-estilo
```

Exemplos:

* `feature/sistema-de-login`
* `fix/erro-na-home`
* `style/melhorias-no-header`

---

## 📝 Padrão de Commits

```
feat: adiciona nova funcionalidade
fix: corrige bug
refactor: melhora o código sem mudar comportamento
style: alterações visuais ou formatação
docs: atualização de documentação
```

---

## 🎨 Estilo de Código

* Use **Black** ou o formatador escolhido pela equipe.
* Evite funções longas.
* Nomeie arquivos, variáveis e funções com clareza.
* Comente apenas quando necessário.

---

# 🌐 Modelo de Branches do Projeto

```
main      → versão estável e pronta para produção
│
└── dev   → branch de desenvolvimento geral
     │
     ├── feature/*
     ├── fix/*
     ├── refactor/*
     └── style/*
```

Fluxo ideal:

* Desenvolvedores puxam da  **dev** .
* Cada feature segue seu desenvolvimento isolado.
* Após revisão, a feature vai para  **dev** .
* Quando tudo estiver estável, **dev** é fundida em  **main** .
