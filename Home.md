Neste tutorial mostrarei como funciona os programas do Projeto Protheus & Auditto, para facilitar o entendimento da equipe de desenvolvimento do produto.

Programas genéricos:

* GENAU001 - Gera ou/e retorna o valor da SX6 conforme os parâmetros:
	@param cPar, character, Nome do parâmetro.
	@param cTp, character, Tipo do parâmetro.
	@param cDesc, character, Descrição
	@param xVal, variável, Valor default
	@param lExc, boolean, Filial exclusiva ? 
	@return xRet, conteúdo do parâmetro.

* GENMU001 - Trata erro de execauto e retorna a mensagem em uma variável string.
* GENMU002 - Put em SX6 e na variável de memória para atualizar o SuperGetMV.
	@param cVar, character, variável da SX6
	@param xVal, qualquer tipo, conteudo da SX6

* GENMU003 - Programa para execução de querys e retorno do alias.
	@param cQry, character, query a ser executada.
	@return cAli, character, retorna o alias aberto.

* GENMU004 - Fecha o alias caso exista.
	@param cAli, character, alias.

* Fluxo de Programas de Instalação:

   ![](https://github.com/fabinajm/protheusAuditto/blob/master/001.Instala%C3%A7%C3%A3o.png)

* Fluxo de Programas de Cadastros:

   ![](https://github.com/fabinajm/protheusAuditto/blob/master/003.Cadastros.png)

* Fluxo de Programas de NFE:

   ![](https://github.com/fabinajm/protheusAuditto/blob/master/002.NFE.png)

