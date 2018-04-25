# Comparação de Abordagens Serial e Paralela em GPU, e Branch-and Bound Aplicado ao Problema das p-medianas

> Este trabalho trata do problema das p-medianas. Nele foram implementadas três abordagem diferentes para encontrar as soluções das instâncias deste problema, todas implementadas usando a linguagem C++. A primeira abordagem foi um método serial que verifica todas as possíveis soluções da instância. O segundo método foi uma implementação em paralelo, através da plataforma CUDA, que também explora todas as possíveis soluções das instâncias do problema. Na terceira abordagem, o problema foi modelado em programação linear, e foi usada uma conhecida implementação do método Branch-and-Bound, o Cplex, para calcular as instâncias. Os resultados mostram que a implementação paralela obteve um speed-up de 35.297x em relação a implementação em serial. No entanto, a abordagem usando o Cplex foi a que teve o melhor desempenho dentre as estratégias avaliadas.

## Introdução

O principal objetivo em um possível problema de localização é estabelecer locais onde serão sediadas facilidades viáveis para assistir um conjunto de população da melhor maneira possível. Talvez o problema da p-mediana seja o mais clássico no que refere-se à localização, além disso, é também conhecido e utilizado por empresas e órgãos governamentais para a localização de pontos estratégicos para a construção de escolas, hospitais, depósitos e etc, o que minimizaria do custo de acesso a tais facilidades.

Este trabalho irá implementar o problema das p-medianas de forma paralela usando a plataforma CUDA. O objetivo é investigar se esse método paralelo terá um desempenho melhor ou pior do que uma implementação do método Branch-and-Bound (Cplex) para o mesmo problema.
    
Com a introdução de CUDA, a NVIDIA endereçou que GPUs podiam ser usadas para propósitos mais gerais em diversos campos GPU2015. Atualmente a maioria dos códigos de simulações computacionais são escritas para placas GPUs, utilizando-se de CUDA, uma plataforma de computação massivamente paralela baseada em C/C++, incluindo algumas extensões que executam funções em placas gráficas da NVIDIA.

## Problema p-mediana

Os Problemas de Localização de Facilidades (ou problem of locating p facilities em inglês) têm como objetivo decidir, da forma mais otimizada possível e de acordo com critérios preestabelecidos, onde serão sediadas certas facilidades. Entende-se como facilidade, qualquer local que sirva como centro de distribuição, atendimento, coleta e etc.

As aplicações deste tipo de problema são geralmente usadas pelo poder público ou pela iniciativa privada e possuem objetivos diversos como por exemplo reduzir custo operacional ou melhorar a qualidade de atendimento aos clientes, empresas ou a população. Alguns exemplos de aplicações são: definir onde serão implantados centros de distribuição de mercadorias; estruturas públicas como escolas, hospitais, represas e etc; instalação de fábricas levando em consideração fonte de matéria-prima e mercado consumidor; instalação de antenas de telecomunicação (veja a Figura a seguir) considerando a cobertura do serviço entre outras.
    ![Representação visual do problema das p-medianas.](https://github.com/waglds/P-Medianas/blob/master/figs/mapa.png)

Esta classe de problemas está dividida em 2 subproblemas: o problema dos centros e o problema das medianas. No problema dos centros, o objetivo é minimizar a distância até o ponto mais crítico, ou seja, minimizar a maior distância a ser percorrida. No problema das medianas, o objetivo é minimizar a soma de todas as distâncias de cada ponto de demanda à facilidade mais próxima. Este problema consiste em determinar pontos de localização cujas demandas precisam se deslocar aos pontos de localização de facilidades para utilizarem seus serviços. 
    
Seja G(V, A) um grafo não orientado onde V é o conjunto dos vértices do grafo e A é o conjunto das arestas. Deve-se encontrar um conjunto de vértices Vp é subconjunto de V com cardinalidade p, tal que a soma das distâncias de cada vértice pertence a V até seu vértice mais próximo em Vp seja a mínima possível.

De forma resumida, o problema das p-medianas tem como objetivo determinar os locais de p facilidades (denominadas medianas) em uma rede de n nós, de modo a minimizar a soma das distâncias entre cada nó de demanda e a mediana mais próxima. O problema das p-medianas é reconhecido como sendo NP-Difícil, ou seja, é provável que não exista um algoritmo capaz de encontrar uma solução ótima e prová-la em um número de passos polinomial dado o tamanho de entrada.


## Metodologias para a Solução do Problema
  
O algoritmo Branch-and-Bound é um dos procedimentos mais utilizados na resolução de problemas de programação linear inteira. A ideia geral é dividir o conjunto de soluções viáveis em subconjuntos sem interseções entre si, calculando os limites superior e inferior para cada subconjunto, e eliminar certos subconjuntos de acordo com algumas restrições.
    
Computação paralela é um paradigma onde várias instruções são executadas ao mesmo tempo, de forma concorrente. A ideia central por traz desta abordagem é que grandes problemas podem ser divididos em vários pequenos problemas, e como isso, diminuir o tempo de execução de aplicações.
        
Algoritmos paralelos podem rodar sobre diferentes arquiteturas, como CPU multinúcleo, clusters, sistemas em grid, GPU entre outros. Este trabalho tomará como base a computação em GPU. Graphics processing units (GPU) é um tipo de microprocessador especializado em processamento gráfico. Entretanto, atualmente as GPUs estão sendo largamente usadas para acelerar aplicações científicas, aplicações em engenharia e em outros tipos de aplicações que necessitem de grande quantidade de processamento e onde a paralelização seja viável.
        
Compute Unified Device Architecture (ou CUDA) é uma plataforma de computação paralela que tira proveito de GPUs para resolver problemas computacionais mais rapidamente. A plataforma CUDA é compatível com GPUs da NVidia e as aplicações nela executadas podem ser escritas nas linguagens: C, C++ e FORTRAN.

## Proposta

Este trabalho tem como objetivo investigar diferentes formas de resolver o problema das $p$-medianas e com isso, verificar qual das técnicas terá o melhor desempenho. Para isso, duas abordagens serão adotadas, a primeira é através do método Branch-and-Bound. A segunda abordagem diz respeito a programação paralela. 
    
Pretende-se implementar as duas estratégias e gerar diferentes instâncias do problema a fim de verificar o desempenho de ambos as solução em diversos contextos. O estudo segue uma hipótese em que o método Branch-and-Bound terá um desempenho melhor que o método paralelo para instâncias pequenas e o desempenho do método paralelo irá superar o Branch-and-Bound para instâncias grandes. O motivo desta hipótese é a quantidade instruções utilizadas para migrar as variáveis para a GPU e a retorná-las para o host.  
    
Além desta duas abordagens, também será implementado um método serial que testará todas as soluções possíveis. Este método servirá como base de comparação entre os outros dois.

## Considerações Finais

Este trabalho teve como objetivo avaliar diferentes abordagens para a solução do problemas das p-medianas. Entre os três métodos adotados, o que usava o Cplex obteve o melhor desempenho. O método paralelo usando a plataforma CUDA teve um desempenho mediano, pois este tratava de todas a soluções possíveis para as instâncias do problema, o que não acontecia com a implementação usando o Cplex.
    
Como trabalhos futuros pretende-se implementar e avaliar métodos alternativos para a solução do problema das p-medianas. Tais métodos também poderão ser implementados de forma paralela com a plataforma CUDA ou ainda feitos para rodar sobre clusters. Entretanto, serão considerandos métodos que não explorem todas as soluções possíveis, como é o caso do próprio Branch-and-Bound ou de meta-heurísticas.
