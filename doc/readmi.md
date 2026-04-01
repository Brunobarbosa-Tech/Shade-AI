# 🎨 AI Background Generator - Fundo Mágico

Aplicação web que utiliza Inteligência Artificial integrada com automação via n8n para gerar backgrounds personalizados a partir de descrições em texto.

O usuário descreve o fundo desejado, e o sistema retorna código HTML e CSS, além de aplicar o resultado visual em tempo real na interface.

---

## 🚀 Tecnologias Utilizadas

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* n8n (Automação Backend)
* Google Gemini (IA)
* Google Fonts

---

## 📁 Estrutura de Pastas

```bash
📦 projeto
 ┣ 📂 doc
 ┃ ┗ 📄 README.md
 ┣ 📂 src
 ┃ ┣ 📂 css
 ┃ ┃ ┣ 📄 reset.css
 ┃ ┃ ┣ 📄 style.css
 ┃ ┃ ┗ 📄 responsivo.css
 ┃ ┣ 📂 js
 ┃ ┃ ┗ 📄 script.js
 ┃ ┣ 📂 images
 ┃ ┃ ┗ 🖼️ imagens do projeto
 ┣ 📄 index.html
```

---

## 📄 Descrição dos Arquivos

### 📌 index.html

Responsável pela estrutura da aplicação.

Contém:

* Header com título e descrição
* Formulário para entrada de texto
* Área de preview do background
* Área de exibição de código HTML e CSS

Função:
Organizar a interface e permitir a interação do usuário.

---

### 🎨 style.css

Arquivo principal de estilização.

Contém:

* Layout geral
* Estilização de cards
* Botões com gradiente
* Tipografia e cores
* Background fixo

Destaques:

* Uso de background responsivo (cover)
* Efeitos visuais modernos (hover, sombras, transparência)

---

### 🔄 reset.css

Remove estilos padrão do navegador.

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

Função:
Garantir consistência visual entre navegadores.

---

### 📱 responsivo.css

Responsável pela adaptação para dispositivos móveis.

* Ajusta tamanhos de fonte
* Transforma layout em coluna
* Melhora leitura em telas menores

```css
@media (max-width: 768px)
```

---

### ⚙️ script.js

Responsável pela lógica da aplicação.

---

## 🧠 Funcionamento do Frontend

### 1. Captura do evento do formulário

```js
form.addEventListener("submit", async function (event)
```

Evita o recarregamento da página:

```js
event.preventDefault();
```

---

### 2. Captura do texto do usuário

```js
const description = textarea.value.trim();
```

Valida se o campo não está vazio.

---

### 3. Feedback visual (Loading)

```js
setLoading(true);
```

Altera o texto do botão para indicar processamento.

---

### 4. Requisição para o backend (n8n)

```js
fetch("WEBHOOK_URL", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ description }),
});
```

---

### 5. Recebimento da resposta

Formato esperado:

```json
{
  "html": "...",
  "css": "..."
}
```

---

### 6. Exibição do código

```js
htmlCode.textContent = data.html;
cssCode.textContent = data.css;
```

---

### 7. Preview do background

```js
preview.innerHTML = html;
```

---

### 8. Aplicação dinâmica do CSS

```js
const styleElement = document.createElement("style");
styleElement.textContent = css;
document.head.appendChild(styleElement);
```

Remove estilos anteriores para evitar conflitos.

---

## 🔗 Integração com n8n (Backend com IA)

O n8n atua como backend automatizado, responsável por processar o texto do usuário e gerar o código visual.

---

## 🧠 Estrutura do Workflow (n8n)

### 🔄 Fluxo Geral

```text
Frontend → Webhook → IA → Tratamento → Resposta → Frontend
```

---

## 📦 Nodes do Workflow

### 🔗 1. Webhook

Responsável por receber requisições HTTP do frontend.

* Método: POST
* Entrada:

```json
{
  "description": "texto do usuário"
}
```

---

### 🤖 2. AI Agent

Responsável por:

* Interpretar o texto do usuário
* Gerar HTML e CSS
* Seguir regras definidas no prompt

---

### 🧠 3. Google Gemini

Modelo de IA responsável por:

* Criar animações CSS
* Gerar estruturas HTML
* Produzir backgrounds dinâmicos

---

### 🧹 4. Code (JavaScript)

Responsável por limpar a resposta da IA.

```js
const output = $input.first().json.output
  .replace("json", "")
  .replaceAll("`", "");

return { output };
```

Função:

* Remover crases
* Corrigir formatação JSON

---

### 📤 5. Respond to Webhook

Responsável por enviar a resposta final para o frontend.

---

## ⚠️ Melhoria Recomendada

Converter a resposta para JSON válido:

```js
const raw = $input.first().json.output
  .replace("json", "")
  .replaceAll("`", "");

const parsed = JSON.parse(raw);

return parsed;
```

Benefícios:

* Evita erros no frontend
* Padroniza resposta
* Torna o sistema mais robusto

---

## 🎯 Objetivo do Projeto

* Gerar backgrounds com IA
* Exibir preview em tempo real
* Mostrar código HTML e CSS
* Automatizar criação visual

---

## 💡 Funcionalidades

* Geração de backgrounds com IA
* Preview em tempo real
* Exibição de código HTML e CSS
* Aplicação dinâmica de estilos
* Interface moderna e responsiva

---

## ⚠️ Pontos de Atenção

* Corrigir variável `err` para `error`
* Melhorar tratamento de erros
* Adicionar feedback visual ao usuário

---

## 📈 Possíveis Evoluções

* Botão para copiar código
* Download do background
* Histórico de criações
* Exportação como imagem
* Integração com outras APIs de IA
* Interface estilo SaaS
* Sistema de login

---

## 🧠 Arquitetura do Projeto

```text
Frontend (HTML, CSS, JS)
        ↓
Webhook (n8n)
        ↓
IA (Google Gemini)
        ↓
Processamento (Code Node)
        ↓
Resposta JSON
        ↓
Renderização no Frontend
```

---

## 👨‍💻 Autor

Projeto desenvolvido com foco em:

* Frontend moderno
* Integração com APIs
* Automação com n8n
* Uso de Inteligência Artificial

---

## 🚀 Conclusão

Este projeto demonstra uma arquitetura moderna utilizando frontend + automação + IA, permitindo gerar interfaces visuais dinamicamente.

Trata-se de uma base sólida para evolução em um produto real (SaaS), com potencial para monetização e escalabilidade.

---
