# React

React é uma biblioteca JavaScript de código aberto utilizada para construir interfaces de usuário interativas e reativas. Ela foi desenvolvida pelo Facebook e é amplamente utilizada para desenvolver aplicações web modernas e single-page applications (SPA).

## Criando um projeto React

Para criar um projeto React precisamos do [Node JS](https://github.com/conexoes-perifericas/react/wiki/Node-JS) instalado no computador. Por questões de tempo e praticidade, neste curso iremos usar o [Replit](https://github.com/conexoes-perifericas/react/wiki/Replit) como plataforma padrão para rodar os projetos.

## Estrutura de pastas

Um projeto react é composto de diversas pastas e arquivos.

- `package.json` - este arquivo detém informações cruciais para o funcionamento do projeto, como pacotes necessários, scripts, licenças etc...
- `src` - pasta onde deve ficar todo o código do projeto.

## Componente React

Em react tudo é componente! Pequenas partes onde podemos encapsular/guardar códigos e reutilizar sempre que necessário.

![Perfil Instagram](https://cdn.mos.cms.futurecdn.net/WhUURW2oz94Un9nWSGekQU.jpg)

Por exemplo no projeto do instagram deve existir um componente chamado perfil, que é exatamente igual para todos, a mesma disposição de elementos, tamanho de fonte, background etc... mudando apenas os dados e fotos de cada usuário.

Existem duas formas de criar componentes. Componentes baseados em classes e baseados em funções.

Vamos focar em componentes funcionais, visto que é a forma mais moderna de escrever componentes.

Um componente é justamente uma função que retorna um trecho de HTML. No react usamos uma sintaxe diferente que chamamos de JSX. Lembra que no HTML escrevemos os elementos e o navegador interpreta o código e transforma em site? Pois bem, um arquivo JSX é lido pelo Node JS e só depois é transformado em um arquivo HTML simples.

Outra coisa interessante do JSX é que podemos misturar JavaScript e HTML ao mesmo tempo.

### Vamos à prática

Dentro da pasta `src` crie um arquivo chamado `SayHello` com a extensão `.jsx`.

Um componente react sempre deve seguir a convenção `PascalCase` que consiste em todas as palavras terem a primeira letra maíuscula.
Por exemplo:

- Frevo de rua -> `FrevoDeRua`
- Ariel Silva -> `ArielSilva`
- Carro -> `Carro`

Dentro do arquivo escreva uma função que retorna um título de nível 1 com o texto `Hello`. O nome dessa função sempre deve ter exatamente o mesmo nome do arquivo, inclusive as letras maiúsculas e minúsculas.

Logo após faça com que essa função possa ser chamada por qualquer outro arquivo do projeto. Isso se chama `exportação` e usamos as palavras reservadas `export` e `default` para exportar uma função.

```jsx
function SayHello() {
  return(
    <h1>Hello</h1>
  )
}

export default SayHello
```

No arquivo `App.jsx` importe o componente `SayHello` para que possamos usá-lo.

```jsx
import SayHello from './SayHello'
```

Depois troque retorno da função `App` para o componente que acabou de criar:

```jsx
return (
    <SayHello />
  )
```

Agora tente renderizar 5 vezes o mesmo componente e veja o que acontece na tela.