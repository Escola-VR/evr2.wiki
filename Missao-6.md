# Missão 6

A missão 6 incluirá exercícios dos últimos conteúdos trabalhados em sala de aula sendo eles, vertores com 1 e 2 dimensões e subalgoritmos (Funções e Procedimentos).

Esta missão é mais extensa mas sua execução será fundamental para assimilação das estruturas fundamentais da Lógica de Programação.

# Exercícios

## Vetores (Matrizes de 1 dimensão)

| ID  | Descrição                                                                                                                                                                                                                                                                                                                                                                                                                        | Solução                                        |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| 1   | Ler 10 elementos de uma matriz tipo vetor e apresentá-los.                                                                                                                                                                                                                                                                                                                                                                       | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 2   | Ler uma matriz de 10 nomes e exibir os índices e os nomes armazenados.                                                                                                                                                                                                                                                                                                                                                           | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 3   | Ler uma matriz de 10 números inteiros e exibir os índices, o números armazenados e uma mensagem informardo se o núero é par ou ímpar.                                                                                                                                                                                                                                                                                            | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 4   | Ler 8 elementos em uma matriz A tipo vetor. Construir uma matriz B de mesma dimensão com os elementos da matriz A multiplicados por 3. O elemento B[i] deverá ser implicado pelo elemento A[i]*3, o elemento B[2] implicado pelo elemento A[2]*3 e assim por diante, até 8. Apresentar o vetor B.                                                                                                                                | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 5   | Ler 15 elementos de uma matriz tipo vetor. Construir uma matriz B de mesmo tipo, observando a seguintes lei de formação: “Todo elemento de B deverá ser o quadrado do elemento de A correspondente”. Apresentar as matrizes A e B.                                                                                                                                                                                               | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 6   | Ler duas matrizes A e B do tipo vetor com 15 elementos cada. Construir uma matriz C, sendo esta a junção das duas outras matrizes. Desta forma, C deverá ter o dobro de elementos, ou seja, 30. Apresentar a matriz C.                                                                                                                                                                                                           | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 7   | Ler 20 elementos de uma matriz A tipo vetor e construir uma matriz B de mesma dimensão com os mesmo elementos da matriz A, sendo que deverão estar invertidos. Ou seja, o primeiro elemento de A passa a ser o último de B, o segundo elemento de A passa a ser o penúltimo elemento de B e assim por diante. Apresentar as matrizes A e B lado a lado.                                                                          | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 8   | Ler duas matrizes A e B de uma dimensão com 6 elementos. A matriz A deverá aceitar apenas a entrada de valores pares, enquanto a matriz B deverá aceitar apenas a entrada de valores ímpares. A entrada das matrizes deverá ser validada pelo programa e não pelo usuário. Construir uma matriz C de forma que a matriz C seja a junção das matrizes A e B, de modo que a matriz C contenha 12 elementos. Apresentar a matriz C. | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |
| 9   | Ler 10 números inteiros de uma matriz tipo vetor e apresentá-los, logos após ordenar os números do vetor e exibí-los.                                                                                                                                                                                                                                                                                                            | [EX_VET_X](../resources/entrega4/EX_VET_X.ALG) |

## Vetores (Matrizes de 2 dimensões)

### Warming-Up
Estes exercícios são para aquecimento para que vocês possam assimiliar a estrutura das matrizes de 2 dimesnões ou seja, reforçar o entendimento sobre o funcionamento, a forma com a qual associamos dados aos 2 índices utilizados, o indice de linha e o índice de coluna, assim com a forma com a qual percorremos todos os dados da matriz.

```mermaid
    flowchart TB
    inicio([Inicio])
    fe1{{1, 10, 1}}
    fi1{{1, 10, 1}}
    e1[/"m[i,j]"/]
    fe2{{1, 10, 1}}
    fi2{{1, 10, 1}}
    s1>"m[i,j]"]

    inicio --preenche matriz--> fe1
    fe1 --controle de linha--> fi1
    fi1 --leitura de coluna--> e1
    e1 --conclui leitura de coluna--> fi1
    fi1 --conclui leitura de linha--> fe1
    fe1 --exibe matriz--> fe2
    fe2 --controle de linha--> fi2
    fi2 --exibe coluna--> s1
    s1 --conclui exibição--> fi2
    fi2 --conclui exibição de linha--> fe2
    fe2 --concluiu tarefas--> fim
    fim([Fimalgoritmo])
```

Como voce pode perceber, para trabalhar com uma matriz, nós precisamos utilizar uma estrura de repetição encadeada.

A estrutura de repetição externa controla o percurso entre as linhas e a estrutura interna controla o percurso entre as colunas.

Devemos sempre estar atentos aos índices que representam as linhas e colunas para cada elemento pois, cada elemento da matriz possui um papel semantico, este papel significa que cadas posição representa um dado em um doínio de problema.

