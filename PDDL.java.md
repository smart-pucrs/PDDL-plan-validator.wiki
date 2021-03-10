Objetos de pddl. 

# Funções
## boolean goalAchieved()
  Verifica se o goal foi completo.
## void fixPlanCase()
  Arruma erros de letras maiusculas/minusculas no plano.
## Object[] tryPlan()
  Tenta aplicar o plano, retorna um objeto com o resultado.
  * Null -------------------> O plano não teve nenhum erro.
  * [Ação | Null] ----------> Erro nos parâmetros da ação. 
  * [Ação | [List | List]] -> Ação não aplicável, retorna a lista de predicados positivos não presentes e uma lista de predicados negativos presentes.
## void planTest()
  Testa o plano e imprime o resultado para o console. 
## void valOut(String outN)
  Gera um arquivo latex "outN" a partir do do arquivo template "String template" (por padrão é um arquivo sem extensão template). Por padrão esse arquivo contém o nome do problema e domínio, os arquivos, e o resultado do plano.
## void printTest()
  Imprime o domínio para o console.
## void PrintTest2()
  Imprime o problema e plano para o console.
## void test()
  Imprime o estado atual.