Os programas buscam as informações de tabelas e as enviam para o Auditto, o robô compara com aquilo que foi enviado vs o que têm agora.

XMLJJ001 - Programa que fará a chamada dos fontes de Job, todos eles pode se basear pelos programa XMLAJXXX.
XMLAJ005 - Gera array com a estrutura de integração de cadastros, movimentos e tabelas auxiliares, os pontos de entrada para manipulação dos campos, filtro where das tabelas, são chamados nesse programa.
XMLAJ006 - Ele cria a tabela no banco usada para comparação o padrão é SX3EXPZZXX, onde ZZ é a empresa e XX a filial, e grava as informações na tabela conforme estrutura levantada no programa XMLAJ005. 
XMLAJ007 - Exporta os dados da tabela integradora para o Auditto.
XMLAU004	Gera a tabela com os registros de integração da SX3, caso não foi alterado ele não alterará nada.
XMLAU005	Gera a tabela de cabeçalho e item com os registros de integração.
