# Replit

O [Replit](https://replit.com/) é um ambiente de desenvolvimento online, onde se pode criar projetos de forma colaborativa.

## Como fazer um cadastro

Existem 3 formas principais de se criar um usuário no replit.

1. Se você já tem uma conta no Github clique na opção `Continue with GitHub`
2. Se você já tem uma conta no Google clique na opção `Continue with Google`
3. Se prefere criar uma conta usando email e senha clique primeiro em `New to Replit? Sign up` e na próxima página clique em `Continue with email`

## Como criar um projeto React?

1. Na página inicial clique no botão `+ Create Repl`
2. No campo `Template` escolha a opção `React Javascript`
3. No campo `Title` escolha um nome para o seu projeto
4. Clique no botão `+ Create Repl`

## Como encontrar meus projetos?

Na página inicial, no lado esquerdo superior do site clique em `My Repls`

## Como adicionar pessoas para contribuir para o projeto?

1. Já dentro do projeto, no lado direito superior clique em `Invite`
2. Na janela que irá se abrir adicione o email ou o usuário a ser adicionado

## Como rodar e visualizar o projeto?

1. Clique no botão `Run` no canto superior da página do projeto
2. Visualize o seu site na aba `Webview`
3. Se preferir ver numa aba isolada clique no botão que parece uma seta, deixe o mouse em cima e certifique-se que a mensagem `Open in a new tab` aparece e clique

## Entendendo um projeto React no Replit

Na raíz do projeto temos algumas pastas e arquivos.

`index.html` -> este é o arquivo html inicial. Perceba que dentro da tag `<body>` temos uma `<div>` com o id `root`, e logo abaixo uma tag `<script>` apontando para o arquivo `/src/index.jsx`. E dentro da tag `<head>` temos uma tag `<link>` apontando para o arquivo `index.css`

`index.css` -> arquivo CSS genérico para todo o projeto, recomendável adicionar apenas estilos globais.

`src/index.jsx` -> arquivo criado automaticamente pelo React, responsável por injetar dinamicamente todo código `html` gerado dentro da `div` com o id `root`.

`src/App.jsx` -> componente principal de um projeto React. Todas as páginas de um projeto se originam dele.


