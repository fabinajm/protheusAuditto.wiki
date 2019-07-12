Faz a leitura das notas que tiveram o check-in realizado no Auditto e gera as notas fiscais de entrada já classificadas.

* XMLJJ001 - Programa que fará a chamada dos fontes de Job.

* XMLAJ001 - Faz a chamada da API de notas convertidas e grava na tabela de cabeçalho incluída no parâmetro de instalação, ele verifica o parâmetro de NSU para consulta de nota para continuar a partir da ultima baixada, os registros com apenas o cabeçalho gravado ficam com status 0, têm chamada de ponto de entrada para manipulação.

* XMLAJ002 - Faz a chamada da API para retorno dos itens da nota convertida e grava na tabela de itens do xml, já busca as regras de classificação conforme regra retornada pelo Auditto, e consulta apis de regra o status do cabeçalho fica como 1, para processar ele consulta a tabela com status 0, têm chamada de ponto de entrada para manipulação.

* XMLAJ003 - Faz a chamada da API de XML, grava os dados de duplicata para o Protheus e verifica classificações que têm apenas no XML para as tabelas, o status é alterado para 2, caso não tenha duplicata no XML o status também é alterado para 2, para processar ele consulta a tabela com status 1.

* XMLAJ004 - Realiza a consulta na tabela de cabeçalho com status de problema de lançamento (4 ou 5) ou de duplicata importada (2), verifica se a nota não foi lançada ainda (status vira 7 se já foi lançada) e chama o programa que gera a nota.

* XMLAU003 - Esse programa verifica todos os itens importados nas tabelas e preenche os arrays de execauto de nota fiscal de entrada, além de chamar o programa que trata a gravação da TES.

* XMLAP001 - Atualização do array de parcelas para entrada da nota conforme tabela de duplicata.

* XMLMU001 - Com base na regra da tabela de itens ele verifica se existe uma TES e senão existir a cria, retorna o código para utilização da entrada da nota.
