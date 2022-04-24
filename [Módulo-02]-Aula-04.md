## Revisão interações no js

#### Palavras chave e seus significados

Argumento
Chamada
Inicialização
Retorno
Tipo
Variável
Valor

let
false
true


#### Variáveis

Um computador lembra de coisas quando dizemos para ele guardar essa 'coisa' numa variável. Uma variável sempre precisa ser inicializada (usando `let`) e depois pode ser modificada da forma que queremos. Uma inicialização de variável sempre é assim: `let umaVariavel`. A palavra `let` no começo da inicialização é uma palavra reservada do Javascript que significa em português 'deixe'. Podemos inicializar uma variável já com um valor, por exemplo: `let minhaIdade = 35`. Aqui estamos 'dizendo' pro computador para ele lembrar da minha idade sempre que eu usar a variável `minhaIdade`. Aqui podemos ler também dessa forma:<br/>

`let minhaIdade = 35` -> Deixe que minhaIdade seja igual a 35<br/>
`let deOnde = 'Brasil'` -> Deixe que deOnde seja igual a 'Brasil'<br/>
`let meuNome = 'Pedro'`-> Deixe que meuNome seja igual a 'Pedro'<br/>

Depois de inicializar uma variável, podemos pedir pro computador qual o valor dela. Se eu 'chamar' a variável `minhaIdade` o computador vai retornar 35. Se eu 'chamar' a variável `deOnde` ele vai retornar 'Brasil'. Se eu chamar `meuNome` ele retorna 'Pedro'.<br/>

Se quisermos, podemos modificar variáveis já inicializadas, aí não precisamos escrever a palavra `let` de novo:

`minhaIdade = 36` -> Agora, deixe que minhaIdade seja igual a 36<br/>
`deOnde = 'Mundo'` -> Agora, deixe que deOnde seja igual a 'Mundo'<br/>
`meuNome = 'Pedro'`-> Deixe que meuNome seja igual a 'Pedro'<br/>



#### Funções básicas

Uma chamada de função sempre tem esse formato: `nomeDeFuncao(argumentos)`. Aqui `nomeDeFuncao` representa o nome da função, esse nome é seguido sem nenhum espaço por um abre parentesis `(`. Dentro dos parentesis colocamos os argumentos que aquela função suporta, sempe lembrando de fechar depois com um fcha parentesis `)`.

<table>
  <tr>
    <td>Nome da função</td>
    <td>Descrição</td>
    <td>Exemplo de uso 1</td>
    <td>Exemplo de uso 2</td>
  </tr>
  <tr>
    <td>typeof()</td>
    <td>Essa função nos mostra o tipo do argumento que passamos para ela</td>
    <td>typeof('44') // string</td>
    <td>typeof(44) // number</td>
  </tr>
  <tr>
    <td>alert()</td>
    <td>Essa função abre uma caixa na tela e sempre recebe uma string</td>
    <td>alert('Olá, Mundo!')</td>
    <td>alert('Este é o curso online de programação do MTST.')</td>
  </tr>
  <tr>
    <td>prompt()</td>
    <td>Esse função serve para pedir informações a quem está interagindo com nosso programa, podemos passar uma string como forma de pergunta ao usuário. E podemos salvar essa informação numa variável se quisermos</td>
    <td>let nome = prompt('Qual é seu nome?')</td>
    <td>let cidadeOndeNasceu = prompt('Em que cidade você nasceu?')</td>
  </tr>
  <tr>
    <td>+prompt()</td>
    <td>Essa função serve para quando queremos perguntar algo para um usuário e a resposta dessa pergunta é um número. Ela continua sendo a mesma função `prompt()` mas adicionamos o modificador `+` no começo da função</td>
    <td>let idade = +prompt('Quantos anos você tem?')</td>
    <td>let anoDoNascimento = +prompt('Em que ano você nasceu?')</td>
  </tr>
</table


#### Símbolos
<table>
  <tr>
    <td>Símbolo</td>
    <td>Descrição</td>
    <td>Exemplo</td>
  </tr>
  <tr>
    <td> // </td>
    <td>Usado quando queremos escrver um comentário, tudo que vem depois do // o JS interpreta como não sendo código</td>
    <td>let fruta = 'banana' // Aqui temos uma variável fruta recebendo o valor 'banana'</td>
  </tr>
  <tr>
    <td> = </td>
    <td>Usado para atribuir um valor numa váriavel</td>
    <td>let fruta = 'banana'</td>
  </tr>
  <tr>
    <td> '' </td>
    <td>Usado para determinar o começo e o fim de uma frase</td>
    <td>prompt('Oi, qual é o seu nome?')</td>
  </tr>
  <tr>
    <td> "" </td>
    <td>Usado também para determinar o começo e fim de uma frase</td>
    <td>prompt("Oi, qual é o seu nome?")</td>
  </tr>
  <tr>
    <td> () </td>
    <td>Usado para determinar o começo e o fim da lista de argumentos de uma função</td>
    <td>typeof(fruta)</td>
  </tr>
  <tr>
    <td> {} </td>
    <td>Usado para determinar o começo e o fim de um bloco de execução</td>
    <td>if(2 > 1) { alert('2 é maior que um') }</td>
  </tr>
</table>


#### Símbolos para comparações
<table>
  <tr>
    <td>Símbolo</td>
    <td>Descrição</td>
    <td>Exemplo</td>
  </tr>
  <tr>
    <td> === </td>
    <td>Usado para quando queremos saber se duas coisas são iguais</td>
    <td>'banana' === 'maçã' // false</td>
  </tr>
  <tr>
    <td> !== </td>
    <td>Usado para quando queremos saber se duas coisas são diferentes</td>
    <td>'banana' !== 'maçã' // true </td>
  </tr>
  <tr>
    <td> < </td>
    <td>Usado para quando queremos saber se o primeiro valor é menor que o segundo</td>
    <td> 2 < 4 // true</td>
  </tr>
  <tr>
    <td> > </td>
    <td>Usado para quando queremos saber se o primeiro valor é maior que o segundo</td>
    <td> 2 > 4 // false</td>
  </tr>
  <tr>
    <td> <= </td>
    <td>Usado para quando queremos saber se o primeiro valor é menor ou igual que o segundo</td>
    <td>2 <= 2 // true</td>
  </tr>
  <tr>
    <td> >= </td>
    <td>Usado para quando queremos saber se o primeiro valor é maior ou igual que o segundo</td>
    <td> 2 >= 2 // true</td>
  </tr>
</table>


#### Símbolos lógicos
<table>
  <tr>
    <td>Símbolo</td>
    <td>Descrição</td>
    <td>Exemplo 1</td>
    <td>Exemplo 2</td>
  </tr>
  <tr>
    <td> && </td>
    <td>Usado para quando queremos saber se as duas operações ou variáveis são verdadeiras</td>
    <td>true && true // true</td>
    <td>true && (1 < 0) // false</td>
  </tr>
  <tr>
    <td> || </td>
    <td>Usado para quando queremos saber se uma das as duas operações ou variáveis é verdadeira</td>
    <td>true || false // true</td>
    <td>(5 > 4) || false // true</td>
  </tr>
</table>


## Váriaveis e tipos
(number, string, booleano)


## Apresentar exercicio 
(aquele de 00 a 05)