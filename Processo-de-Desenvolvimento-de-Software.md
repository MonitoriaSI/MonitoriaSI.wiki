# PDS do Sistema de Monitoria do IFPB

* RUP
* Scrum
...

# Fluxograma do PDS
...

# Atividades por Disciplina do RUP

* [GERÊNCIA DE PROJETO](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Gerenciamento-com-PMBOK)

* MODELAGEM DE NEGÓCIOS

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Elaborar User Stories          |Durante a pré-release do projeto     |Elaborar de acordo com template de User Stories disponível na pasta do projeto no Google Drive    | Time           |


* Requisitos

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Elaborar product backlog       |Antes da reunião de início da Sprint |Colocar cada requisito como uma atividade no projeto "Product Backlog" do Workspace "DEPS" da ferramenta Asana    | Gerente           |
|Priorizar itens do product backlog       |Após reunião de início da Sprint |Colocar a TAG "Prioridade" em ordem de maior prioridade para menor no projeto "Product Backlog" do Workspace "DEPS" da ferramenta Asana    | Especificador           |
|Selecionar sprint backlog       |Após priorização de itens do PB |Colocar cada requisito como uma atividade no projeto "Sprint Backlog" do Workspace "DEPS" da ferramenta Asana em ordem de maior prioridade para menor; Colocar como uma Issue no GITHUB, seguir a formatação do [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão)    | Gerente           |
|Estimar Tempo       |Após seleção do Sprint Backlog | ...    | Gerente           |


* Análise e Projeto

|Atividade                      |Quando                               |Como                  | Responsável   |
|-------------------------------|-------------------------------------|----------------------|---------------|
|Elaborar diagrama ER           |Após a seleção do Sprint Backlog     |Elaborar diagrama com a ferramenta ...| Especificador          |
|Elaborar diagrama de classe    |Após elaborar diagrama ER            |Elaborar diagrama com a ferramenta Astah Community | Especificador          |


* Implementação

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Codificar requisitos           |Após o especificador elaborar diagrama de classes |Ver o [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"     | Desenvolvedor           |
|Realizar testes unitários          |Após codificar requisito |Testar requisito codificado  | Desenvolvedor           |
|Submeter alteração           |Após testar requisito codificado      | Subir alteração para repositório, ver o [Guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"            |Desenvolvedor |


* Testes

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Realizar testes de integração  |Após alteração no repositório |Ver guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"     | Testador           |
|Realizar testes automatizados  |Após testes de integração | Testar utilizando o Selenium | Testador           |


* Gerência de Configuração

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Realizar integração            |Após testes aprovados pelo testador  |Aceitar submissões no repositório, Ver guia de Controle de Versão](https://github.com/talithamedeiros/MonitoriaIFPB/wiki/Guia-de-Controle-de-Versão), item "Controle de Bugs"    | Gerente de Configuração           |


* Implantação

|Atividade                      |Quando                               |Como                  | Responsável|
|-------------------------------|-------------------------------------|----------------------|------------|
|Homologação                    |Após a integração no repositório |Colocar sistema em produção    | Gerente de configuração|


