### 0) A função `typeof` nos retorna o tipo de uma variável. Se chamarmos essa função para as seguintes variáveis em `alert`. Qual resultado teremos? Dica, será um de três possíveis resultados: `string`, `number` ou `boolean`

```
let variavelUm = 'valor um'
let variavelDois = "valor dois"
let variavelTres = 'A'
let umNumero = 1
let outroNumero = 2
let umBooleano = true

let eAgora = 'olá'
let eIssoAqui = 13
let eEssaParada = false
```

A)(<code>string</code>) `alert(typeof(variavelUm))`<br/>
B)(<code>string</code>) `alert(typeof(variavelDois))`<br/>
C)(<code>string</code>) `alert(typeof(variavelTres))`<br/>
D)(<code>number</code>) `alert(typeof(umNumero))`<br/>
E)(<code>number</code>) `alert(typeof(outroNumero))`<br/>
F)(<code>boolean</code>) `alert(typeof(umBooleano))`<br/>
G)(<code>string</code>) `alert(typeof(eAgora))`<br/>
H)(<code>number</code>) `alert(typeof(eIssoAqui))`<br/>
I)(<code>boolean</code>) `alert(typeof(eEssaParada))`<br/>
<br/>

### 1) Considere o seguinte bloco de código com variáveis e responda, o retorno das comparações vai retornar qual booleano no alert? `true` ou `false`?

```
let variavelUm = 'valor um';
let variavelDois = 'valor dois';
let umNumero = 1;
let outroNumero = 2;
```

A)(<code>false</code>) `alert(variavelUm === variavelDois)`<br/>
B)(<code>true</code>) `alert(variavelUm !== variavelDois)`<br/>
C)(<code>false</code>) `alert(umNumero === outroNumero)`<br/>
D)(<code>true</code>) `alert(umNumero !== outroNumero)`<br/>
E)(<code>false</code>) `alert(variavelUm > variavelDois)`<br/>
F)(<code>true</code>) `alert(variavelUm < variavelDois)`<br/>
G)(<code>false</code>) `alert(umNumero > outroNumero)`<br/>
H)(<code>true</code>) `alert(umNumero < outroNumero)`<br/>
I)(<code>false</code>) `alert(umNumero >= outroNumero)`<br/>
J)(<code>true</code>) `alert(umNumero >= umNumero)`<br/>

Agora considere também essas variáveis:

```
let variavelTres = 'valor dois';
```

K)(<code>true</code>) `alert(variavelTres === variavelDois)`<br/>
L)(<code>false</code>) `alert(variavelTres !== variavelDois)`<br/>
<br/>

### 2) Agora considere essas operações lógicas, o retorno das comparações vai retornar qual booleano no alert? `true` ou `false`?

A)(<code>false</code>) `alert(false && false)`<br/>
B)(<code>false</code>) `alert(true && false)`<br/>
C)(<code>false</code>) `alert(false && true)`<br/>
D)(<code>true</code>) `alert(true && true)`<br/>

E)(<code>false</code>) `alert(false || false)`<br/>
F)(<code>true</code>) `alert(true || false)`<br/>
G)(<code>true</code>) `alert(false || true)`<br/>
H)(<code>true</code>) `alert(true || true)`<br/>
<br/>

3) Agora o bixo pega. Considere essas variáveis e o resultado da comparação. O retorno das comparações finais vai retornar qual booleano no alert? `true` ou `false`? Use o console para ajudar ;-)

```
let variavelUm = 'valor um';
let variavelDois = 'valor dois';
let umNumero = 1;
let outroNumero = 2;

let variavelTres = 'valor dois';
let umNumeroOutraVariavel = 1;

let comparacaoUm = (variavelUm === variavelDois) // false
let comparacaoDois = (variavelUm !== variavelDois) // true
let comparacaoTres = (umNumero > outroNumero) // false
let comparacaoQuatro = (umNumero >= outroNumero) // false
let comparacaoCinco = (variavelDois === variavelTres) // true
let comparacaoSeis = (umNumero === umNumeroOutraVariavel) // true
```

A)(<code>false</code>) `alert(comparacaoUm && comparacaoDois)`<br/>
B)(<code>false</code>) `alert(comparacaoTres || comparacaoQuatro)`<br/>
C)(<code>true</code>) `alert(comparacaoCinco && comparacaoSeis)`<br/>
<br/>
