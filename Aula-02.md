## Aula 02

### O que é lógica?
Vamos nos debruçar sobre o exercício da última aula? Por exemplo, Imagine essas instruções para 'fazer café':

1. Pegue a chaleira para esquentar a água
2. Depois passe a água quente no coador depois de ter posto o café
3. Faça isso até acabar a água
4. Adoce se quiser.

Essas instruções estão bem resumidas e simplificadas. E estão CERTAS! Porém, será que um computador entenderia?

A primeira coisa que o computador faria seria dizer: `ERRO! Chaleira não encontrada`. Será que devemos dizer pro computador onde a chaleira está? Que tal adicionar alguns passos?

1. Ir para a cozinha
2. Ir até o armário
3. Abrir o armário
4. Pegue a chaleira para esquentar a água

Agora o computador daria erro no passo 4. Ele diria: `ERRO! água não encontrada`. Será que o computador foi até a pia, depois de pegar a chaleira? Vamos ajudá-lo:

4. Pegar a chaleira
5. Ir até a pia
6. Ligar a torneira
7. Colocar a chaleira embaixo da torneira
8. Encher até a quantidade desejada
9. Desligar a torneira
10. Esquentar a água

`ERRO! Impossível esquentar a água`. Novamente, será que o computador sabe que ele deve ir até o fogão? Vamos adicionar esses passos:

9. Desligar a torneira
10. Ir até o fogão
11. Colocar a chaleira na boca do fogão
12. Girar a válvula do gás
13. Apertar o botão para acender o fogão

Perceba que o computador não sabe muitas coisas óbvias! Ele é meio burro hahaha. Temos que ensinar tudo pra ele. E sim, um computador sozinho não consegue por conta própria desvendar tudo que ele precisa fazer para realizar uma tarefa. Por isso precisamos de programadores para ensiná-lo tudo que pode acontecer e os passos que ele deve tomar nas mais diferentes situações. Vamos ver de maneira completa como ficaria essa tarefa num jeito que o computador entenderia melhor:

COMEÇO
1. Ir para a cozinha
2. Ir até o armário
3. Abrir o armário
4. Pegar a chaleira
5. Ir até a pia
6. Ligar a torneira
7. Colocar o bule embaixo da torneira
8. Encher até a quantidade desejada
9. Desligar a torneira
10. Ir até o fogão
11. Colocar a chaleira na boca do fogão
12. Girar a válvula do gás
13. Apertar o botão para acender o fogão
14. Ir até o armário
15. Abrir o armário
16. Pegar o coador
17. Vai até a prateleira
18. Pegar o pote de café
19. Pegar o medidor de café
20. Colocar 3 medidas de pó de café no coador
21. Fechar o pote de café
22. Vai até a pia
23. Colocar o coador em cima da pia
24. Vai até o armário
25. Abrir o armário
26. Pegar uma chaleira para coar o café
27. Vai até o fogão
28. Verifica se a água ferveu e espera caso ainda não tenha fervido
29. Vai até a prateleira
30. Pegar o pote de açúcar
31. Vai até o fogão
32. Abrir a gaveta do lado do fogão
33. Pegar uma colher
34. Verifica se a água está fervendo
35. Abrir o pote de açúcar
36. Pegar 1 colher para 4 medidas de açúcar
37. Colocar o açúcar na água fervendo
38. Esperar a água borbulhar
39. Desligar o fogão
40. Pegar o bule em cima do fogão
41. Ir até a pia
42. Despejar a água do bule dentro do coador com o pó de café
43. Esperar o café terminar de coar
FIM

Ufa! 4 passos viraram 43! E isso é uma versão simplificada. Se pergunte por exemplo: e se no passo 4 a chaleira não está no armário? Se ela está suja, por exemplo? O que o computador ia fazer? Provavelmente ele diria `Erro! Cafeteira não está no armário.` Teríamos então que ensinar o computador a lavar louça e imagine mais quantos passos isso poderia significar!

De qualquer forma, o que tudo isso tem a ver com programação? Que basicamente precisamos falar a língua do computador, que é uma língua lógica. Ou seja, a sequencia de passos deve fazer sentido, esses passos devem ser bem pequenos e ordenados para que o computador não se perca. E no fim do dia, percebemos que nós humanos sabemos todos esses passos. Mas eles estão num nível tão automatizado para nós, que nós nem pensamos no que estamos fazendo. Para ensinar o computador a fazer algo que os humanos fazem, nós precisamos trazer todos esses passos a tona. Devemos refltir extamente em tudo que estamos fazendo nos minimos detalhes, devemos pensar como o computador, de uma maneira lógica.

### O que é a internet?
![](https://user-images.githubusercontent.com/21227797/145714686-cf5f3364-473d-4586-bb0a-4f07f991a15b.jpeg)

![](https://user-images.githubusercontent.com/21227797/145714683-b1c8ce64-3264-4f47-9802-fa855a49de21.jpeg)

Vimos então que a internet nada mais é do que um computador pedindo coisas (o 'cliente'), e um computador respondendo esses pedidos (o 'servidor'). No caso o cliente geralmente é o nosso computador, e o servidor é um computador mais poderoso em algum lugar do planeta. E, quando pedimos para esse servidor a página do google, o que ele manda de volta é a própria página, mas numa linguagem que nosso computador entende. Nesse caso a linguagem é o HTML, Hyper Text Markup Language, que em português significa basicamente um jeito de modificar textos para que um computador saiba como mostrar esses textos pra gente na tela. Vamos ver por dentro como isso funciona?

### Extra: Vamos ver um site por dentro?
Nessa aula o Felipe mostrou como um site é um por dentro. No lado esquerdo é o código HTML, e no lado direito é como mostra pra gente esse código depois que ele entende como as coisas devem ficar. Por exemplo: qual posição deve ficar um texto? Onde vai a imagem? Qual tamanho da imagem, qual tamanho da letra do texto? Tem algum botão que dá de clicar? Pra onde vai quando alguém clica? Tudo isso está nesse código HTML no lado esquerdo. E o resultado no lado direito! <br \>

![](https://user-images.githubusercontent.com/21227797/145714677-135bc7b5-c1b8-409d-b61b-d96fc73e16a3.jpeg)

1. `<img>` é usada para imagens, dentro de src fica o caminho da imagem que vai ser exibida
2. `<h1>` títulos de nível 1
3. `<h2>` títulos de nível 2
4. `<p>` usado para parágrafos, textos
5. `<a>` usado principalmente para navegação nas páginas da internet, no exemplo da aula, navegamos para a página do instagram do núcleo ao clicar no botão

Achou complicado? Não se preocupe! Vamos ver todos esses códigos esquisitos juntos um a um, mas, se você quiser você pode já a começar a brincar com HTML. Acesse esse [site](https://stackblitz.com/edit/web-platform-8tm74g?file=index.html)
No lado direito vão aparecer as alterações em tempo real, então você pode tentar alterar os textos, imagens e links da página a vontade. Tente fazer alguma alteração e mandem um print pra gente no grupo do whats!


### Vamos criar uma conta no Google?
A fernanda fez um video de 5 minutinhos ensinando a fazer uma conta no Google! Bem importante você fazer essa conta, vamos usar ela para nosso curso e futurament você vai poder usar para outras coisas que envolvem o trabalho com programação.

Temos um vídeo explicando mas ele ficou meio grandinho, então tem que acessar ele no grupo do whats! Se não achar nos procure.