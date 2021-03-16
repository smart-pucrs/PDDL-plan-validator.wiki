# Implementação 
Para o uso básico do programa só é necessário a implementação de alguns métodos simples, que podem ser divididos em duas partes.

## 1. Leitura 
A leitura requer o uso das funções do arquivo [Parser](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/Parser.java-%5Bpt-br%5D) para criar e inicializar um objeto [PDDL](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/PDDL.java-%5Bpt-br%5D) a partir de arquivos de domínio, problema, e plano pddl. 

**Exemplo**
```
//arquivos pddl
String arquivo_dominio = "domain.pddl";
String arquivo_problema = "problem.pddl";
String arquivo_plano = "plan.pddl";

//processa o dominio
PDDL objeto_pddl = parseDomain( arquivo_dominio );
//processa o problema
parseProblem( objeto_pddl , arquivo_problema );
//processa o plano
parsePlan( objeto_pddl , arquivo_plano );
```

## 2. Validação
A validação usa funções internas do objeto PDDL para testar as ações do plano e reportar erros. A execução do plano pode ser acompanha pelo terminal ou por um relatório. 

O método de terminal usa prints para imprimir as informações necessárias. 

**Exemplo**
```
//verifica se tem erros nos arquivos pddl 
boolean sem_erros = !pddl_object.checkA();
if(sem_erros){
	//Imprime os dados do domínio para o terminal
	objeto_pddl.printDomain();
	//Imprime os dados do problema e plano para o terminal
	objeto_pddl.printProbPl();
	//Testa o plano e imprime erros para o terminal
	objeto_pddl.planTest();
}
```

O método de relatório usa o arquivo ["template"](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/Template-%5Bpt-br%5D) como base para gerar um relatório LaTeX. 

**Exemplo**
```
//verifica se tem erros nos arquivos pddl 
boolean sem_erros = !pddl_object.checkA();
if(sem_erros){
	//nome do arquivo LaTeX a ser gerado
	String arquivo_output = "output.tex";
	//valida o plano e escreve o resultado formatado para o arquivo
	objeto_pddl.valOut( arquivo_output );
}
```

# Modificando arquivos

O programa usa 3 arquivos que foram gerados automaticamente, [Parser.java](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/Parser.java-%5Bpt-br%5D) e ParserVal.java, e Yylex.java. Modificações devem ser feitas nos arquivos de origem ([Domain.y](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/domain.y-%5Bpt-br%5D#compila%C3%A7%C3%A3o) e [Domain.flex](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/domain.flex-%5Bpt-br%5D#compila%C3%A7%C3%A3o), respectivamente) para prevenir erros na leitura de arquivos e para facilitar futuras modificações ao código. 

Todos os outros arquivos podem ser modificados diretamente. 