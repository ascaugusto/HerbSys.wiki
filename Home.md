# TRABALHO INTEGRADO: HerbSys

Trabalho desenvolvido durante as disciplinas de:
- Engenharia de Software, 
- Projeto de Sistemas

**INTEGRANTES DO GRUPO:** 
- Augusto Santos Coelho 
- Wagner Colombo Dias
        
# Sumário

#Gerência de Requisitos

## 1	Motivação e Propósito do Sistema 

Trabalhando com a venda de produtos Herbalife com um número elevado de fluxos de entrada de saídas de produtos através das vendas realizadas o cliente tem a dificuldade de organizar todos seus clientes, produtos Herbalife e as vendas realizadas.
Nosso produto consiste em oferecer a automação com cadastro e controle de seus clientes, produtos em que a Herbalife oferece e as vendas realizadas para seu controle financeiro. 
Nosso produto pode ser expansível para possível geração de relatórios de vendas. Como por exemplo um relatório dos produtos mais vendidos em um determinado mês.
O 


## 2	Personas

Pai do Wagner - Representante de Herbalife com uma quantidade razoável de clientes assim ele decidiu automatizar seu controle de clientes, produtos e vendas. Pai do Wagner futuramente pode necessitar de um relatório referente as suas vendas para identificar produtos mais vendidos ou clientes que mais compram.

## 3	Minimundo 

Um representante de vendas Herbalife deseja ter um sistema para gerenciar seu negócio. O sistema deve permitir que o seu usuário cadastre, visualize, altere e remova o seus clientes Herbalife no banco de dados. De seus Clientes cadastrados deseja-se saber: CPF/CNPJ(ID), nome, endereço(CEP,Rua,Bairro,Cidade) e telefone. 
O sistema também deverá permitir que o seu usuário cadastre, visualize, altere e remova o seus produtos Herbalife no banco de dados. De seus Produtos cadastrados deseja-se saber: Nome, valor de custo e valor de venda. 
O sistema também deverá permitir que o seu usuário cadastre, visualize, altere e remova as vendas realizadas no banco de dados. De suas Vendas cadastradas deseja-se saber: Cliente, Produtos e Valor total.
O sistema também deverá permitir que o seu usuário gere relatórios estatísticos referentes a venda e tenha opção de imprimi-los. Dos relatórios gerados deseja-se saber: Período, Clientes e Produtos.

## 4	Requisitos de Usuários
### 4.1	Requisitos Funcionais (Histórias de Usuário)

| ID | Categoria | História de Usuário | Importância | MosCoW | Estimativa |
| --- | --- | --- | --- | --- | --- |
| RF01 | Cadastro de dados | EU, COMO  USUÁRIO DO HERBSYS, QUERO INSERIR/ALTERAR/REMOVER TODOS MEUS CLIENTES HERBALIFE, PARA QUE EU POSSA TER UM CONTROLE E O REGISTRO DOS MESMOS.|35| Must| 1 |
| RF02 | Cadastro de dados | EU, COMO  USUÁRIO DO HERBSYS, QUERO INSERIR/ALTERAR/REMOVER TODOS MEUS PRODUTOS HERBALIFE, PARA QUE EU POSSA TER UM CONTROLE E O REGISTRO DOS MESMOS.| 35| Must | 2 |
| RF03 | Cadastro de dados | EU, COMO  USUÁRIO DO HERBSYS, QUERO INSERIR/ALTERAR/REMOVER TODAS MINHAS VENDAS HERBALIFE, PARA QUE EU POSSA TER UM CONTROLE E O REGISTRO DOS MESMOS.| 35| Must | 3 |
| RF04 | Cadastro de dados | EU, COMO  USUÁRIO DO HERBSYS, QUERO GERAR RELATÓRIO DE  MINHAS VENDAS HERBALIFE POR PERÍODO, PARA QUE EU POSSA TER UM LEVANTAMENTO DE MINHAS VENDAS.| 35| Should | 4 |


### 4.2	Requisitos Não Funcionais
| ID | Descrição | MosCoW |Histórias relacionadas |
| --- | --- | --- | --- |
| RNF01 | Deve ser possível utilizar o sistema mesmo sem conexão com a internet.| Must| - |
| RNF02 | A entrada de dados de cadastrar clientes pelo usuário deverá ser realizada em no máximo 30 segundos.|Must|RF01|
| RNF03 | O tempo de resposta de cadastrar um cliente dever ser de no máximo 2 segundos a partir da entrada correta de dados.| Should |RF01 e RF02|
| RNF04 |A entrada de dados de cadastrar produtos pelo usuário deverá ser realizada em no máximo 30 segundos.| Must |RF01|
| RNF05 |O tempo de resposta de cadastrar um produto dever ser de no máximo 2 segundos a partir da entrada correta de dados.| Should |RF03 e RF04|
| RNF06 |A entrada de dados de registro de uma venda pelo usuário deverá ser realizada em no máximo 60 segundos.| Must |RF01|
| RNF07 |O tempo de resposta de registro de uma venda dever ser de no máximo 2 segundos a partir da entrada correta de dados.| Should |RF05 e RF06|

