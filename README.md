# Desafio Semanal

Resolva o desafio proposto no Discord e envie sua solução via **Pull Request** neste repositório.

---

## ✅ Critérios de avaliação (como vaga real)

| Critério | O que avaliamos |
|----------|-----------------|
| **Funciona?** | Requisitos atendidos |
| **Clareza do código** | Nomes, organização, legibilidade |
| **Tratamento de erro** | Não esconder falha — erros visíveis e tratados |
| **README** | Explica como rodar e testar |
| **Commits / PR** | Explica o que mudou de forma clara |

---

## 🚫 Regras

- **Nada de copiar solução pronta.** Código deve ser seu (ou com crédito explícito).
- **Se usar IA,** diga onde usou e por quê (transparência).
- **Melhor entregar simples e bem feito** do que “grande e quebrado”.

---

## 📦 Como começar

1. Use o template: **https://github.com/erys07/desafio-semanal**
2. Faça **fork** do repositório (veja abaixo).
3. Resolva o desafio no seu fork.
4. Abra um **PR** com sua solução (obrigatório — veja abaixo).

---

## 🔱 Como fazer um fork

Um **fork** é uma cópia do repositório na sua conta do GitHub. Você trabalha na sua cópia e depois envia as mudanças de volta via PR.

1. Acesse **https://github.com/erys07/desafio-semanal**
2. Clique no botão **Fork** (canto superior direito da página).
3. Escolha sua conta — o GitHub criará um repo igual em `github.com/SEU-USUARIO/desafio-semanal`.
4. No seu computador, clone **o seu fork** (não o repo original):
   ```bash
   git clone https://github.com/SEU-USUARIO/desafio-semanal.git
   cd desafio-semanal
   ```
5. Crie uma branch para sua solução (recomendado):
   ```bash
   git checkout -b minha-solucao
   ```
6. Faça suas alterações, commite e envie para o **seu** fork:
   ```bash
   git add .
   git commit -m "Descrição do que você fez"
   git push origin minha-solucao
   ```

Depois disso, você está pronto para abrir o PR (veja a seção abaixo).

---

## 🔀 Como criar um Pull Request (PR)

O **PR** é o pedido para que suas alterações do seu fork entrem no repositório original.

1. Com seu código já commitado e enviado para o **seu fork** no GitHub, abra o seu fork no navegador: `https://github.com/SEU-USUARIO/desafio-semanal`
2. O GitHub costuma mostrar um banner amarelo: **“Compare & pull request”** — clique nele.  
   Se não aparecer, clique em **Pull requests** → **New pull request**.
3. Confirme que está assim:
   - **base:** `erys07/desafio-semanal` → branch `main` (repo original)
   - **compare:** `SEU-USUARIO/desafio-semanal` → branch `minha-solucao` (ou a que você usou)
4. Preencha o **título** e a **descrição** do PR:
   - Título curto e claro (ex.: “Solução do desafio #877Con”).
   - Na descrição, explique o que você fez, como rodar e como testar (ajuda quem for revisar).
5. Clique em **Create pull request**.
6. Copie o link do PR (ex.: `https://github.com/erys07/desafio-semanal/pull/1`) e use no envio no Discord (seção “Como enviar” abaixo).

---

## 📤 Como enviar

Poste no canal **#envio-desafios** usando este formato:

```
Desafio: #877Con
Link PR: [cole o link do seu PR aqui]
```

---

Boa sorte. 🚀
