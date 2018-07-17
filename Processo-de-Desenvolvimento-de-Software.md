* O PDS do software será dividido em 9 disciplinas do **RUP** alocadas em ciclos de iteração de 15 dias baseados em **Scrum**.
* As disciplinas são: _Modelagem de Negócios, Requisitos, Análise e Projeto, Implementação, Testes, Implantação, Gerência de Configuração, Gerência de Projeto e Ambiente_.
* Os conceitos Scrum utilizados serão: _Product Backlog, Sprint Backlog, Reunião de início da sprint, Reuniões diárias, Reunião de encerramento da sprint_.

> **Observações**
> * As atividades desta seção serão desempenhadas pelo time.
> * Todos os templates estão contidos na pasta do drive "PROJETO DEPS" compartilhada com os membros do time.

# Fluxograma do PDS
[Visualize o fluxograma do PDS](https://drive.google.com/open?id=1e6VmRIebEj7axCmSuujtRlGRYJN-STdRYzhZHBd6mMs)

# Atividades do PDS por Disciplina do RUP

### [GERÊNCIA DE PROJETO](https://github.com/talithamedeiros/MonitoriaSI/wiki/Gerenciamento-do-Projeto)

### [AMBIENTE](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Home)

###  MODELAGEM DE NEGÓCIOS

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Elaborar User Stories          |Durante a pré-release do projeto     |Elaborar de acordo com [template de User Stories](https://docs.google.com/document/d/1DARONJzpQ6sA9K893-V75Yu_X0zox0g7jHeAuP_pT_o/edit?usp=sharing) disponível na pasta do projeto no Google Drive    | Especificador           |
|Refinar User Stories	|Durante a pré-release do projeto	|Documentar nas User Stories os critérios de aceitação ao nível do negócio detalhando o comportamento e restrições| Especificador|


### REQUISITOS

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Elaborar product backlog       |Após o refinamento das User Stories |Colocar cada requisito como uma atividade no projeto "Product Backlog" do Workspace "DEPS" da ferramenta [Asana](https://app.asana.com/0/633884533601782/list)    | Gerente           |
|Priorizar itens do product backlog       |Após reunião de início da Sprint |Colocar a TAG "Prioridade" em ordem de maior prioridade para menor no projeto "Product Backlog" do Workspace "DEPS" da ferramenta [Asana](https://app.asana.com/0/633884533601782/list)     | Time          |
|Documentar sprint backlog       |Após priorização de itens do PB |Colocar cada requisito como uma atividade no projeto "Sprint Backlog" do Workspace "DEPS" da ferramenta [Asana](https://app.asana.com/0/633884533601777/list) em ordem de maior prioridade para menor; Colocar como uma Issue no GITHUB, seguir a formatação do [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão)    | Gerente           |
|Estimar Tempo       |Após seleção do Sprint Backlog | Realizar estimativa com o time através de Planning Poker, justificando quando houver valores discrepantes    | Time           |


### ANÁLISE E PROJETO

|Atividade                      |Quando                               |Como                  | Responsável   |
|-------------------------------|-------------------------------------|----------------------|---------------|
|Elaborar diagrama ER           |Após a elaboração do Product Backlog |Elaborar diagrama com a ferramenta DB Designer | Especificador        |
|Elaborar diagrama de classe    |Após elaborar diagrama ER            |Elaborar diagrama com a ferramenta Astah Community | Especificador          |
|Elaborar arquitetura	|Aṕos modelagem e análise | Descrever linguagens/tecnologias que serão usadas para sustentar o sistema em produção econtrando as justificativas necessárias para utilização das mesmas | Gerente de Configuração   |


### IMPLEMENTAÇÃO

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Codificar requisitos           |Após a equipe estimar o tempo dos requisitos |Ver o [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"     | Desenvolvedor           |
|Codificar em pares  |  Dificuldades em codificar requisitos individualmente | Programadores devem se reunir em pares e codificar o requisito juntos | Desenvolvedor |
|Submeter alteração           |Após testar requisito codificado      | Subir alteração para repositório, ver o [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"            |Desenvolvedor |


### TESTES

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Elaborar roteiro de testes     |Após Documentar sprint backlog       |Elaborar de acordo com template de [Roteiro de Testes](https://docs.google.com/document/d/1eRjrWvFrk0n9pNHKRwJMYa_k7XCXkrnOj_QP_xy9pz0/edit?usp=sharing) disponível na pasta do projeto no Google Drive | Testador |
|Realizar testes de integração  |Após alteração no repositório |Ver [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"     | Testador           |
|Realizar testes automatizados  |Após testes de integração | Testar utilizando o Selenium | Testador           |

### GERÊNCIA DE CONFIGURAÇÃO

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Realizar integração            |Após testes aprovados pelo testador  |Aceitar submissões no repositório, ver [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"    | Gerente de Configuração           |

### IMPLANTAÇÃO

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Homologação                    |Após a integração no repositório |Colocar sistema no servidor de homologação    | Gerente de configuração|
|Feedback do cliente para o time | Após o sistema ser implantado no servidor de homologação | Time recebe aprovação da versão e realiza os ajustes, se necessário | Gerente|
|Produção   |   Após os ajustes realizados e implementados  |   Colocar sistema no servidor de produção  | Gerente|
Criar Tags | Após o sistema ser implantado no servidor |   Registar Tag no repositório indicando a versão entregue para o clinte | Gerente |
