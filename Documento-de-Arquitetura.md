# Documento de Arquitetura

## Representação Arquitetural

A aplicação será codificada em camadas e utilizará o modelo MVC (Model-View-Controller). Desta forma, alterações feitas no layout não afetarão a manipulação de dados e estes poderão ser reorganizados sem alterar aquele.

![](https://camo.githubusercontent.com/fb8ea46e4e1101ac6e4d38fce8207b88c130d7b5/687474703a2f2f696d616765736861636b2e636f6d2f612f696d673932332f313832382f4d57764461782e706e67)

* Model: É responsável pelo armazenamento dos dados, assim como sua validação e manipulação.
* View: A camada de interação com o usuário e também de exibição de dados.
* Controller: É responsável por receber todas as requisições do usuário. Seus métodos, chamados actions, são responsáveis pela página, controlando qual model usar e qual view mostrar ao usuário.

## Metas e Restrições da Arquitetura
A aplicação web a ser desenvolvida possuirá as seguintes restrições de arquitetura:

1. Linguagem e Framework: a linguagem utilizada será o Ruby (versão 2.4.2) e o framework o Rails (versão 5.2).
1. Persistência de dados: o banco de dados utilizado será o PostGres (versão 9.6), que é relacional. Nele serão mantidos tanto os dados dos usuários como os dados utilizados por estes.
1. Rede: a aplicação só poderá ser utilizada se houver acesso à internet e ficará disponível através de um domínio público.
1. Disponibilidade: deverá ser evitado ao máximo que o sistema esteja fora do ar e garantir que, no caso de quedas, estas durem o menor tempo possível. Assim, a manutenção do sistema deverá ser feita em horários que costumam ter menor fluxo de usuários.
1. Comunicação com o usuário: A interface utilizada deverá ser simples e de fácil acesso ao usuário. A mesma deverá se comportar adequadamente independente da forma de acesso: através de um computador, celular ou tablet.
1. Organização: a aplicação deverá disponibilizar um sistema de consulta de horários de monitoria disponibilizados pelo monitor de cada disciplina bem como realizar um agendamento para a mesma.
1. Os desenvolvedores utlizarão uma máquina virtual padrão para todos que rodará tanto em um ambiente Windows, Linux e Mac. Essa máquina virtual está prepara com a linguagem Ruby e o framework Rais.
1. Para diminuir configurações locais será utilizado o banco de dados SQLite na fase de desenvolvimento e somente na implementação em produção que o banco será mudado para o PostGres.
1. O sistema será publicado na nuvem disponibilizado pela plataforma Heroku.