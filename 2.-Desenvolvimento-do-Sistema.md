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