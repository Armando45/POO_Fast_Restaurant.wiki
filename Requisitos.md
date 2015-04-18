# Requisitos

Nessa fase deveremos elucidar os requisitos do sistema, definindo o mínimo necessário para fazer com que o projeto possa ser utilizado por qualquer usuário.

* Linguagem de programação – Java, HTML

* Bando de dados – MySQL

* Configurações do Ambiente Servidor – MySQL Server (Apache Tomcat)

* Drivers - Driver JDBC/MySQL

O programa será escrito utilizando principalmente Java para a criação de classes e seus métodos, HTML para a interação com browser, MySQL para a construção do banco de dados que irá interagir com os smartphones.

2.1.	Requisitos Funcionais

*		RF001: Cadastramento dos dados pessoais dos clientes ;
*	RF002:  Baixa automática do estoque quando da venda de um produto;
*	RF003: Relatórios gerenciais ;
*	RF004: Autenticação por meio de login ;
*	RF005: Cada pedido deve ser associado a um identificador único, tendo mais informações como número da   mesa, o pedido em si (alimentos, bebidas, petiscos) e o preço total.; 
*	RF006: O usuário é capaz de buscar todo produto inicial do BD.
*	RF007: O sistema prover  de um grid para a visualização de imagens. Este grid poderia ser ativado ou desativado.
*	RF008: Na criação de um login, será possível definir dados como o nome do funcionário, contato(telefone, e-mail), endereço, documentação (CPF, identidade) e a possibilidade de habilitar uma função no programa de calcular uma comissão estabelecida pelo ADM no momento da criação do login sobre o que o funcionário vender. 
*	RF009: Ao realizar um login será possível ver uma tela com várias opções. Haverá duas abas, uma para realizar pedidos e outra que servirá como o cardápio virtual para checar os preços sem a necessidade de criar um pedido.



2.2.	Requisitos Não-Funcionais

*	RNF001: Externo: o sistema não deverá revelar aos operadores nenhuma informação pessoal sobre os clientes;
*	RNF002: Usabilidade: o sistema é rápido e intuitivo;
*	RNF003: O banco de dados do estoque deve ser atualizado em tempo real;
*	RNF004: O sistema trabalha com moeda brasileira;
*	RNF005: O sistema será operado em ambiente Android;
*	RNF006: O tempo de resposta está a baixo de 7 segundos;
*	RNF007: Apenas funcionários com permissão poderão ter acesso a base de dados.
*	RNF008: No menu do cardápio é possível ver mais informações sobre o prato desejado, como ingredientes, descrição do prato e preço.
*	RNF009: Não deve revelar aos operadores todos os dados pessoais do cliente;
*	RNF010: Uma conta de ADM principal, que poderá criar e deletar logins (funcionários);
*	RNF011: Só a conta ADM terá permissão para adicionar produtos ao programa (Bebidas, petiscos, pratos, etc).
*	RNF012: Deve ser atrativo, simples e harmonioso para seus usuários e operadores.
