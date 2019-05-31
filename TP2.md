# Trabalho Prático 2

O trabalho prático 2 (TP2) consiste na implementação do algoritmo de best-effort broadcast sobre o VCube no ambiente de simulação SMPL.

## Best-effort broadcast
Abstrações de comunicação por broadcast são utilizadas para disseminação de informação entre um conjunto de processos. Os tipos destas abstrações diferem-se de acordo com o nível de confiabilidade da disseminação da informação. Este trabalho possui como particular interesse, a abstração best-effort broadcast. A best-effort broadcast garante que todo processo correto entregue (_deliver_) o mesmo conjunto de mensagem se o emissor estiver correto.

O custo em garantir a confiabilidade é apenas do processo emissor. Os processos restantes não precisam se preocupar em garantir a confiabilidade das mensagens recebidas. Por outro lado, nenhum garantia é feita no caso do emissor falhar. 

A best-effort broadcas é caracterizada por três propriedades:
* Validity - Se p<sub>i</sub> e p<sub>j</sub> são processos corretos, então uma mensagem transmitida por broadcast por p<sub>i</sub> é entregue por p<sub>j</sub>.
* No duplication - Uma mensagem qualquer não é entregue mais de uma vez.
* No creation - Toda mensagem que é entregue foi efetivamente transmitida por broadcast. Em outras palavras, Não há mensagens espúrias.

## Implementação
O algoritmo de best-effort broadcast foi implementado sobre o TP2. Foram retiradas as exibições de informações referentes aos testes e mantido apenas informações sobre eventos e relatórios de eventos diagnosticados. A implementação seguiu a orientação fornecida pela professor da disciplina, reproduzida a seguir.

> No algoritmo qualquer nodo pode ser a origem do broadcast. A origem envia (no máximo) logN mensagens, uma para o primeiro nodo sem falha de cada cluster. Nas mensagens o transmissor informa ao receptor qual o índice do seu cluster ("s"). Os nodos que recebem a mensagem estando no cluster de índice s=1 são folhas e não tem que retransmitir. Por outro lado, um nodo em um cluster de índice s>1 transmite s-1 mensagens, para o primeiro nodo sem falha de seus clusters 1, 2,..., s-1.

### Log
O log da aplicação apresenta as seguintes informações:
* Quantidade de nodos, tempo de execução e intervalo de testes.
* Agendamento de eventos a serem realizados;
* Agendamento de envios em broadcast por parte dos nodos;
* Informação sobre a inicialização dos nodos;
* Informações sobre novos eventos;
* Relatório de diagnóstico sempre que um evento é diagnosticados por todos os nodos.
* Indicação de envio de broadcast.
* Exibição de envios. Para cada envio é descrito: emissor, receptor e mensagem.
* A mensagem possui o seguinte formato: "msg_" + <Id do nodo> + <Id da mensagem>.

### Utilização