> Por exemplo, uma matriz de 5 linhas por 7 colunas poderia representar os dias de um mês ou poderiam representar 5 produtos e cada um produto poderia ter dados como código, código de barras, descrição, descrição reduzida, preço, data de validade, impostos.

As matrizes simplificam a utilização de multiplos dados inter-relacionados mas em contra-partida requer mais controle com utilização de estruturas mais complexas.

### Exercícios

| ID  | Descrição                                                                                                                                                                                                                                                                                              | Solução                                   |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| 1   | Ler e apresentar os elementos de uma matriz numérica de 2 dimensões contendo 7 linhas e 5 colunas                                                                                                                                                                                                      | [WIP](../resources/entrega5/EX_MAT_X.ALG) |
| 2   | Ler os elementos de uma matriz numérica de 2 dimensões contendo 7 linhas e 7 colunas. Após a leitura apresentar apenas os valores pares, quando um valor for ímpar exibir apenas um caracter de espaço.                                                                                                | [WIP](../resources/entrega5/EX_MAT_X.ALG) |
| 3   | Ler os elementos de uma matriz A e outra B, ambas numéricas de 2 dimensões contendo 7 linhas e 7 colunas. Após a leitura das matrizes criar uma matriz C de mesma dimensão com as somas das respectivas posições em A e B. Após realizar a soma das matrizes, apresete-as.                             | [WIP](../resources/entrega5/EX_MAT_X.ALG) |
| 4   | Ler uma matriz numérica de 2 dimensões contendo 5 linhas e 5 colunas. Após a leitura exiba a matriz diagonal.                                                                                                                                                                                          | [WIP](../resources/entrega5/EX_MAT_X.ALG) |
| 5   | Ler uma matriz numérica de 2 dimensões contendo 5 linhas e 5 colunas. Esta matriz deve permitir apenas a entrada de números ímpares, quando um valor par for digitado, o algoritmo deve exibir uma mensagem de alerta e solicitar uma nova leitura de um valores ímpar. Após a leitura exiba a matriz. | [WIP](../resources/entrega5/EX_MAT_X.ALG) |

## Subalgoritmos

Os subalgortimos são em sua essência blocos de instruções encapsuladas em uma estrutura que nos fornece uma interface ou identificador para que este bloco seja utilizado em quaisquer partes de um algortimo mais longo e complexo.

Os subalgoritmos nos permitem modularizar partes de um algoritmo complexo em partes menores.

Modularizar significa dividir um algoritmo em vários algoritmos menores, e cada um destes menores algoritmos deve ter uma função específica. Esta função específica pode ser reutilizada em outras partes do algoritmo complexo.


### Representação de um Subalgoritmo

Os subalgortimos são respresentados pela forma abaixo.

```mermaid LR
    flowchart
    sub[[SubAlgortimo]]
```

#### Exemplo

O exemplo abaixo simboliza um subalgoritmo que deverá calcular uma media de valores, em nosso caso notas clássicas de um ilustre aluno.

```mermaid
    flowchart TB
    inicio --> s1 --> e1 --> c1 --> s2 --> fim([Fimalgoritmo])
    inicio([Inicio])
    s1>"Digite as 4 notas do ilustre aluno"]
    e1[/"p1, p2, p3, p4"/]
    c1[" m <- media(p1,p2,p3,p4)"]
    s2>"A media eh: m"]
```

Nesta representação temos a ideia de abstração de um subalgoritmo que isoladamente deverá realizar um cálculo em vários pontos de um algortimo maior.

A representação exata do cálculo será implementada no pseudocódigo abaixo.

```
Algoritmo "subalgortimos"
Var

   // Declaracao de subalgoritmo eh sempre feita na area de declaracao de variaveis
funcao media(a,b,c,d: real): real
inicio
   retorne (a+b+c+d)/4
fimfuncao

p1, p2, p3, p4, m: real
Inicio

   escreval("Digite as 4 notas do ilustre aluno...")
   leia(p1,p2,p3,p4)

   // Chamada do subalgoritmo
   m <- media(p1,p2,p3,p4)

   escreval("A media eh ", m:3:1)

Fimalgoritmo
```

Mas sua abstração seria da  exemplificada abaixo. Neste caso temos a abstração do subalgortimo e sua implementação é mostrada apenas no pseudocódigo, ou seja no algorimos precisamos apenas saber que um subalgoritmo será responmsável pelo cálculo da média; esta é a beleza da abstração, nos prendemos aos passos lógicos para a resoluçao e deixamos os detalhes para a implementação.  

```mermaid
    flowchart TB
    inicio --> s1 --> e1 --> media --> s2 --> fim([Fimalgoritmo])
    inicio([Inicio])
    s1>"Digite as 4 notas do ilustre aluno"]
    e1[/"p1, p2, p3, p4"/]
    media[[MEDIA]]
    s2>"A media eh: m"]
```

### Benefícios dos subalgoritmos

