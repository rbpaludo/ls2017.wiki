# Questões sobre comandos  
  
* Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.  
cat -n FILENAME  
* Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.  
find PATH -name "*.java" -type f -exec wc -l {} + | sort -r  
* Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.  
find PATH -name "Test.java" -type f | wc -l  
* Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.  
grep main PATH/*.java  
* Qual a função do comando history?  
Listar os comandos usados anteriormente  
* Qual o utilitário empregado para exibir a documentação de determinado comando?  
--help  
* Qual a função do utilitário ou comando rsync?  
  
* Qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?  
tail -f PATH/FILENAME.txt  
