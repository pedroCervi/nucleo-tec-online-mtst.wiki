## Introdução ao Javascript

#### Palavras chave e seus significados

Na programação as palavras que usamos para nos comunicar e nas aulas assumem significados mais específicos. Abaixo segue uma lista das palavras mais comuns que usamos no dia a dia das aulas e seus significados.

<table>
  <tr>
    <td>Palavra</td>
    <td>Significado</td>
  </tr>
  <tr>
    <td>Argumento</td>
    <td>É o que passamos dentro dos parentesis de funções, por exemplo, na chamada da função <code>alert('Olá, galera!')</code>, a string 'Olá galera' é o argumento.</td>
  </tr>
  <tr>
    <td>Chamada</td>
    <td>É o que dizemos quando queremos que o computador execute uma função ou uma variável. 'Chamar' significa basicamente escrever o código e esperar que o computador responda com alguma coisa. Por exemplo, se eu chamar a função <code>alert('Olá, galera!')</code>, eu espero que o computador me mostre uma caixinha no navegador com o texto 'Olá, galera!' dentro. Se eu tenho uma váriavel de nome <code>clima</code> com valor 'nublado', eu posso chamar essa variável e esperar que o computador retorne o texto 'nublado'.</td>
  </tr>
  <tr>
    <td>Função</td>
    <td>É uma interação entre o código e o computador onde ele recebe alguma coisa (os argumentos) e retorna um resultado. Esses argumentos e resultados podem ser qualquer coisa desde que o computador conheça a definição da função. Hoje usamos três funções somnte: <code>alert()</code>, <code>prompt()</code> e <code>typeof()</code>. Mas logo vamos conhecer muitas outras e até escrever as nossas pŕoprias funções!</td>
  </tr>
  <tr>
    <td>Inicialização</td>
    <td>É a palavra que usamos quando nos referimos ao processo de criação de uma nova variável. 'Criar' uma variável ou 'inicializar' uma variável significam basicamente a mesma coisa.</td>
  </tr>
  <tr>
    <td>Retorno</td>
    <td>É o que esperamos quando chamamos uma váriavel ou uma função. O computador deve nos 'retornar' algum valor, ou algum erro caso ele não conheça a operação que estamos fazendo.</td>
  </tr>
  <tr>
    <td>Tipo</td>
    <td>Variáveis no Javascript tem 'tipos'. Os tipos que estamos trabalhando são <code>boolean</code> (Booleano - verdadeiro ou falso), <code>number</code> (número) e <code>string</code> ('fio', ou texto). Dependendo do que queremos fazer temos que respeitar os tipos, por exemplo, não é possivel, somar um <code>number</code> e um <code>boolen</code>.</td>
  </tr>
  <tr>
    <td>Valor</td>
    <td>Valor é o que guardamos dentro de uma variável, Por exemplo na seguinte variável: <code>let textoDeSaudacao = 'Bem vindo ao meu site!'</code>. O texto 'Bem vindo ao meu site!' é o valor da variável <code>textoDeSaudacao</code>.</td>
  </tr>
  <tr>
    <td>Variável</td>
    <td>Uma variável é onde guardamos um valor, ou como fazemos para o computador lembrar de certas coisas para poer usar depois.</td>
  </tr>
</table>

#### Tipos

Pergunta o tipo de algo no Javascript é a mesma coisa que perguntar o que esse algo é. Por exemplo, se eu uiser saber o tipo do número 4, o javascript me dirá que ele é um <code>number</code>, um número. Se eu perguntar o tipo de um texto como 'oi eu sou um texto', ele me dirá que isso é uma <code>string</code> um 'fio'. Podemos usar a função <code>typeof()</code> para saber o tipo de qualquer coisa ('typeof', significa em inglês 'tipo do'). Basta passarmos dentro dos parentesis a coisa que gostaríamos de saber o tipo, por exemplo: <code>typeof(88)</code> vai retornar <code>number</number>, um número. Saber os tipos das coisas ajuda muito a escrevermos nossos programas.

<table>
  <tr>
    <td>number</td>
    <td>Um número qualquer. Lembre-se quando usamos aspas um número deixa de ser um número e vira uma string</td>
  </tr>
  <tr>
    <td>string</td>
    <td>Em inglês 'string' significa literalmente 'fio'. Para gente basta entender que string é uma palavra ou um conjunto de palavras formando um texto. Geralmente usamos aspas simples <code>''</code> para definir o começo e o fim de um texto, frase ou palavra. Mas podemos também usar <code>""</code>, aspas duplas</td>
  </tr>
  <tr>
    <td>boolean</td>
    <td>Boolean é uma referência ao inventor dessa tecnologia [George Boole](https://pt.wikipedia.org/wiki/George_Boole). Para gente basta saber por enquanto que um booleano sempre vai ser <code>true</code> (verdadeiro), ou <code>false</code> (falso). Na computação <code>true</code> e <code>false</code> são informações que usamos para definir a forma como vamos dar sequencia em programas, ou tomar decisões.</td>
  </tr>
</table>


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


## Slides da Aula


[Introdução a Lógica de Programação - Módulo 2 - Aula 4.pdf](https://github.com/pedroCervi/nucleo-tec-online-mtst/files/8549988/Introducao.a.Logica.de.Programacao.-.Modulo.2.-.Aula.4.pdf) <br/>
( aqui temos alguns gifz que não vão funcionar no pdf, então só ignore essa imagen travadas e se concentre no conteúdo dessa página ;-) )


## Exercícios

[exercicios mod2-aula4](https://github.com/pedroCervi/nucleo-tec-online-mtst/wiki/Exerc%C3%ADcios-Resolvidos-aula-4---m%C3%B3dulo-2)