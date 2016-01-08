#Comparação de Abordagens Serial e Paralela em GPU, e Branch-and Bound Aplicado ao Problema das p-medianas

>Este trabalho trata do problema das $p$-medianas. Nele foram implementadas três abordagem diferentes para encontrar as soluções das instâncias deste problema, todas implementadas usando a linguagem C++. A primeira abordagem foi um método serial que verifica todas as possíveis soluções da instância. O segundo método foi uma implementação em paralelo, através da plataforma CUDA, que também explora todas as possíveis soluções das instâncias do problema. Na terceira abordagem, o problema foi modelado em programação linear, e foi usada uma conhecida implementação do método Branch-and-Bound, o Cplex, para calcular as instâncias. Os resultados mostram que a implementação paralela obteve um speed-up de 35.297x em relação a implementação em serial. No entanto, a abordagem usando o Cplex foi a que teve o melhor desempenho dentre as estratégias avaliadas.

##Introdução

O principal objetivo em um possível problema de localização é estabelecer locais onde serão sediadas facilidades viáveis para assistir um conjunto de população da melhor maneira possível. Talvez o problema da $p$-mediana seja o mais clássico no que refere-se à localização, além disso, é também conhecido e utilizado por empresas e órgãos governamentais para a localização de pontos estratégicos para a construção de escolas, hospitais, depósitos e etc, o que minimizaria do custo de acesso a tais facilidades.

Este trabalho irá implementar o problema das $p$-medianas de forma paralela usando a plataforma CUDA. O objetivo é investigar se esse método paralelo terá um desempenho melhor ou pior do que uma implementação do método Branch-and-Bound (Cplex) para o mesmo problema.
    
Com a introdução de \emph{CUDA}, a \emph{NVIDIA} endereçou que \textit{GPUs} podiam ser usadas para propósitos mais gerais em diversos campos \cite{GPU2015}. Atualmente a maioria dos códigos de simulações computacionais são escritas para placas \textit{GPUs}, utilizando-se de \textit{CUDA}, uma plataforma de computação massivamente paralela baseada em C/C++, incluindo algumas extensões que executam funções em placas gráficas da \textit{NVIDIA}.
   
Este trabalho está organizado da seguinte maneira: a Seção \ref{sec:secao_prob_p_mediana} discute o problema da $p$-mediana, assim como também descreve sua formulação matemática; a Seção \ref{sec:metodologia} apresenta alguns dos possíveis métodos para a solução do problema das $p$-medianas; a Seção \ref{sec:proposta} descreve a proposta deste trabalho; a Seção \ref{sec:exp_comp} mostra os resultados dos experimentos; a Seção \ref{sec:conclusão} apresenta as considerações finais do trabalho.

##Problema $p$-mediana

Os Problemas de Localização de Facilidades (ou problem of locating p facilities em inglês) têm como objetivo decidir, da forma mais otimizada possível e de acordo com critérios preestabelecidos, onde serão sediadas certas facilidades. Entende-se como facilidade, qualquer local que sirva como centro de distribuição, atendimento, coleta e etc.

As aplicações deste tipo de problema são geralmente usadas pelo poder público ou pela iniciativa privada e possuem objetivos diversos como por exemplo reduzir custo operacional ou melhorar a qualidade de atendimento aos clientes, empresas ou a população. Alguns exemplos de aplicações são: definir onde serão implantados centros de distribuição de mercadorias; estruturas públicas como escolas, hospitais, represas e etc; instalação de fábricas levando em consideração fonte de matéria-prima e mercado consumidor; instalação de antenas de telecomunicação (ver Figura~\ref{fig:mapa}) considerando a cobertura do serviço entre outras.
    
    \begin{figure}[htb]
        \centering
        \includegraphics[width=0.9\textwidth]{figs/mapa.png}
        \caption{Representação visual do problema das $p$-medianas.}
        \label{fig:mapa}
    \end{figure}

Esta classe de problemas está dividida em 2 subproblemas: o problema dos centros e o problema das medianas. No problema dos centros, o objetivo é minimizar a distância até o ponto mais crítico, ou seja, minimizar a maior distância a ser percorrida. No problema das medianas, o objetivo é minimizar a soma de todas as distâncias de cada ponto de demanda à facilidade mais próxima. Este problema consiste em determinar pontos de localização cujas demandas precisam se deslocar aos pontos de localização de facilidades para utilizarem seus serviços \citep{Rosario2002}. 
    
    \begin{defi}\label{defi:pmediana}
Seja $G(V, A)$ um grafo não orientado onde $V$ é o conjunto dos vértices do grafo e $A$ é o conjunto das arestas. Deve-se encontrar um conjunto de vértices $V_p \subset V$ com cardinalidade $p$, tal que a soma das distâncias de cada vértice pertence a $V$ até seu vértice mais próximo em $V_p$ seja a mínima possível.
    \end{defi}

De forma resumida, o problema das $p$-medianas tem como objetivo determinar os locais de \emph{p} facilidades (denominadas medianas) em uma rede de \emph{n} nós, de modo a minimizar a soma das distâncias entre cada nó de demanda e a mediana mais próxima. O problema das $p$-medianas é reconhecido como sendo $NP$-Difícil, ou seja, é provável que não exista um algoritmo capaz de encontrar uma solução ótima e prová-la em um número de passos polinomial dado o tamanho de entrada \citep{Garey1979,Senne2003}.