# Funcionamento do algoritmo

O programa tem uma classe chamada **Dupla**, que tem os atributos:

> name_1: nome do indivíduo 1  
name_2: nome do indivíduo 2  
name_1: pontos individuais do indivíduo 1  
name_2: pontos individuais do indivíduo 2  
points: numero de pontos atribuído à dupla  
lista_funcao: lista de posições sorteadas. 

A função do programa é ler uma tabela que contém os dados das rodas anteriores (inseridas manualmente por meio de um editor de texto), então mostrar a classificação de todas as duplas / pontuação total de cada indivíduo e por fim sugerir grupos de debate para a próxima rodada.

## Primeira rodada

Na primeira rodada, o sorteio das duplas é aleatório.

## A partir da segunda rodada

Na segunda rodada, o sorteio das duplas é baseado na pontuação. As duplas são ordenadas e grupos são formados com duplas de pontuação semelhante. Então, a função de cada dupla é escolhida.

A função de cada dupla é escolhida de forma a minimizar o número de funções repetidas. Por exemplo, se uma dupla foi whip na primeira rodada, queremos evitar que ela seja whip na segunda rodada.

O algoritmo para evitar tais repetições é o seguinte:

1. Após a escolha do grupo de 4 duplas, fazer a seguinte matriz:

Cada linha corresponde a uma dupla, cada coluna corresponde ao número de vezes em que a dupla falou na i-ésima posição, sendo

* 1-ésimo = número de vezes como primeira defesa
* 2-ésimo = número de vezes como primeira oposição
* 3-ésimo = número de vezes como segunda defesa
* 4-ésimo = número de vezes como whip

Por exemplo, suponha um grupo com as duplas (A,B), (C,D), (E,F), (G,H), sendo que (A,B) foi whip na primeira rodada, (C,D) foi whip na primeira rodada, (E,F) foi primeira defesa e (GH) foi primeira oposição. 

**Atenção** Note que as duplas não necessariamente debateram juntas na rodada anterior, por isso, algumas podem ter debatido na mesma função anteriormente.

Neste caso, a matriz que nós vamos construir é:

dupla|1a defesa|1a oposição| 2a defesa |whip
-----|---------|-----------|-----------|-------
AB| 0| 0| 0 | 1
CD| 0|0|0|1
EF|1|0|0|0
GH|0|1|0|0

2.Em seguida, criamos a matriz média, ou seja, a matriz da média de vezes em que cada dupla deveria ter debatido num cenário ideal. Esta matriz é uma matriz em que cada entrada é igual a 1/4 * N o número de rodadas. No exemplo, tivemos apenas uma rodada, então esta matriz é:

dupla|1a defesa|1a oposição| 2a defesa |whip
-----|---------|-----------|-----------|-------
AB| 1/4| 1/4| 1/4 | 1/4
CD| 1/4|1/4|1/4|1/4
EF|1/4|1/4|1/4|1/4
GH|1/4|1/4|1/4|1/4

**Atenção** Note que a matriz pode conter valores fracionários, este valores não devem ser arredondados.

3. Agora, nós criamos matrizes iguais ao passo 1 representando todas as combinações possíveis de funções para as duplas (incluindo as que repetem funções já exercidas). Como há 4 duplas e 4 funções, criamos 4\*3\*2\*1 = 24 combinações.

Essas matrizes representam todas as possíveis combinações para a próxima rodada. Mas nós queremos a combinação que faça com que a matriz do passo 1 seja o mais parecida possível com a matriz do passo 2. Como fazer isso? Neste caso, testamos todas as matrizes.

Para fazer isso, para cada uma das combinações somamos a matriz com a matriz do passo 1 e vemos quão diferente ela é da matriz do passo 2.

Como comparar duas matrizes? Existem diferentes formas. Neste algoritmo, utilizamos o método dos mínimos quadrados. Este método consiste em subtrair as duas matrizes, elevar cada componente ao quadrado e somar todos os componentes. Com isso, obtemos um valor. Quanto mais alto este valor, mais diferentes as matrizes, ou seja, maior o número de repetição de funções.

Após medir todas as combinações, escolhemos aquela com o menor valor.

Porém, podem existir possibilidades de combinação que são igualmente favoráveis, neste caso, uma combinação entre as mais favoráveis é sorteada.

## Conclusão

Este algoritmo garante que sempre escolhemos uma combinação de papéis que minimiza o número de repetições de funções, testando de forma justa todas as habilidades do debatedor.
