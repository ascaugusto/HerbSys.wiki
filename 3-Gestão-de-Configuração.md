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

