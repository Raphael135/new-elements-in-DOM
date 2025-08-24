# 📌 Criando Novos Elementos no DOM com JavaScript

Este módulo ensina como criar e adicionar elementos dinamicamente ao DOM usando JavaScript puro. A técnica é útil para interfaces interativas, como formulários dinâmicos, listas de tarefas, entre outros.

---

## 🧱 Estrutura HTML base

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Criando Novos Elementos no DOM</title>
    <script src="./index.js"></script>
  </head>
  <body>
    <h1>Criando Novos Elementos no DOM</h1>
    <button onclick="addInput()">Adicionar Input</button>
    <ul id="inputs"></ul>
  </body>
</html>
```

---

## ⚙️ Função JavaScript: `addInput()`

Essa função é responsável por criar um novo item de lista (`<li>`) com um campo de input e adicioná-lo ao elemento `<ul>` com o ID `inputs`.

```javascript
function addInput() {
  const ul = document.getElementById('inputs');

  const newLi = document.createElement('li');
  newLi.className = 'list-item';
  newLi.innerText = 'Novo input: ';

  const newInput = document.createElement('input');
  newInput.type = 'text';
  newInput.name = 'input';

  newLi.appendChild(newInput);
  ul.appendChild(newLi);
}
```

---

## 🧠 Etapas do processo

1. **Criar o elemento** com `document.createElement()`
2. **Adicionar conteúdo** com `innerText` ou `innerHTML`
3. **Configurar atributos** como `type`, `name`, `className`
4. **Inserir no DOM** com `appendChild()`

---

## ✅ Resultado esperado

Ao clicar no botão “Adicionar Input”, um novo campo de texto será inserido na lista abaixo, permitindo a criação dinâmica de inputs.