### 4.3	Regras de Negócio

| ID | Descrição | MosCoW |Histórias relacionadas |
| --- | --- | --- | --- |
| RN01 | O sistema deve inserir/alterar/remover os clientes na base de dados| Must |RF01|
| RN02 | O sistema deve inserir/alterar/remover os produtos na base de dados| Must |RF02|
| RN03 | O sistema deve inserir/alterar/remover as vendas na base de dados| Must |RF03|
| RN04 | O sistema deve gerar relatório de vendas na base de dados| Should |RF04|

# Desenvolvimento do Sistema
## 1.    Análise de Sistemas:
### 1.1  Subsistemas
O HerbSys contém um SubSistema(ControleHerbsys) que é responsável por todo o CRUD de clientes, produtos e vendas e  pelo serviço de geração de relatórios de vendas.

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/SubSistema.jpg?raw=true "Modelo Conceitual")

### 1.2  Modelagem de Casos de uso 

Nome
Incluir Venda


Descrição
Inclui no sistema os dados de uma nova venda realizada


Fluxo Básico
1. O distribuidor seleciona a opção "Nova Venda"
2. O sistema exibe o formulário para entrada dos dados da nova venda
3. O distribuidor informa o nome do cliente
4. Os produtos da venda são informados 
	4.1 O distribuidor informa a lista de produtos da venda
	4.2 Para cada produto da lista o distribuidor informa a quantidade daquele produto
5. O distribuidor informa a data da venda
6. O distribuidor pressiona o botão "Cadastrar Venda"
7. Os dados são validados
8. Uma mensagem é exibida informando que a venda foi cadastrada com sucesso
9. O caso de uso é encerrado


Fluxos Alternativos
(A1) Alternativo ao passo 7 - Cliente não cadastrado
1.a O sistema exibe uma mensagem informando que o usuário não está cadastrado
1.b O caso de uso é encerrado

(A2) Alternativo ao passo 7 - Produto não cadastrado
2.a O sistema exibe uma mensagem informando que o usuário não está cadastrado
2.b O sistema retorna ao passo 4.2

(A3) Alternativo ao passo 7 - Data inválida
3.a O sistema exibe uma mensagem informando que os data é invalida
3.b O sistema retorna ao passo 5

(A4) Alternativo ao passo 7 - Quantidade de produto inválida
4.a O sistema exibe uma mensagem informando que para o produto selecionado não existe a quintidade informada em estoque
4.b O sistema retorna ao passo 4.2

(A5) Alternativo a qualquer passo - Cancelar inclusão de venda
5.a O distribuidor clica no botão "Cancelar nova venda"
5.b O sistema exibe uma mensagem para que o distribuidor confirme que a inclusão da venda deve ser cancelada ou não
5.c O distribuidor clica na opção "sim"
5.d O caso de uso é encerrado

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/useCase.jpg?raw=true "Modelo Conceitual")

O Distruibuidor(Usuáro) mantém o cliente e o produto. O Distruibuidor(Usuário) cadastra uma compra ou uma venda. O 
Distruibuidor(Usuário) consulta uma compra ou uma venda e pode gerar relatório de compras ou de uma vendas em um determinado período. 
### 1.3  Modelagem Estrutural (Modelo Conceitual)
Diagrama de Classe(Model)  
![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/DiagramClasseModel.jpg?raw=true "Modelo Conceitual")
### 1.4  Modelagem Comportamental
inserir principais diagramas comportamentais da análise (principalmente, estados)
### 1.5  Dicionário de Dados
   FormPrincipal: Classe referente a tela principal do HerbSys
   FormCadastroCliente:  Classe referente a tela de formulário de cadastro de cliente.
   DataController: Entidade responsável por controlar o as requisições das telas a base de dados
   FormController: Entidade responsável por controlar as trocas de Telas.
   DadosCliente: Estrutura que contém as informações relativas ao cliente.
        cpf_cnpj: Dado de cadastro do cliente.
        nome: Dado de cadastro do cliente.
        endereco: Dado de cadastro do cliente.
        bairro: Dado de cadastro do cliente.
        cep: Dado de cadastro do cliente.
        cidade: Dado de cadastro do cliente.
        uf: Dado de cadastro do cliente.
        telefone: Dado de cadastro do cliente.
   Venda: Estrutura que contém as informações da venda.
        data: Dado de cadastro da venda.
        valor:  Dado de cadastro da venda.
   Produto: Estrutura que contém as informações do Produto
        nome: Dados de cadastro do produto.
        valor: Dado de cadastro do produto.
   ClienteBD: Entidade responsável por acessar a base de dados do cliente.
   VendaBD: Entidade responsável por acessar a base de dados da venda.
   ProdutoBD: Entidade responsável por acessar a base de dados do produto.
        
