A instalação do produto, busca pelas apis de configuração os dados de dicionários de dados a serem criados no cliente, ele é responsável por criar a SX2, SIX, SX3 e SX6 com o código das tabelas informadas na tela de parâmetros do programa.

Como funciona os fontes:

* XMLAM001.prw - Tela de instalação, parâmetros de preenchimento do cliente, chamada via programa inicial, é preciso criar o ponto de entrada XMLPU001 antes de executar essa rotina, também é preciso ter usuário e senha para acesso na api.

* XMLAU001.prw - Baixa os dicionários da API, caso ocorra algum erro de conexão, autenticação, etc, ele retorna esse erro para a tela, para demonstração das informações.

* XMLAU002.prw - Ele atualiza os dados no dicionário, ou seja, os dados baixados no XMLAU001 são gravados nos dicionários.
