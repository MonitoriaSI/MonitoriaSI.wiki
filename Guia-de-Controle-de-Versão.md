* Este guia tem como objetivo mostrar o processo adotado pela equipe para controle de versão e de bugs do software.
* As atividades desta seção serão desempenhadas pelo Desenvolvedor, Testador e Gerente de Configuração.


# Cadastrar Issues no Repositório
* Após priorização de requisitos, o **Gerente de Projeto** irá cadastrá-los como issues no repositório seguindo o padrão a seguir: 

**RF_XX - Nome do Requisito**

**RNF_XX - Nome do Requisito**

* Atribuirá a issue ao desenvolvedor responsável pela codificação (Assignee).
* Colocara a issue em "TO DO" no [taskboard do projeto](https://github.com/talithamedeiros/MonitoriaIFPB/projects/1)


# Atividades do Desenvolvedor
|Atividade do PDS               |Ação                     |
|-------------------------------|-------------------------|
|Codificar requisitos           |**1.** O desenvolvedor deverá colocar o label "atribuído" à issue. / **2.** O desenvolvedor deverá passar a issue para "IN PROGRESS" no [taskboard do projeto](https://github.com/talithamedeiros/MonitoriaIFPB/projects/1)|
|Submeter alteração             |**1.** O desenvolvedor irá submeter a alteração (commit) na branch com mesmo nome da issue (ver orientações de [criar branch](https://git-scm.com/book/pt-br/v1/Ramifica%C3%A7%C3%A3o-Branching-no-Git-B%C3%A1sico-de-Branch-e-Merge)) e colocará o label "resolvido" à issue / **2.** O desenvolvedor deverá passar a issue para "TESTING" no [taskboard do projeto](https://github.com/talithamedeiros/MonitoriaIFPB/projects/1)|


# Atividades do Testador
|Atividade do PDS               |Ação                     |
|-------------------------------|-------------------------|
|Realizar testes de integração  |O testador deverá colocar o label "teste" à issue.|

### - Procedimentos para controle de bugs
* Após realizar testes automatizados, em casos de bug:
> O Testador deverá colocar o label "retorno" na issue e informar ao desenvolvedor o bug ocorrido.

> O procedimento de codificação do desenvolvedor é repetido.


* Após realizar testes automatizados, se não houver bug:
> O Testador deverá colocar o label "aprovado" na issue e passar a issue para "DONE" no [taskboard do projeto](https://github.com/talithamedeiros/MonitoriaIFPB/projects/1)


# Atividades do Gerente de Configuração
|Atividade do PDS               |Ação                     |
|-------------------------------|-------------------------|
|Realizar integração  |O gerente de configuração deverá fazer o merge da branch criada para a branch master e atribuir o label "fechado" à issue.|
|Homologação  |Colocar a versão do software em ambiente de produção |
