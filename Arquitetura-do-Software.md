Esta página contempla as informações pertinentes à arquitetura do software.

## Visão Geral
![arq1](https://user-images.githubusercontent.com/56311925/158916482-7479f26b-e489-4e25-a7b8-4ec8603e5330.png)

O Fashion Shop utiliza o padrão de arquitetura em Camadas, onde cada camada fornece um conjunto de serviços. Cada camada apenas solicita serviços da camada inferior e fornece serviços para a camada superior, possibilitando assim um desenvolvimento incremental. As camadas são a de Visualização ou Apresentação, a camada Lógica ou de Negócio e a camada de Dados. As três camadas se organizam como mostrado na figura acima e serão descritas de forma mais detalhada a seguir.

O sistema também se comunicará com uma API de pagamentos chama Stripe, para receber pagamentos e gerenciar essa operação.

## Detalhamento dos módulos
### Camada de Visualização
![Módulos da Camada de Visualização](https://user-images.githubusercontent.com/32960040/158610848-e1ad1881-10f2-46d8-809b-ecf02463066a.png)

Esta camada se encarrega da apresentação visual de dados e elementos e é divida em quatro módulos:
1. Navegação: subdividido em Página Inicial, Filtragem e Chat. A Filtragem relaciona-se a busca de produtos específicos, enquanto o Chat é um componente destinado á comunicação do Cliente com a Loja.
2. Conta: subdividido em Cadastro e Login, é responsável pelo gerenciamento dos usuários no sistema.
3. Produto: subdividido em Compra, Carrinho e Pagamento. A parte de Carrinho engloba não apenas a visualização de produtos selecionados, como também o fechamento da compra, destinado à parte de Pagamento, que é um serviço externo.
4. Administração: subdividido em Gestão de Transações e Gestão de Produtos, é o módulo responsável por prover uma visualização específica destinada apenas a pessoas autorizadas para tal.

### Camada de Lógica
![Módulos da Camada de Lógica](https://user-images.githubusercontent.com/32960040/158610948-24a8761b-a405-4410-a96f-b907aeb0a759.png)

Os módulos dessa camada representam as classes da aplicação. Cada um deles é responsável por uma lógica específica, sendo então combinados para a formação de uma estrutura lógica maior, responsável for fazer a comunicação para as outras duas camadas.

### Camada de Dados
Esta camada consiste na persistência e no gerenciamento dos dados em um banco de dados, composto por tabelas e relacionamentos. 

### Padrões de Projeto
Na camada de visualização, será utilizado o padrão comportamental **State**, nativo da biblioteca React, que pode alterar elementos da interface conforme determinados estados internos são alterados.
Na camada de lógica, o padrão utilizado será o **Facade**, com o framework Express, que fornece uma interface mais simples para lidar com funcionalidades mais complexas da tecnologia NodeJS.

## Diagrama de implantação
![Diagrama drawio](https://user-images.githubusercontent.com/35118969/158704403-c0c1456c-7c3d-4d32-8be4-dc976d6d205a.png)

1. O usuário informa a url do site que inicia uma conexão com o servidor em que o Front-End está.
2. Recebendo essa requisição, o servidor então inicia uma conexão API REST com o servidor Back-End.
3. O servidor Back-End recebe a requisição do Front e inicia contato com o Banco de Dados (MongoDB/ATLAS) na nuvem.
5. Os dados são retornados para o cliente através de 3, 2 e 1.
## Definição Tecnológica

O projeto irá utilizar as seguintes tecnologias para implementação:


|             |      tecnologia  |  linguagem/meio |
|----------   |:-------------:   |------:          |
| Frontend    |     React        |   JavaScript    |
| Backend     |     NodeJs       |  JavaScript     |
| Database    | mongoDB/RealTime |   NoSQL/ORM     |

Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:

- Visual Studio Code: editor de código-fonte;
- Stripe: API para integrar pagamentos a plataforma;
- Heroku: Servidor para implantação da API;
- Firebase: Fornece um serviço de database chamado realtime para criação de sockets para desenvolver um serviço de troca de mensagens.
- Github Pages: Servidor para implantação da versão Web

Motivações para escolha tecnológica: 
- React: Ferramenta amplamente utilizada e com diversos componentes de e-commerce prontos que auxiliarão no desenvolvimento do projeto.
- NodeJs: Ampla comunidade e integração rápida com ferramentas como o express que resolverão a parte de criação da API e que ao mesmo tempo proporciona outras ferramentas como o axios que auxiliam para o consumo de outras API's como a do stripe, ademais, possui uma biblioteca criada pela Google para integrar com o firebase. 
- MongoDB: Banco não relacional rápido, com fácil implementação utilizando ORM que, por sua vez, pode armazenar dados e escalar rapidamente, permitindo a inserção de objetos com agilidade.
- RealTime: Serviço de banco de dados rápido e com conexão por socket provido pela biblioteca disponibilizada pela google do firebase para o NodeJs.