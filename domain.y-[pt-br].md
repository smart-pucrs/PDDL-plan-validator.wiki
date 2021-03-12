Arquivo parser, especifica a gramática e permite modificar o arquivo Parser.java. 

# Modificando 

O arquivo usa a linguagem Yacc para descrever a gramática com algumas partes reservadas para código java. 

A parte delimitada por "%{" e "}%" permite a inclusão de código antes da declaração de classe. (e.g. imports)

A parte abaixo do último "%%" permite a inclusão de código dentro da classe Parser.

# Compilação

O código YACC pode ser compilado para java com o uso do programa BYACC. Serão gerados dois arquivos, o Parser.java e o ParserVal.java. O ParserVal atual não deve ser substituído se não for necessário. 
