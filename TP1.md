# Trabalho Prático 1

O trabalho prático 1 (TP1) consiste na implementação do algoritmo VCube no ambiente de simulação SMPL (Simulation Programming Language) e demonstrações de execução.

## VCube
O algoritmo VCube, proposto em [1], é um algoritmo de diagnóstico distribuído para nodos de redes virtualmente interconectados. Em sistemas de diagnóstico distribuído, além de realizar testes em outros nodos, os nodos obtém informações de estado através de outros nodos. A síndrome, ou seja, o conjunto de todos os testes, permite ao nodo diagnosticar o sistema.

No VCube cada nodo mantém um vetor denominado timestamp que armazena os estados de todos os nodos do sistema. Ao descobrir uma alteração de estado, o nodo que realiza o teste incrementa o valor correspondente a este nodo em seu vetor timestamp. Por se tratar de um algoritmo distribuído, o nodo testador também obtém informações de um nodo a partir de diversos outros nodos. Ao testar um nodo sem falha o testador obtém todas as novidades. Na prática, compara seu vetor timestamp com o vetor timestamp do nodo testado, se alguma das entradas do nodo testado é maior que a entrada correspondente em seu vetor timestamp, ele a substitui pela de maior valor.

O VCube utiliza uma estratégia de testes que emprega a organização dos nodos do sistema em tamanhos progressivos de clusters. Isto faz com que um nodo seja testado por um único nodo de cada cluster. Além disto, é garantido que o número de testes executados é logarítmico em seu pior caso.

O algoritmo VCube executado pelo i-ésimo nodo, retirado de [1], é apresentado a seguir.

