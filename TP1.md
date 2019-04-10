# Trabalho Prático 1

O trabalho prático 1 (TP1) consiste na implementação do algoritmo VCube no ambiente de simulação SMPL (Simulation Programming Language) e demonstrações de execução.

## VCube
O algoritmo VCube, proposto em [1], é um algoritmo de diagnóstico distribuído para nodos de redes virtualmente interconectados. Em sistemas de diagnóstico distribuído, além de realizar testes em outros nodos, os nodos obtém informações de estado através de outros nodos. A síndrome, ou seja, o conjunto de todos os testes, permite ao nodo diagnosticar o sistema.

No VCube cada nodo mantém um vetor denominado timestamp que armazena os estados de todos os nodos do sistema. Ao descobrir uma alteração de estado, o nodo que realiza o teste incrementa o valor correspondente a este nodo em seu vetor timestamp. Por se tratar de um algoritmo distribuído, o nodo testador também obtém informações de um nodo a partir de diversos outros nodos. Ao testar um nodo sem falha o testador obtém todas as novidades. Na prática, compara seu vetor timestamp com o vetor timestamp do nodo testado, se alguma das entradas do nodo testado é maior que a entrada correspondente em seu vetor timestamp, ele a troca.

O VCube utiliza uma estratégia de testes que emprega a organização dos nodos do sistema em tamanhos progressivos de clusters. Isto faz com que um nodo seja testado por um único nodo de cada cluster. Além disto, é garantido que o número de testes executados é logarítmico em seu pior caso.

O algoritmo VCube, retirado de [1], é apresentado a seguir.

![Algoritmo VCube retirado de [1].](https://github.com/fabioengel/sisdis/blob/master/TP%200/vcube.png)

## Execução
A seguir são demonstradas algumas execuções do algoritmo VCube em diferentes situação. Para todas as situações assume-me que:
1. Todos os nodos são iniciados sem falhas;
2. Utiliza-se o número de 8 nodos a fim de tornar o registro (log) facilmente legível. Um número maior (base 2) pode ser utilizado, entretanto, a quantidade de informações exibidas pelo log pode atrapalhar a análise.

### Latência
Nesta execução busca-se verificar a latência do algoritmo VCube. A Latência indica o número de rodadas de testes necessárias para que todos os nodos sem-falha tenham informação sobre um evento que ocorreu no sistema.

# Referências
[1] E. P. Duarte, L. C. E. Bona and V. K. Ruoso, "VCube: A Provably Scalable Distributed Diagnosis Algorithm," 2014 5th Workshop on Latest Advances in Scalable Algorithms for Large-Scale Systems, New Orleans, LA, 2014, pp. 17-22. doi: 10.1109/ScalA.2014.14.

[2] E. P. Duarte and T. Nanya, "A hierarchical adaptive distributed system-level diagnosis algorithm," in IEEE Transactions on Computers, vol. 47, no. 1, pp. 34-45, Jan. 1998. doi: 10.1109/12.656078.