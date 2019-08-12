Neste tutorial mostrarei como funciona os programas do Projeto Protheus & Auditto, para facilitar o entendimento da equipe de desenvolvimento do produto.

Programas genéricos:

* GENAU001 - Gera ou/e retorna o valor da SX6 conforme os parâmetros:
	@param cPar, character, Nome do parâmetro.
	@param cTp, character, Tipo do parâmetro.
	@param cDesc, character, Descrição
	@param xVal, variável, Valor default
	@param lExc, boolean, Filial exclusiva ? 
	@return xRet, conteúdo do parâmetro.

* GENAU002 - Cria a tabela no banco, podendo ser temporária ou não, conforme parâmetros passados.
    aTbCriar:

            1 - Nome da Tabela;
            2 - Temporária ? .T. para Sim e .F. para não
            3 - Array de Estrutura: aadd(aStr,{"NOME DO CAMPO","TIPO DO CAMPO",TAMANHO,DECIMAL})
            4 - Array de Indice: aadd(aInd,"CAMPO1+CAMPO2") ---> não obrigatório

    @param aTbCriar, array, conforme descrição da funcção.
    @return lOk, boolean, .T. - processado com sucesso?
    @example

        aStruct  := {}
        aadd(aStruct,{"TAB"   ,"C",008,0})
        aadd(aStruct,{"TIT"   ,"C",250,0})
        aadd(aStruct,{"TIPO"  ,"C",003,0})

        aIndex := {}
        aadd(aIndex,"TAB")
        aadd(aIndex,"TAB+TIPO")

        aadd(aTbCriar,{ cTbDadCb, .F., aStruct, aIndex } )

        U_GENAU002(aTbCriar)

* GENAU003 - Executa os pontos de entrada conforme cadastro e conforme atualização do mesmo.
    Existe uma API que retorna os pontos para cada cadastro.

    Caso a chamada esteja em um While, recomenda-se criar a variável aPtos como private na primeira stack.
    Private aPtos := {}

    Criando a variável você não sobrecarrega a chamada da API.

    @param cTab, character, tabela que está sendo atualizada.
    @param nOp, numeric, código da operação 3 para inclusão, 4 para alteração e 5 para exclusão.
    @param cMens, character, preenche para captação de mensagem de erro.
    @example

            Local cMens := ""

            lOk := U_GENAU003("SF4",3,@cMens)

            If ! lOk
                ConOut(cMens)
            EndIf

* GENMU001 - Trata erro de execauto e retorna a mensagem em uma variável string.
* GENMU002 - Put em SX6 e na variável de memória para atualizar o SuperGetMV.
	@param cVar, character, variável da SX6
	@param xVal, qualquer tipo, conteudo da SX6

* GENMU003 - Programa para execução de querys e retorno do alias.
	@param cQry, character, query a ser executada.
	@return cAli, character, retorna o alias aberto.

* GENMU004 - Fecha o alias caso exista.
	@param cAli, character, alias.

* GENMU004 - Retorna a data no padrão ano-mês-dia separado por traço.
	@param lTime, boolean, .T. retorna a hora junto.
	@return cRet, data com hora dependendo do parâmetro

* Fluxo de Programas de Instalação:

   ![](https://github.com/fabinajm/protheusAuditto/blob/master/001.Instala%C3%A7%C3%A3o.png)

* Fluxo de Programas de Cadastros:

   ![](https://github.com/fabinajm/protheusAuditto/blob/master/003.Cadastros.png)

* Fluxo de Programas de NFE:

   ![](https://github.com/fabinajm/protheusAuditto/blob/master/002.NFE.png)

