Objetos de pddl. 

# Metodos
## boolean goalAchieved()
  Verifica se o objetivo foi atingido.
## void fixPlanCase()
  Arruma erros de letras maiusculas/minusculas no plano.
## Object[] tryPlan(boolean print)
  Tenta aplicar o plano, retorna um objeto com o resultado. Se print for verdadeiro imprime cada ação para o terminal.
  * Null ---------------------> O plano não teve nenhum erro.
  * [Ação | Null] ------------> Erro nos parâmetros da ação. 
  * [Ação | [pList | nList]] ---> Ação não aplicável, retorna a lista de predicados positivos não presentes e uma lista de predicados negativos presentes.
## void planTest()
  Testa o plano e imprime o resultado para o console. 
## void valOut(String outN)
  Gera um arquivo LaTeX [outN] a partir do arquivo template [String template] (por padrão é o arquivo ["template"](https://github.com/smart-pucrs/PDDL-plan-validator/wiki/Template-%5Bpt-br%5D)). Por padrão esse arquivo contém o nome do problema e domínio, os arquivos, e o resultado do plano.
## void printDomain()
  Imprime o domínio para o console.
## void printProbPl()
  Imprime o problema e plano para o console.
## void printState()
  Imprime o estado atual.