# SonarCloud  

### O projeto analisado possui quantas linhas de código?  
  
66 mil linhas de código no total  
  
### Quantos “bugs” conhecidos?  
  
0  
  
### Há “code smells”?  
  
Existem 184 ocorrências de "Code Smells"  
  
### Quantos testes fazem parte do projeto?  
  
2322 testes unitários fazem parte do projeto  
  
### Há muito código duplicado?  
  
Comparando-se o número de linhas de código existentes no projeto com o número de código duplicado, eu diria que não.  
  
### Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.  
  
A classe ArtifactIdNamingConventionCheck.java possui 21 linhas (1 bloco) duplicadas na classe GroupIdNamingConventionCheck.java. A diferença entre as duas classes é o padrão escolhido para checagem de nomenclatura de artefatos e grupos (ou pacotes). Essa duplicidade poderia ser resolvida criando-se uma classe que recebesse esse padrão como parâmetro no método construtor.  
  
### Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?  
  
BytecodeCFGBuilder.java, com 99% de cobertura  