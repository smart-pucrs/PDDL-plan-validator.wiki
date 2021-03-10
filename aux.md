# PDDL-plan-validator

## Compilação 

O programa já vem com todos os arquivos java necessários para a compilação sem a necessidade de programas adicionais. 
- Modificações ao arquivo Parser.java devem ser feitas no arquivo domain.y, gerando um arquivo .java novo com o uso do programa Yacc com o parametro "-J". 
- Modificações ao arquivo Yylex.java devem ser feitas no arquivo domain.flex, gerando um arquivo .java novo com o uso do programa JFlex.