### O que é programação?
`Programação é o processo de criação de um conjunto de instruções que dizem ao computador como realizar uma tarefa. Programação pode ser feita usando uma variedade de "idiomas" do computador, tais como SQL, Java, Python e C++.`

Em outras palavras programação é fazer com que o computador faça alguma coisa que queremos. E conseguimos isso 'falando' a língua do computador, ou seja, usando uma linguagem de programação.

### Onde tem programação?
Basicamente onde tem máquinas, deve existir programação. Por exemplo, se pergunte, um chuveiro tem programação? Que tal uma torradeira? E um carro? Tem programação? A resposta é que sim. Um chuveiro pode ter um ajuste de temperatura controlado por um programa, uma torradeira pode ter um jeito automático de ligar sozinha de manhã. Os carros hoje praticamente todos tem sistemas internos que vão desde a detecção de problemas (como no motor) ou medição dos níveis de água e combustível.

### Porque se meter em programação?
* **Emprego e salário:**
Hoje o mercado de trabalho para programadores está bem aquecido. Salários iniciais (de estágio vão de 1500 a 3000 reais). Salários para uem tem mais de 5 anos de experiência podem passar de 7000 reais.

* **Dia a dia:**
Muita gente usa programação para criar programas para si. Por exemplo, um programa para registrar as contas do dia, uma horta automatizada (como do MTST), entre outras muitas coisas.

* **Se divertir:**
Programar é basicamente resolver problemas. Se você gosta de quebra cabeças, palavras cruzadas e outros jogos que exigem raciocionio lógico, atenção e foco. Trabalhar com programação acaba se tornando uma atividade de lazer (mas nem sempre é claro rs).

* **Aprender:**
Trabalhar com programação significa aprender coisas novas todos os dias. Esse meio está mudando com frequencia o tempo todo. E uma pessoa programadora precisa estar atenta a essas mudanças. Então, quem gosta de novidades e testar coisas novas, vai gostar de programar

### Atividade para casa
Agora vamos fazer um exercício. Imagine que vamos ensinar alguém a fazer alguma coisa. E para isso vamos escrever num papel todos os passos para fazer essa coisa.

Por exemplo, para trocar uma lâmpada você deve fazer o seguinte:
1. Desligue o interruptor
2. Pegue um banco ou escada e posicione abaixo da lâmpada queimada
3. Suba no banco
4. Retire a lâmpada queimada
5. Desça do banco
6. ...
7. ...

Perceba que você pode detalhar ao máximo esses passos. Agora é sua vez. Escreva numa folha de papel todas as instruções que você acha necessário para fazer uma dessas tarefas (escolha uma delas):

* fazer um bolo de cenoura
* trocar um pneu
* fazer uma jarra de café

### Extra 'hack' do Google
Nessa aula o Gustavo mostrou como 'hackear' o site da google. Você não precisa tentar fazer isso agora (é relativamente avançado). Mas se você quiser, o que ele fez foi o seguinte:

#### Passo 1:
Em qualquer site no navegador de vocês, vocês podem clicar com o botão direito do mouse em algum lugar da página, vai abrir esse menu aí com várias opções, e vocês vão escolher a opção "Inspecionar". Veja na imagem abaixo:
![](https://user-images.githubusercontent.com/21227797/145713294-8670a986-e865-49e8-bc9f-e332f8ea7fa9.jpeg)

#### Passo 2:
Depois de clicar na opção "Inspecionar", vai abrir uma janelinha tipo essa aqui acoplada com o site, a minha abriu na lateral da página, mas pode ser que a sua abra em baixo, depende do navegador. Ela vai abrir nessa opção "Elementos", que é onde está toda a estrutura (HTML) da página. Vocês podem tentar brincar com essa parte também por conta própria e ver o que acontece, mas pro hack eu utilizei aquela outra aba ali em cima, chamada "Console". Veja na imagem abaixo:
![](https://user-images.githubusercontent.com/21227797/145713298-da83411e-8a0c-4c61-a745-a57a0d1fdd7b.jpeg)

#### Passo 3:
Copie todo o código abaixo e cole no console:

```javascript
function desaceleradorDeTempo(funcao, fator, quantidade)
{
    let funcaoInterna = function(tick, contador) {
        return function() {
            if (--tick >= 0) {
                setTimeout(funcaoInterna, ++contador * fator);
                funcao();
            }
        }
    }(quantidade, 0);

    setTimeout(funcaoInterna, fator);
};

function hackear() {
    let ocupando = document.createElement("p");
    ocupando.align = "center"; 
    ocupando.style.fontSize = "2rem";
    document.getElementsByClassName("L3eUgb")[0].style.filter = "blur(10px)";
    document.body.insertBefore(ocupando, document.getElementsByClassName("L3eUgb")[0]);
    let imagem = "https://upload.wikimedia.org/wikipedia/commons/7/7d/MTST-logo.png";
    let progresso = 0;
    const func = () => {
        ocupando.innerText = `"Ocupando" o Google...${progresso}%`;
        progresso++;
        if(progresso == 100) {
            ocupando.innerText = `"Ocupando" o Google...${progresso}%`;
            document.getElementsByClassName("lnXdpd")[0].srcset=imagem;
            setTimeout(() => { 
                document.body.removeChild(ocupando);
                document.getElementsByClassName("L3eUgb")[0].style.filter = "";
            }, 700);
        }
    }

    desaceleradorDeTempo(func, 4, 100);
}
```

Por enquanto o hack não vai começar porque nós só registramos esse código no console, e eu fiz ele de forma a você precisar rodar mais um comando antes de começar o hack

#### Passo 4:
Para começar o hack, digitem "hackear()" no console (sem as aspas) e apertem enter, e aí vocês devem ver o Google começando a ser ocupado
![](https://user-images.githubusercontent.com/21227797/145713460-545052bd-088f-4fb4-905a-1802af50d6f4.jpeg)

#### Materiais usados para esse 'hack'
* https://developer.mozilla.org/pt-BR/docs/Web/API/Document_Object_Model
* https://developer.mozilla.org/pt-BR/docs/Web/API/Document
* https://developer.mozilla.org/pt-BR/docs/Web/API/Node
* https://www.devmedia.com.br/trabalhando-com-dom-em-javascript/29039
* https://www.devmedia.com.br/javascript-dom-introducao-a-api/30161