A modularizaçao nos permite focar em partes específicas de um problema utilizando a metodologia `top-down` para divisão da solução em partes cada vez menores e interoperáveis.

No exemplo abaixo podemos ver a abstração de um uma venda em um carrinhos de compras. Para finalizarmos uma compra precisamos adicionar itens, realizar os cálculos da somatória dos itens, descontos, impostos, dentre outros; cada um destes passos da venda é realizado por um subalgoritmo, sendo que cada um deles deve realizar apenas um grupo de instruções reduzidas e muito específicas.

> Podemos verificar que a venda é um algoritmo que utiliza vários subalgoritmos para concluir o fluxo integral de uma venda. Cada subalgoritmo tem internamente o seu grupo de instruções.

#### Abstraçao de utilização de subalgortimos em uma venda

```mermaid
    flowchart
    inicio([Inicio])
    c1( )
    inicia_venda[[IniciaVenda]]
    menu[[MenuPrincipal]]
    
    item[[AdicionaItem]]
    subtotal[[Subtotal]]
    pagto[[Pagamento]]
    finaliza[[Finalizar]]
    fim([Fimalgoritmo])

    inicio --> c1
    c1 --> inicia_venda
    inicia_venda --> menu --> item --> subtotal --> pagto --> finaliza --> fim
    finaliza --> c1
```

### Exercícios

Nesta lista de exercícios iremos reforçar o entendimento sobre subalgortimos criando **procediementos** (subalgoritmos que não possuem retorno) e **funções** (subalgorimos que possuem retorno).

#### Procedimentos

ID | Descrição | Solução
-- | -- | --
1 | Crie um procedimento chamado biscoito_da_sorte. Este procedimento deverá exibir para o usuário uma aleatória mensagem da sorte, simulando o biscoito da sorte. Crie pelo menos 5 mensagens para sortear.| [WIP](../resources/entrega5/EX_FUN_X.ALG)
2 | Crie um procedimento que exiba a sequencia de Fibonacci; o procedimento deverá receber como parametro o valr de limite da sequencia.| [WIP](../resources/entrega5/EX_MAT_X.ALG)
3 | Crie um procediemnto que exiba uma sequencia de tabuadas. Este procedimento deverá receber como parametro o valor inicial e o valor final. | [WIP](../resources/entrega5/EX_MAT_X.ALG)
4 | Crie um procedimento que ordene um vetor numérico.| [WIP](../resources/entrega5/EX_FUN_X.ALG)

#### Funções

ID | Descrição | Solução
-- | -- | --
1 | Crie uma função que valide se um valor numério é par ou ímpar. O tipo do retorno deverá ser lógico.| [WIP](../resources/entrega5/EX_FUN_X.ALG)
2 | Crie uma função que valide se um valor numério é primo. O tipo do retorno deverá ser lógico.| [WIP](../resources/entrega5/EX_FUN_X.ALG)
3 | Crie uma função que retorne a conversão de graus de temperatura. Esta função deverá receber como parametros um caracter que represente os graus em celsius ou farenheit e um valor que represente a temperatura. A função deverá converter o valor da temperatura com base nos argumentos recebidos. | [WIP](../resources/entrega5/EX_FUN_X.ALG)
4 | Considerando a necessidade de desenvolver uma agenda que contenha nomes, endereços e telefones de dez pessoas, defina a estrutura de registro apropriada, os diagramas de blocos e a codificação em português estruturado de um programa que, com o uso de subprogramas, apresente um menu e suas respectivas rotinas para a execução das seguintes etapas: <br>**a**). Cadastrar os dez registros. <br>**b**). Pesquisar os dez registros, um de cada vez, pelo campo nome (usar método sequencial). <br>**c**). Classificar por ordem alfabética os registros cadastrados. <br>**d**). Apresentar todos os registros. <br>**e**). Sair do programa de cadastro. | [WIP](../resources/entrega5/EX_FUN_X.ALG)
5 | Considerando a necessidade de um programa de computador que armazene o nome e as notas bimestrais de 20 alunos do curso de Técnicas de Programação, defina a estrutura de registro apropriada e a codificação em português estruturado de um programa que, com o uso de subalgoritmos, apresente um menu e suas respectivas rotinas para a execução das seguintes etapas: <br>**a**). Cadastrar os 20 registros (após o cadastro, fazer a classificação por nome). <br>**b**). Pesquisar os 20 registros, um de cada vez, pelo campo nome (usar o método binário; nessa pesquisa, o programa deve também apresentar a média do aluno e as mensagens “Aprovado”, caso a média seja maior ou igual a 5, ou “Reprovado” para média abaixo de 5). <br>**c**). Apresentar todos os registros, médias e a mensagem de aprovação ou reprovação. <br>**d**). Apresentar apenas os registros e as médias dos alunos aprovados. <br>**e**). Apresentar apenas os registros e as médias dos alunos reprovados.<br>**f**). Sair do programa de cadastro. | [WIP](../resources/entrega5/EX_FUN_X.ALG)