#Mandelbrot

Graficamente o Mandelbrot, pode ser dividido em um conjunto infinito de figura sendo a maior delas um cardioide localizado ao centro e uma infinidade contável  de quase-círculos sendo maior é um círculo exato e localiza-se à esquerda do cardioide que com raio tendendo assintoticamente a zero.
[<https://pt.wikipedia.org/wiki/Conjunto_de_Mandelbrot>](Wikipedia: Conjunto de Mandelbrot)

## Projeto Final
Este trabalho busca fundamentar os assuntos trados em nas aulas da matéria Laboratório de Arquitetura de Computadores 2. Foi proposto a acelerar o algoritmos do Mandelbrot (mandelbrot.c) por meio de instruções SIMD usando inline assembly.

### Visão Geral
Utilizei instruções SIMD SSE para este projeto levando em consideração a arquitetura da máquina que utilizei para os testes.
* Intel Core i3-2350M CPU 2.30GHz 2.30 GHz, 4.0 GB de memoria RAM

O SSE conta com 8 registradores de 128 bits cada (xmm0 a xmm7) podendo processar 2 números de 64 bits (double) ou 4 números de 32 bits (float).
Assim, realizei algumas mudanças no código dado, trocando as variáveis do tipo double para float e tornando-as um vetor de 4 posições (variável global TAM) para poder fazer um número maior de cálculos ao mesmo tempo.
Observando o algoritmo original julguei sendo de maior relevância o laço a seguir:

![](https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1639&authkey=!APIvpRtjpGX_6hc&v=3&ithint=photo%2cpng)

<https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1639&authkey=!APIvpRtjpGX_6hc&v=3&ithint=photo%2cpng>

Assim, realizei algumas mudanças no código dado, trocando as variáveis, mostradas no código anterior, do tipo double para float e tornando-as um vetor de 4 posições (variável global TAM) para poder fazer um número maior de cálculos ao mesmo tempo.
Com isso precisei alterar todas as outras partes do código que continha essas variáveis. Utilizando inline assembly e instruções SMD SSE tornou-se possível executar 4 cálculos de um só vez e assim diminuir em um quarto a quantidade de repetições referentes a iX.
A maior dificuldade encontrada foi com relação ao critério de parada do laço. Optei por rodar o laço o número máximo de vezes e a segunda comparação ser feita juntamente com os cálculos e adicionar uma flag para para o laço caso todos as quatro possibilidades também fossem satisfeitas pela segunda condição, já que ela dependia do cálculo feito dentro do laço. O código ficou da seguinte forma:

![](https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1640&authkey=!AFcv4FxqPItYrJc&v=3&ithint=photo%2cpng)

<https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1640&authkey=!AFcv4FxqPItYrJc&v=3&ithint=photo%2cpng>
Para que todas essas alterações fossem feitas foi preciso alterar outras partes do código.

### Resultados
Para compara o desempenho foi coletado, a partir dos programas, o tempo gasto em 5 execuções de cada um deles e cheguei ao seguinte gráfico dado pela média:

![](https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1641&authkey=!AJMcL1UMr1MVeRM&v=3&ithint=photo%2cpng)

![](https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1643&authkey=!AN_ax8tFCkTiAzw&v=3&ithint=photo%2cpng)

<https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1644&authkey=!AMh9MigCqQJ0Y38&v=3&ithint=photo%2cpng>

<https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1643&authkey=!AN_ax8tFCkTiAzw&v=3&ithint=photo%2cpng>

### Concluão
O desempenho do programa paralelizado com instruções SIMD SSE é aproximadamente 40% mais rápido nos testes feitos.
Esses dados se tornam possíveis graças a diminuição de um quarto na quantidade de repetições graças a paralelização dos cálculos que mesmo tendo que adicionar outros lações no interior do código ainda sim torna-se viável o uso do SSE para este programa.


### Imagens geradas

![](https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1642&authkey=!AGOm04GJzKa2vO0&v=3&ithint=photo%2cpng)

<https://onedrive.live.com/redir?resid=FBC5C325BD0F894B!1642&authkey=!AGOm04GJzKa2vO0&v=3&ithint=photo%2cpng>

OBS.: Peço desculpas por não conseguir adicionar as imagens. Tentei de varias formas mas eu realmente não sei como adiciona-las aqui.
Segue os links para visualizar as imagens.