#Implementação 
Para o uso básico do programa só é necessário a implementação de alguns métodos simples, que podem ser divididos em duas partes.

## 1. Leitura 
A leitura requer o uso das funções do arquivo [Parser](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/Parser.java) para criar e inicializar um objeto [PDDL](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/PDDL.java) a partir de arquivos de domínio, problema, e plano pddl. 

**Exemplo**
```
//arquivos pddl
String arquivo_dominio = "domain.pddl";
String arquivo_problema = "problem.pddl";
String arquivo_plano = "plan.pddl";

//processa o dominio
PDDL objeto_pddl = parseDomain(arquivo_dominio);
//processa o problema
parseProblem(objeto_pddl , arquivo_problema);
//processa o plano
parsePlan(objeto_pddl , arquivo_plano);
```

## 2. Validação
A validação usa funções internas do objeto PDDL para testar as ações do plano e reportar erros. A execução do plano pode ser acompanha pelo terminal ou por um relatório. 

O método de terminal usa prints para imprimir as informações necessárias. 

**Exemplo**
```
//Imprime os dados do domínio para o terminal
objeto_pddl.printTest();
//Imprime os dados do problema e plano para o terminal
objeto_pddl.printTest2();
//Testa o plano e imprime erros para o terminal
objeto_pddl.planTest();
```

O método de relatório usa o arquivo ["template"](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/Template) como base para gerar um relatório LaTeX. 

**Exemplo 2**
```
String arquivo_output = "output.tex"
objeto_pddl.valOut()
```

#Recompilação 