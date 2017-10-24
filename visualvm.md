# VisualVM
VisualVM é uma ferramenta para análise dinâmica de softwares Java, que fornece algumas informações de aplicações em execução. Essas informações incluem:  
* Uso de processamento  
* Atividade de Garbage Collector
* Tamanho de Heap e Heap utilizado (alocação dinâmica de memória)  
* Carregamento total de classes e de classes compartilhadas  
* Visualização de Threads  
  
Além de informações básicas, como:  
* ID de processo  
* Host  
* Classe principal  
* Parâmetros  
* JVM usada, versão de Java, diretório configurado como Java Home (JRE)  
  
Nos exemplos de utilização abaixo, a ferramenta foi utilizada para analisar o funcionamento da IDE NetBeans.  
  
Gráficos de dados de processamento, garbage collector, memória e threads, que são atualizados constantemente e exibem dados, por padrão, num intervalo de uma hora. No intervalo marcado em azul foi executado um pequeno projeto na ferramenta NetBeans, que afetou os outros gráficos, no mesmo intervalo, como é possível constatar.  
  
![](https://github.com/rbpaludo/ls2017/blob/master/ex_graficosDinamica.PNG)  
  
Visualização detalhada de threads.  
  
![](https://github.com/rbpaludo/ls2017/blob/master/ex_threadsDinamica.PNG)  
  
Dump de Heap (é o equivalente a um screenshot das informações dos gráficos da primeira imagem, gerado em um determinado ponto da execução da ferramenta analisada).  
  
![](https://github.com/rbpaludo/ls2017/blob/master/ex_heapDumpDinamica.PNG)