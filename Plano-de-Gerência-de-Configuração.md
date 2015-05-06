# 1. Introdução

O Plano de Gerenciamento de Configuração retrata as atividades do Gerenciamento de Controle de Configuração e Mudança que serão realizadas ao longo do ciclo de vida do produto de software. Suas atividades envolvem apontar a configuração do software, manter sua integridade durante o projeto e controlar as mudanças de forma sistemática.

## 1.1 Finalidade

Este documento tem a finalidade de elaborar um padrão a ser praticado pelos integrantes da equipe com o intuito de garantir um controle maior do produto no desenrolar do projeto. 
Sendo assim, serão detalhados o cronograma de atividades, todos os recursos necessários, entre eles, computadores, ferramentas e equipes; e as suas devidas responsabilidades.

## 1.2 Escopo

Este Plano de Gerenciamento de Configuração destina-se aos membros da equipe responsáveis pelo desenvolvimento do projeto do Espelho Político, realizado inicialmente nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portifólios e Projetos de Software da Universidade de Brasília, que continua em andamento atualmente, e abrange todo o controle e gerenciamento da configuração do projeto. 

## 1.3 Referências
    
* _Template_ do Plano de Gerência de Configuração do _Rational Unified Process_.

# 2. Gerenciamento da Configuração do Software

## 2.1 Papéis e Responsabilidades

A equipe é formada pelas alunas Ana Carolina Lopes da Silva e Elaine Cristina Meirelles da Universidade de Brasília. As mesmas realizarão todos os papéis previstos para uma Gerência de Configuração, como: gerente de configuração, gerente de controle de mudança e desenvolvedor, o que incluem as responsabilidades de estabelecer políticas de gerência de configuração, escrever plano de gerência de configuração, configurar ambiente de gerência de configuração, criar e promover _baselines_, estabelecer processo de controle de mudanças, enviar, revisar e atualizar solicitação de mudança e seguir os padrões e procedimentos definidos no Plano de Gerência de Configuração.

## 2.2  Ferramentas, Ambiente e Infra-estrutura

As ferramentas a serem utilizadas na gerência de configuração são:
* **Git**: Realizar o controle de versão 
* **GitHub**: Realizar a hospedagem web/online do projeto
* **Wiki (GitHub e Wikiversidade)**: Realizar a documentação do projeto

As ferramentas do ambiente de desenvolvimento são:
* **Ubuntu 14.04 LTS**: Sistema operacional
* **LibreOffice Writer**: Editores de texto
* **Sublime Text**: Plataforma de desenvolvimento (linguagem: Ruby on Rails)

As ferramentas de comunicação são:
* Slack
* Trello

# 3. O Programa de Gerência de Configuração

## 3.1 Configuração da Identificação
### 3.1.1 Métodos de identificação

Os artefatos devem ser nomeados da seguinte maneira:
<NOME-PROJETO>_<SIGLA_ARTEFATO>.<EXTENSÃO>

Exemplo: ESPELHO-POLÍTICO_PGC.pdf

As siglas dos artefatos encontram-se abaixo:
* PGC - Plano de Gerência de Configuração
* BLD - Builds do Sistema
* RLF - Relatório Final

A aprovação do documento é dada pelo membro da equipe responsável pelo artefato em questão através de uma revisão do artefato.

### 3.1.2 _Baselines_ do projeto

As _baselines_ do projeto serão definidas ao final de cada sprint. Sendo que cada sprint terá a duração de 7 dias. Elas poderão ser autorizadas pelos integrantes da equipe.

## 3.2 Configuração e Mudança de Controle

### 3.2.1 Processo de Requerimento por Mudanças e Aprovação

Os requerimentos de mudança serão feitos através de issues, criadas no repositório do projeto que se encontra no GitHub. As issues deverão conter labels, que especificam seu tipo (prioridade, nível de dificuldade, se é bug, funcionalidade, etc), quem será responsável por ela e a descrição da issue (qual seu objetivo). Podendo também conter algum link que ajude na resolução da issue.
Para a issue ser aprovada, deverá ser feito um pull request, onde será feita uma avaliação, se esse for aprovado, será feito o merge. Se não, será comentado o porque do pull request não ter sido aceito, para que sejam feitas as correções solicitadas.
Quando o pull request for aceito, a issue deverá ser fechada. Será criada uma branch para cada requerimento de mudança.

## 3.3 Configuração do Status da Conta

### 3.3.1 Mídia de Armazenamento do Projeto e Processo de Entrega

Uma vez por semana será feito um backup da versão mais recente ou estável do projeto na máquina das integrantes da equipe.

# 4. Milestones

Para a melhor realização deste projeto preve-se a finalização de cada marco nas seguintes datas:

* (13.05) Sprint 1 - Integração contínua: Travis e Jenkins
* (20.05) Sprint 2 - Build: Chef
* (27.05) Sprint 3 - Build: Vagrant
* (03.06) Sprint 4 - Refatoração (se necessário)
* (10.06) Release 1 - Verificação do Andamento dos projetos
* (17.06) Release 2 -Apresentação Final

# 5. Treinamento e Recursos

Os recursos e treinamentos serão adquiridos durante a ministração das aulas da disciplina de Gerência de Configuração de Software ofertada pela UnB.