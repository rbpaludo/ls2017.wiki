# JArchitect

JArchitect é uma ferramenta para análise de código de projetos Java. Ele gera relatórios que informam:
* Número de comandos
* Checagem de fatores de qualidade
* Checagem de regras de boas práticas
* Tipos e quantidade de elementos do projeto (pacotes, métodos, campos, etc.)
* Complexidade ciclomática de métodos
* Gráficos de história para:
  * Linhas de código
  * Regras violadas (Quantidade existente de violações)
  * Violações de regras (Quantidade de violações inseridas por atualização)
  * Porcentagem de cobertura de testes
  * Média e máximo de linhas de código, complexidade ciclomática, número de métodos e nível de nesting
  * Uso de métodos, tipos, projetos e pacotes de terceiros  
  

Um exemplo interessante de visão geral para complexidade ciclomática do projeto. Neste diagrama, cada retângulo representa um método. Cada método recebe uma cor baseada na escala de complexidade ciclomática, com 3 níveis definidos pelo usuário da ferramenta:  
  
![](https://github.com/rbpaludo/ls2017/blob/master/ex_complexidade.PNG) ![](https://github.com/rbpaludo/ls2017/blob/master/ex_escalaComplaxidade.PNG)
  
Outra funcionalidade interessante é a matriz de relacionamento entre métodos, que indica qual método do projeto está usando ou sendo usado por qual método do próprio projeto, de terceiros ou de importações que estão ausentes no projeto.  
  
![](https://github.com/rbpaludo/ls2017/blob/master/ex_matrizDependencia.PNG)
  
Esta é uma imagem de parte do dashboard gerado depois da execução de uma análise. Os gráficos não foram incluídos na imagem porque eles apenas mostram informação relevante a partir do ponto em que existam várias análises realizadas e, portanto, um histórico:  
  
![](https://github.com/rbpaludo/ls2017/blob/master/ex_dashboard.PNG)