# JavaScript Review

Lorem Ipsum...

## Variáveis

Usaremos duas _palavras reservadas_ para declarar variáveis. `let` oi `const`.

`let` para variáveis que durante o programa podem/devem mudar de valor.
`const` para variáveis que não irão mudar de valor, mas também para **arrays**, **objetos** e **funções**.

### Tipos Primitivos

`string` (texto) -> exemplo: "qualquer texto", 'aspas simples', \`acento grave (crase)\`

`number` (numero) -> 123, 12.48 , 10000

`boolean` (booleano) -> true, false, "true"

`null` (nulo)

`undefined` (indefinido)

### Tipos complexos

`Array` -> uma lista de dados ordenados pelo índice, sempre começando pelo index 0.

Como identificar um array? Sempre entre colchetes onde os elementos são separados por vírgula
->

```javascript
const minhaLista = [21, 54, 154, 54, "pc", 'maça', true]
```
Como acessar um elemento específico de um array?
-> nome da variável + colchetes com 0 índice dentro

```javascript
minhaLista[3] // 54
```

`Objeto` -> é uma coleção de pares de chave e valor, nos quais cada chave está associada a um determinado valor. Esse tipo de estrutura permite armazenar e acessar informações de forma eficiente, fornecendo uma maneira conveniente de organizar dados relacionados.

## Nullish Coalescing

[Link MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)

O operador de coalescência nula (`??`) é um operador lógico que retorna o seu operando do lado direito quando o seu operador do lado esquerdo é [`null`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Operators/null) ou [`undefined`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/undefined). Caso contrário, ele retorna o seu operando do lado esquerdo.

## Desestruturação

[Link MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

## Parâmetros Rest

[Link MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Functions/rest_parameters)

## Short Syntax

## Optional Chaining

## Métodos de Array

## Template literals

## Promises