## 2.    Projeto de Sistemas:
### 2.1  Projeto Arquitetural 
#### 2.1.1   Plataforma de Implementação e Tecnologias
Foi utilizada a linguagem de programação C#: Uma linguagem de fácil entendimento e intuitividade. Possui um ótimo IDE.
Foi utulizada a base de dados SQLite: Sistema requer uma pequena quantidade de dados estará disponível na máquina do cliente sem precisar estar em um servidor online.

#### 2.1.2   Atributos de Qualidade e Táticas
 CATEGORIAS | RNF'S | TÁTICAS | 
| --- | --- | --- |
| Facilidade de Operação |RNF02, RNF04, RNF06| Prover ao usuário a capacidade de entrar com comandos que permitam operar o sistema de modo mais eficiente. Para tal, as interfaces do sistema devem permitir, sempre que possível, um design de entendimento rápido e direto para que o usuário já insira suas informações. | 
| Eficiência de Tempo|RNF03, RNF05, RNF07| Prover melhorias e otimização no código fonte para tal. |

#### 2.1.3   Arquitetura de Software
Diagrama de Arquitetura.

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/Archtecture_Diagram.jpg?raw=true "Modelo Conceitual")

O projeto será implementado utilizando a arquitetura MVC, uma forma de dividir a aplicação em 3 partes: Modelo, Visão e Controlador. 
Existe um controlador de IU e um controla dor de 
O usuário interage com a camada de visão(View) e os controlador de IU(FormController) é responsável por controlar os eventos de trocas de interfaces de usuário já o controlador de entradas(DataController) controla os eventos de entrada. Os controladores não tem conhecimento com a visão ele apenas tem uma "ligação" para que ele envie apenas o necessário dependendo do evento e fazendo ligação com o Modelo(Model). O modelo valida e aplica as regras de negócios e faz a persistência no Banco de Dados.

### 2.2. Projeto Detalhado
#### 2.2.1.   Projeto da Lógica de Negócio
##### Projeto do Domínio
![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/ClassDiagram.jpg?raw=true "Modelo Conceitual")
##### Projeto da Aplicação
![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/useCase.jpg?raw=true "Modelo Conceitual")

####Diagrama de Sequência
Registrar Venda:
![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/Sequencia.jpg?raw=true "Modelo Conceitual")

#### 2.2.2.  Projeto da Interface com Usuário
##### Projeto da Visão
Diagrama de Visão:
![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/DiagramaVisao.jpg?raw=true "Modelo Conceitual")

Diagrama de Classes:

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/ClassDiagram.jpg?raw=true "Modelo Conceitual")

Tela principal:

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/TelaPrincipal.jpg?raw=true "Modelo Conceitual")

Tela de cadastro de clientes:

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/TelaCadastrarUsuario.jpg?raw=true "Modelo Conceitual")

Tela de Cadastro de Produtos:

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/FormCadastraProduto.jpg?raw=true "Modelo Conceitual")

Tela de Registro de Vendas:

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/TelaRegistrarVenda.jpg?raw=true "Modelo Conceitual")

##### Projeto da Interação Humana
Diagrama de Navegação:

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/DiagramaNavegação.jpg?raw=true "Modelo Conceitual")

#### 2.2.3.  Projeto da Persistência de Dados

Diagrama de Persistência:

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/persistencia.jpg?raw=true "Modelo Conceitual")

#### 2.4.   Padrões
##### Padrões Arquiteturais
##### Padrões de Projeto

No diagrama abaixo é destacado o padrão MVC que organiza o código fonte do sistema e auxilia futuras manutenções ou mudanças de IU sem afetar a regra de negócio do sistema.

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/ClassDiagram.jpg?raw=true "Modelo Conceitual")


O padrão foi utilizado para resolver o problema de organização e manutenção.