![Algoritmo VCube retirado de [1].](https://github.com/fabioengel/sisdis/blob/master/TP%200/vcube.png)

## Implementação
A implementação teve como base o TP0, mantendo a estrutura fornecida pelo programa "tempo.c". Uma nova função denominada "executeTest" foi construída em consonância ao Algoritmo 1, descrito em [1]. No intervalo de testes cada nodo livre de falha utiliza esta função. A função "executeTest" por sua vez, executa a função "whoIShouldTest".

### whoIShouldTest
Seja i o nodo testador, a função "whoIShouldTest" utiliza o seguinte principio: Antes de executar o teste no nodo j ∈ C<sub>i,s</sub>, ele checa se é o primeiro nodo livre de falha em C<sub>j,s</sub>. Caso seja, j deve ser testado pelo nodo i. Os nodos a serem testados são então retornados para função "executeTest" que por sua vez os executa.

Para melhor compreender a função "whoIShouldTest" considere o exemplo a seguir. Neste exemplo utilizam-se 8 nodos. Em um dado momento, o nodo 2  possui o token e deve realizar seus testes, portanto, temos i = 2. Seu vetor de estados correspondente apresenta-se da seguinte forma: ``[0 0 0 1 0 1 0 0]``. Seu vetor indica que os nodos 3 e 5 estão falhos (valores ímpares indicam nodos falhos) e os demais livres de falhas (valores pares indicam nodos livres de falhas). Para cada valor de s, tal que s = 1, ..., Log n (neste exemplo s = 1, 2 e 3), calcula-se a função C<sub>i,s</sub>. Os resultados desta função são apresentados pela tabela abaixo.

<table>
  <tr>
    <th>s</th>
    <th>C<sub>0,s</sub></th>
    <th>C<sub>1,s</sub></th>
    <th>C<sub>2,s</sub></th>
    <th>C<sub>3,s</sub></th>
    <th>C<sub>4,s</sub></th>
    <th>C<sub>5,s</sub></th>
    <th>C<sub>6,s</sub></th>
    <th>C<sub>7,s</sub></th>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>3</td>
    <td>2</td>
    <td>5</td>
    <td>4</td>
    <td>7</td>
    <td>6</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2,3</td>
    <td>3,2</td>
    <td>0,1</td>
    <td>1,0</td>
    <td>6,7</td>
    <td>7,6</td>
    <td>4,5</td>
    <td>5,4</td>
  </tr>
  <tr>
    <td>3</td>
    <td>4,5,6,7</td>
    <td>5,4,7,6</td>
    <td>6,7,4,5</td>
    <td>7,6,5,4</td>
    <td>0,1,2,3</td>
    <td>1,0,3,2</td>
    <td>2,3,0,1</td>
    <td>3,2,1,0</td>
  </tr>
</table>

O valor (ou valores) obtido(s) por esta função é (são) representado(s) pela variável j. Assim, para cada j obtido calcula-se a função C<sub>j,s</sub> (também utilizando a tabela vista anteriormente). Verifica-se então, se o nodo i corresponde ao primeiro nodo sem falha obtido por meio da função  C<sub>j,s</sub>. Se esta condição for satisfeita, o nodo i deverá testar o nodo j. Veja como ocorre na situação descrita no exemplo corrente:

Para s = 1:
* C<sub>i,s</sub> <span>&#8594;</span> C<sub>2,1</sub> <span>&#8594;</span> j = {3} <span>&#8594;</span> C<sub>j,s</sub> <span>&#8594;</span> C<sub>3,1</sub> = [2]. <span>&#10004;</span>

Para s = 2:
* C<sub>i,s</sub> <span>&#8594;</span> C<sub>2,2</sub>  <span>&#8594;</span> j = {0,1}  <span>&#8594;</span>  C<sub>j,s</sub> <span>&#8594;</span> C<sub>0,2</sub> = [2,<s>3</s>]. <span>&#10004;</span>

<span>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</span>
C<sub>j,s</sub> <span>&#8594;</span> C<sub>1,2</sub> = [<s>3</s>,2] <span>&#10004;</span>

Para s = 3:
* C<sub>i,s</sub> <span>&#8594;</span> C<sub>2,3</sub>  <span>&#8594;</span> j = {6,7,4,5}  <span>&#8594;</span>  C<sub>j,s</sub> <span>&#8594;</span> C<sub>6,3</sub> = [2,<s>3</s>,0,1]. <span>&#10004;</span>

<span>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;</span>
C<sub>j,s</sub> <span>&#8594;</span> C<sub>7,3</sub> = [<s>3</s>,2,1,0]. <span>&#10004;</span>

<span>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;</span>
C<sub>j,s</sub> <span>&#8594;</span> C<sub>4,3</sub> = [0,1,2,<s>3</s>]. 

<span>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;</span>
C<sub>j,s</sub> <span>&#8594;</span> C<sub>5,3</sub> = [1,0,<s>3</s>,2].

As situações nas quais o nodo i é o primeiro nodo livre de erros e consequentemente deve testar o nodo j estão indicadas com o símbolo <span>&#10004;</span>. Deste modo, verifica-se que o nodo 2 deve testar os seguintes nodos: 3, 0, 1, 6 e 7. A fim de comprovar esta situação foi gerado um log com o cenário descrito. Ele pode ser visualizado por meio deste link: [exemplo](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/exemplo.html). Observe que a situação ocorre a partir do teste de número 165. 

### Log

As demais funções criadas possuem como objetivo produzir um log de fácil leitura. O log possui a seguinte estrutura:
* Time: indica o tempo em que a ação ocorre.
* Test number: cada teste possui um número identificador. Na ocorrência de um teste, o número identificador é exeibido.
* Test/Event: exibe a ação ocorrida, podendo ser a realização de um teste ou ocorrência de um evento (falha/recuperação).
* Node status: exibe o vetor de status de acordo com o nodo indicado.
* Observation: exibe informações adicionais, como por exemplo, a primeira vez que um nodo observa a ocorrência de um evento ou quando um evento é completamente diagnosticado.

O log distingue as rodadas de testes e após observar que o diagnóstico de um evento foi realizado, exibe um relatório indicando o evento ocorrido, quantidade de rodadas e testes necessários para seu diagnóstico por todos nodos do sistema. 

### Utilização

Para utilizar o código deste trabalho, baixe os arquivos de [TP 1](https://github.com/fabioengel/sisdis/tree/master/TP1/src). O código fonte do arquivo principal pode ser visualizado por meio deste link: [tp1_sisdis.c](https://github.com/fabioengel/sisdis/blob/master/TP1/src/tp1_sisdis.c)

Para executar o código utilize: 

``make -f makefile``

``./tp1_sisdis <número_de_nodos>``

Os logs neste trabalho são apresentados no formato html. Para sua geração foi utilizada a ferramenta [aha](http://manpages.ubuntu.com/manpages/bionic/man1/aha.1.html). Após compilar o código utilize o seguinte comando para seu uso: 

``./tp1_sisdis <numero_de_nodos> | aha > arquivo.html``.


## Execuções
A seguir são demonstradas algumas execuções do algoritmo VCube em diferentes situações. Para todas as situações assume-me que:
1. Todos os nodos são iniciados sem falhas;
2. Um evento só ocorre depois do evento anterior ser diagnosticado;

Execuções:
1. [Log de exemplo 1](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test01.html) - Neste exemplo são utilizados 4 nodos. Ocorrem 2 eventos em momentos distintos, a falha e recuperação do nodo 2. Independente do nodo ou evento que ocorre, o algoritmo VCube garante a existência de no máximo N Log<sub>2</sub>N testes por rodada, onde N representa a quantidade de nodos. A seguir são apresentadas 4 execuções diferentes, nas quais após iniciarem sem falha, os nodos de 0 a 3 sofrem falhas: [falha nodo 0](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test01.0.html), [falha nodo 1](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test01.1.html), [falha nodo 2](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test01.2.html) e [falha nodo 3](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test01.3.html). Note que a quantidade de testes por rodada não ultrapassa este limite.

2. [Log de exemplo 2](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test02.html) - Neste exemplo são considerados 8 nodos. Os nodos 4 e 7 falham em momentos distintos e recuperam-se também em momentos distintos. O algoritmo VCube permite que um nodo obtenha informações sobre um nodo a partir de diversos outros nodos. Veja, por exemplo, este log. O nodo 4 falha no tempo igual a 31. Na rodada de testes seguinte, o nodo 0 é o primeiro a observar este evento (teste número 75). O nodo 1 adquire conhecimento deste evento a partir do teste realizado sobre o nodo 0 (teste número 76). Desta mesma forma os demais nodos vão obtendo informação sobre este evento, seja diretamente (consultando nodo 4) ou indiretamente como exemplificado.

3. [Log de exemplo 3](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test03.html) - Este exemplo ilustra a situação de pior caso do algoritmo Hi-ADSD [2]. A situação implica na existência de um cluster de tamanho N/2 com todos os nodos falhos simultaneamente. Isto faz com que a quantidade de testes alcance N<sup>2</sup>/4. O VCube apresentou uma significativa melhoria em relação Hi-ADSD, garantindo que a quantidade de testes executados mantenha-se na ordem logarítmica mesmo no pior caso. Veja através deste log, este exemplo corresponde a situação descrita, na qual em determinado momento os nodos 0, 1, 2 e 3 estão falhos em um sistema com 8 nodos, consistindo na existência de um cluster de tamanho N/2 com todos os nodos falhos simultaneamente. Mesmo diante desta situação o VCube executa ao máximo 24 testes (N Log<sub>2</sub>N). Neste exemplo verifica-se também que um evento é diagnosticado com latência de no máximo Log<sub>2</sub>N. A Latência indica o número de rodadas de testes necessárias para que todos os nodos sem-falha tenham informação sobre um evento que ocorreu no sistema. Para um sistema com 8 nodos, a latência máxima é igual a 3. Veja que este limite é respeitado.

4. [Log de exemplo 4](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP1/tests/tp1_test04.html). Este exemplo consiste na utilização de 16 nodos e ocorrência de 4 eventos. Mesmo a quantidade de nodos aumentando exponencialmente o algoritmo mantém sua propriedade logaritmítica. Veja que na ocorrência dos eventos descritos no log, a maior latência obtida é igual a 4 (Log<sub>2</sub>16 = 4).


# Referências
[1] E. P. Duarte, L. C. E. Bona and V. K. Ruoso, "VCube: A Provably Scalable Distributed Diagnosis Algorithm," 2014 5th Workshop on Latest Advances in Scalable Algorithms for Large-Scale Systems, New Orleans, LA, 2014, pp. 17-22. doi: 10.1109/ScalA.2014.14.

[2] E. P. Duarte and T. Nanya, "A hierarchical adaptive distributed system-level diagnosis algorithm," in IEEE Transactions on Computers, vol. 47, no. 1, pp. 34-45, Jan. 1998. doi: 10.1109/12.656078.