Para utilizar o código deste trabalho, baixe os arquivos de [TP 2](https://github.com/fabioengel/sisdis/tree/master/TP2/src). O código fonte do arquivo principal pode ser visualizado por meio deste link: [tp2_sisdis.c](https://github.com/fabioengel/sisdis/blob/master/TP2/src/tp2_sisdis.c)

Para executar o código utilize: 

``make -f makefile``

``./tp2_sisdis <número_de_nodos>``

Os logs neste trabalho são apresentados no formato html. Para sua geração foi utilizada a ferramenta [aha](http://manpages.ubuntu.com/manpages/bionic/man1/aha.1.html). Após compilar o código utilize o seguinte comando para seu uso: 

``./tp2_sisdis <numero_de_nodos> | aha > arquivo.html``.


## Execuções
A seguir são demonstradas algumas execuções da implementação em diferentes situações. Para todas as situações assume-me que:
1. Envio de broadcast ocorre apenas após todos os eventos serem diagnosticados por todos os nodos do sistema.
2. Caso 1 seja violado, a aplicação exibirá um aviso.

Execuções:
1. [Log de exemplo 1:](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP2/tests/tp2_test01.html) Este é um exemplo básico, apresentando em sala de aula. Considera-se um sistema com 8 nodos, todos corretos. O nodo emissor, neste exemplo o nodo 00, envia a mensagem "msg_00_01" em broadcast. O emissor envia até Log N mensagens para o primeiro nodo sem falha de cada cluster. Junto a mensagem, é enviada o índice "s" que representa o cluster para o qual o nodo emissor está enviando. Veja:

* 00 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 01
* 00 <span>&#8594;</span> ("msg_00_01", s = 2) <span>&#8594;</span> 02
* 00 <span>&#8594;</span> ("msg_00_01", s = 3) <span>&#8594;</span> 04

O nodo do cluster s = 1 apenas recebe a mensagem e realiza a entrega. Os nodos do cluster s > 1 devem reenviar s - 1 mensagens para seus respectivos clusters. Deste modo, o nodo 01 apenas entrega a mensagem (_deliver_) e o nodos 2 e 4 encaminham a mensagem. 

* 00 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 01
* 00 <span>&#8594;</span> ("msg_00_01", s = 2) <span>&#8594;</span> 02 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 03
* 00 <span>&#8594;</span> ("msg_00_01", s = 3) <span>&#8594;</span> 04 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 05

<span>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;</span> <span>&#8594;</span> ("msg_00_01", s = 2) <span>&#8594;</span> 06 <span>&#8594;
 ("msg_00_01", s = 1) <span>&#8594;</span> 07

Observa-se que todos os nodos do sistema recebem a mensagem "msg_00_01" e podem realizar a entrega.

2. [Log de exemplo 2:](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP2/tests/tp2_test02.html) O segundo exemplo considera o mesmo cenário do exemplo anterior, porém, com o nodo 04 estando falho. Desta maneira, o nodo envia também no máximo Log N mensagens. Diferente do exemplo anterior, o nodo 05 recebe a mensagem ao invés do nodo 04 (falho). Isto é, o nodo 00 envia a mensagem para o primeiro nodo livre de falha do cluster. Veja:

* 00 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 01
* 00 <span>&#8594;</span> ("msg_00_01", s = 2) <span>&#8594;</span> 02
* 00 <span>&#8594;</span> ("msg_00_01", s = 5) <span>&#8594;</span> 05

Note que o nodo 05 não encaminha a mensagem para seu cluster s = 1, uma vez que, o nodo a receber a mensagem seria o nodo 04. O nodo encaminha apenas para seu cluster s = 2 (para o nodo 7). O nodo 7, por sua vez, encaminha a mensagem para seu cluster s = 1 (nodo 06).

* 00 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 01
* 00 <span>&#8594;</span> ("msg_00_01", s = 2) <span>&#8594;</span> 02 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 03
* 00 <span>&#8594;</span> ("msg_00_01", s = 3) <span>&#8594;</span> 05 <span>&#8594;</span> ("msg_00_01", s = 2) <span>&#8594;</span> 07 <span>&#8594; ("msg_00_01", s = 1) <span>&#8594;</span> 06

Veja que todos os nodos corretos recebem a mensagem e podem realizar a entrega (_deliver_).

3. [Log de exemplo 3:](http://htmlpreview.github.io/?https://github.com/fabioengel/sisdis/blob/master/TP2/tests/tp2_test03.html)O terceiro exemplo apenas apresenta um número maior de eventos e duas atividades de broadcast. Desta vez, o emissor é o nodo 05. Com todos nodos do sistema corretos, o envio ocorre assim como o exemplo 1. Após Todos os nodos do cluster que contém os nodos 00, 01, 02 e 03 falharem, ocorre um novo envio de broadcast pelo nodo 05. Tendo conhecimento dos nodos corretos, o nodo 05 limita-se a enviar para os nodos 04 e 07. A mensagem para o cluster s = 3, portanto, não é transmitida. Sendo assim, apenas o nodo 07 retransmite a mensagem para o nodo 06. Veja:
* 05 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 04
* 05 <span>&#8594;</span> ("msg_00_01", s = 2) <span>&#8594;</span> 07 <span>&#8594;</span> ("msg_00_01", s = 1) <span>&#8594;</span> 06

# Referências
Christian Cachin, Rachid Guerraoui, and Lus Rodrigues. 2011. Introduction to Reliable and Secure Distributed Programming (2nd ed.). Springer Publishing Company, Incorporated.
