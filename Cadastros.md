Os programas buscam as informações de tabelas e as enviam para o Auditto, o robô compara com aquilo que foi enviado vs o que têm agora, caso haja algo novo ou diferente ele envia novamente.

* XMLJJ001 - Programa que fará a chamada dos fontes de Job, todos eles pode se basear pelos programa XMLAJXXX.

* XMLAJ005 - Gera array com a estrutura de integração de cadastros, movimentos e tabelas auxiliares, os pontos de entrada para manipulação dos campos, filtro where das tabelas, são chamados nesse programa.

* XMLAJ006 - Ele cria a tabela no banco usada para comparação da SX3 o padrão é SX3EXPZZXX, onde ZZ é a empresa e XX a filial, e grava as informações na tabela conforme estrutura levantada no programa XMLAJ005. 

* XMLAJ007 - Chama a exportação do cadastro por mult-thread, ele verifica as tabelas que precisa processar.

* XMLAJ008 - Chama o cadastro por mult-thread, ele verifica as tabelas que precisa processar e os campos.

* XMLAJ009 - Importa os cadastros revisados do Auditto para o Protheus.

* XMLMU002 - Para execução da coleta de dados de cadastros por mult-thread.

* XMLMU003 - Para execução da exportação de cadastros por mult-thread.

* XMLAU005 - Ele cria a tabela no banco usada para comparação dos valores são criadas duas tabelas uma para o cabeçalho e outra para os itens, têm três tratativas diferentes, os cadastros eles são gravados registros a registros, ou seja, o cabeçalho e itens são iguais, os movimentos, a tabela de cabeçalho têm um movimento só de id e nos itens são vários movimentos para aquele cabeçalho, e nas auxiliares, têm um unico cabeçalho para toda a tabela, e todos os itens são enviados com aquele cabeçalho. Essas tratativas são representadas no arquivo json.

* XMLAU004 - Gera o arquivo Json para o SX3 caso tenha havido alguma alteração com a SX3 enviada anteriormente.

* XMLAU005 - Gera o Json para os dados, sendo que acompanham a estrutura de tabelas de cabeçalho e itens, ou seja, um json para cada cadastro, um json com todos os itens do movimento, um json para toda a tabela auxiliar.

* XMLAU006 - Exporta os dados da tabela integradora para o Auditto.