# Gestão de Configuração
## 1.    Metodologia
1.1 Git
Para controle de Versionamento do código foi utilizado o Git mais especificamento o GitHub, quem nunca ouviu falar ou utilizou segue o link para o seu "Hello World" tutorial https://guides.github.com/activities/hello-world/.
O git permite que você trabalhe e desenvolva em equipe em qualquer máquina sem que altere ou atrapalhe suas versões anteriores assim permitindo que ao final a funcionalidade nova seja agregada ao sistema através de um merge.
Você cria um repositório Master onde irá ficar a sua versão final e funcionando e cria branches que virá com o master clonado para que você possa fazer suas alterações ou adicionar funcionalidades novas.
Após realizar o commit você da o comando git push e o git faz o merge das modificações.
Ao trabalhar em outra máquina você da o comando git clone para clonar o repositório ou um git pull para atualizar a sua versão.

## 2.    Arquitetura
Utilização do Git para versionamento como ferramenta central de controle de arquitetura.
Utilizamos o Travis sincronizado com o Repositório do GitHub como ferramenta de teste e deploy.
Utilizamos o Sonar para realizar o teste de qualidade de código.

## 3.    Integração Contínua e Delivery Contínua
Utilizamos um SCRUM para desenvolvimento e entrega de funcionalidades separadamente. 
Cada entrega de funcionalidade seria um Sprint de desenvolvimento, teste e implementação.

# Gestão de Projetos
## 1.    Project Model Canvas (PMC)

Visão geral do projeto através do Modelo Canvas.

![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/CanvasHerbSys.jpg?raw=true "Modelo Conceitual")


# Gerência de Qualidade

## 1.    Métricas de qualidade 
Clareza do código, que consiste em um código bem feito utilizando de padrões que no nosso caso foi utilizado o MVC e clean code para que o código seja lido como uma prosa deixando clara a intenção do autor, mas cheia de abstrações e linhas de controle diretas.

## 2.    Classes de equivalência e particionamento de equivalência 
defina as classes de equivalências para as métricas de qualidade. 

## 3.    Medição 
Todas as funcionalidade (casos de uso) deverão ter implementação BDD através da utilização da linguagem Gherkin utilizada pelo Cucumber e Specflow.
## 4.    Testes
Utilizamos a Ferramenta Specflow que adapta o Cucumber do java para o C#. Este framework permite que nós escrevamos cenários de acordo com a metodologia BDD, e auxilia na criação e implementação de funções que implementem os testes nessa paradigma.
## 5.    Cenário de Teste
![Alt text](https://github.com/ascaugusto/HerbSys/blob/master/BDD_CadastraCliente.jpg?raw=true "Modelo Conceitual")
## 6.    Histórico  
O grupo deve apresentar a evolução da qualidade dos itens ao longo das entregas, ou seja, em outras palavras, o grupo deve apresentar o histórico de evolução da qualidade dos artefatos de software e discursar o motivo da evolução.

# Diário de Bordo
Semana 1
A priori veio a decisão de qual produto iriamos desenvolver, gostaria de ter pegado o sistema relacionado ao surf porém como não poderia me dedicar totalmente ao projeto devido a trabalho e o mesmo contém um cliente real não que o nosso também não tenho que no caso é o Pai do Wagner que faz parte do grupo mas isso traz uma certa maleabilidade então decidimos desenvolver um sistema de cadastro de clientes, produtos e relatório de vendas para Herbalife.

Semana 2
Foi o levantamento de requisito realizado pelo Wagner em que o mesmo questionou ao seu pai o que o mesmo deseja que o sistema realiza-se. Devido a pouca experiencia do seu Pai tomamos praticamente todas as decisões de como vai ser o sistema.

Semana 3
Decidimos que iriamos implementar na linguagem C# pois Wagner tem uma experiencia pois trabalha com essa tecnologia e a mesma é semelhante a Java linguagem em que o Augusto também tem experiencia. Começamos a desenvolver o crude e pensar nas regras de negócio do sistema.

Semana 4
Começamos a desenvolver o cadastro de clientes. Desenvolvemos as telas e a relação da tela de cadastro de cliente com a Tela principal.

Semana 5
Implementamos o banco de dados que no caso foi o SQLite pois nos atendeu perfeitamente. Conseguimos inserir clientes na base de dados.

Semana 6 
Criamos os TDDs situações de entradas permitidas para o cadastro de cliente. CPF/CNPJ preenchidos, Validação de CEP.

Semana 7
Tentamos implementar o SPECFLOW de teste TDD porém não conseguimos rodar. Apenas fizemos as situações de validação.

Semana 8 
Começamos a implementar o sonar para medir a qualidade do código. Implementamos o Travis para conseguir rodar o Sonar.

Semana 9 
Tentamos implementar o sonar... Não conseguimos pois não conseguimos fazer o travis funcionar. Porém o travis está sincronizado com o repositório do GitHub.

Semana 9 
Implementação das telas de cadastrar produto e registrar vendas.
Implementado relacionamento entre as telas.

Semana 10 
