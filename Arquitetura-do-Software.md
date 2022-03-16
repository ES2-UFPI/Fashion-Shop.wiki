Esta página contempla as informações pertinentes à arquitetura do software.

## Visão Geral

## Detalhamento dos módulos
### Camada de Visualização
Esta camada se encarrega da apresentação visual de dados e elementos e é divida em quatro módulos:
1. Navegação: subdividido em Página Inicial, Filtragem e Chat. A Filtragem relaciona-se a busca de produtos específicos, enquanto o Chat é um componente destinado á comunicação do Cliente com a Loja.
2. Conta: subdividido em Cadastro e Login, é responsável pelo gerenciamento dos usuários no sistema.
3. Produto: subdividido em Compra, Carrinho e Pagamento. A parte de Carrinho engloba não apenas a visualização de produtos selecionados, como também o fechamento da compra, destinado à parte de Pagamento, que é um serviço externo.
4. Administração: subdividido em Gestão de Transações e Gestão de Produtos, é o módulo responsável por prover uma visualização específica destinada apenas a pessoas autorizadas para tal.

### Camada de Lógica
Os módulos dessa camada representam as classes da aplicação. Cada um deles é responsável por uma lógica específica, sendo então combinados para a formação de uma estrutura lógica maior, responsável for fazer a comunicação para as outras duas camadas.

### Camada de Dados
Esta camada consiste na persistência e no gerenciamento dos dados em um banco de dados, composto por tabelas e relacionamentos. 

## Diagrama de implantação

## Definição Tecnológica
