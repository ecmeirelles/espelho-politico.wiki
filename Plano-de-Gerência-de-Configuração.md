# 1. Introdução

O Plano de Gerenciamento de Configuração retrata as atividades do Gerenciamento de Controle de Configuração e Mudança que serão realizadas ao longo do ciclo de vida do produto de software. Suas atividades envolvem apontar a configuração do software, manter sua integridade durante o projeto e controlar as mudanças de forma sistemática.

## 1.1 Finalidade

Este documento tem a finalidade de elaborar um padrão a ser praticado pelos integrantes da equipe com o intuito de garantir um controle maior do produto no desenrolar do projeto. 
Sendo assim, serão detalhados o cronograma de atividades, todos os recursos necessários, entre eles, computadores, ferramentas e equipes; e as suas devidas responsabilidades.

## 1.2 Escopo

Este Plano de Gerenciamento de Configuração destina-se aos membros da equipe responsáveis pelo desenvolvimento do projeto do Espelho Político, realizado inicialmente nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portifólios e Projetos de Software da Universidade de Brasília, que continua em andamento atualmente, e abrange todo o controle e gerenciamento da configuração do projeto. 

## 1.3 Referências
    
* _Template_ do Plano de Gerência de Configuração do _Rational Unified Process_.

## 1.4 Visão Geral

As próximas seções deste documento estão divididas da seguinte maneira:
* Na seção 2 são relacionados os papéis, as responsabilidades das atividades e as ferramentas dentro da Gerência de Configuração.
* Na seção 3 é demonstrado como será a criação e o controle das _Baselines_.
* Na seção 4 são mostrados os detalhes sobre o tempo de atualização do Plano de Gerenciamento de Configuração.
* Na seção 5 há a descrição das ferramentas de software, o pessoal e o treinamento necessários para implementar as atividades de Controle de Mudanças especificadas.
* Na seção 6 é descrito a forma pela qual o software desenvolvido fora do ambiente do projeto será incorporado.

# 2. Gerenciamento da Configuração do Software

## 2.1 Papéis e Responsabilidades

A equipe é formada pelas alunas Ana Carolina Lopes da Silva e Elaine Cristina Meirelles da Universidade de Brasília. As mesmas realizarão todos os papéis previstos para uma Gerência de Configuração, como: gerente de configuração, gerente de controle de mudança e desenvolvedor, o que incluem as responsabilidades de estabelecer políticas de gerência de configuração, escrever plano de gerência de configuração, configurar ambiente de gerência de configuração, criar e promover _baselines_, estabelecer processo de controle de mudanças, enviar, revisar e atualizar solicitação de mudança e seguir os padrões e procedimentos definidos no Plano de Gerência de Configuração.

## 2.2  Ferramentas, Ambiente e Infra-estrutura

As ferramentas a serem utilizadas na gerência de configuração são:
* **Git**: Realizar o controle de versão 
* **GitHub**: Realizar a hospedagem web/online do projeto
* **Wiki**: Realizar a documentação do projeto

As ferramentas do ambiente de desenvolvimento são:
* **Ubuntu 14.04 LTS**: Sistema operacional
* **Gantter**: Cronograma
* **Wiki e LibreOffice Writer**: Editores de texto
* **Sublime Text**: Plataforma de desenvolvimento (linguagem: Ruby on Rails)
* **MySQL**: Banco de dados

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

### 3.1.2 Linhas de base do projeto

As linhas de base do projeto serão definidas ao final de cada sprint. Sendo que cada sprint terá a duração de 15 dias. Elas poderão ser autorizadas pelos integrantes da equipe.

## 3.2 Configuração e Mudança de Controle

### 3.2.1 Processo de Requerimento por Mudanças e Aprovação

Os requerimentos de mudança serão feitos através de issues, criadas no repositório do projeto que se encontra no GitHub. As issues deverão conter labels, que especificam seu tipo (prioridade, nível de dificuldade, se é bug, funcionalidade, etc), quem será responsável por ela e a descrição da issue (qual seu objetivo). Podendo também conter algum link que ajude na resolução da issue.
Para a issue ser aprovada, deverá ser feito um pull request, onde será feita uma avaliação, se esse for aprovado, será feito o merge. Se não, será comentado o porque do pull request não ter sido aceito, para que sejam feitas as correções solicitadas.
Quando o pull request for aceito, a issue deverá ser fechada. Será criada uma branch para cada requerimento de mudança.

### 3.2.2 Conselho de Controle de Mudanças (CCB)

[Descreva os membros do CCB e os procedimentos para processar solicitações de mudança e aprovações a serem seguidos pelo CCB.]

## 3.3 Configuração do Status da Conta

### 3.3.1 Mídia de Armazenamento do Projeto e Processo de Entrega
[Descreva políticas de retenção e back-up, desastre e planos de recuperação. Descreva também como a mídia será guardada - online, offline, tipo da mídia e formato.
O processo de entrega deve descrever o que está nessa entrega, para quem será entregue e se há problemas conhecido e qualquer instrução de instalação.]

### 3.3.2 Relatórios e Auditorias
[Descreva o conteúdo, formato e propósito dos relatórios pedidos e configuração de auditorias.
Relatórios são usados para acessar a "qualidade do produto" a qualquer hora do ciclo de vida do projeto ou produto. Relatando defeitos baseados em requerimentos de mudança podem ser úteis indicadores de qualidade e, desse modo, alertar gerência e desenvolvedores para áreas críticas do desenvolvimento. Defeitos são classificados geralmente por criticidade (alta, média e baixa) e podem ser reportados das seguintes bases:

· Ágeis (Relatórios baseados em tempo): Por quanto tempo os defeitos de vários tipos ficaram abertos? Qual é o "lag time" de quando um defeito é encontrado e quando ele é consertado?
· Distribuição (Relatórios baseados em contagem): Quantos defeitos há nas várias categorias por proprietário, prioritade e estado de conserto?
· Tendência (Relatórios baseados em tempo e contagem): Qual é o número acumulado de defeitos encontrados e consertados durante um tempo? Qual a razão de defeitos descobertos e consertados? Qual é o "quality gap" em termos de defeitos abertos versus fechados? Qual o tempo médio de resolução de defeitos?]

# 4. Milestones
[Identifique os milestones internos e do cliente relacionados com o esforço de gerência de configuração do projeto ou produto. Esta seção deve incluir detalhes de quando o plano deve ser atualizado.]

# 5. Treinamento e Recursos
[Descreva as ferramentas de software, pessoal e treinamento requerido para implementar e especificar as atividades da gerência de configuração.]

# 6. Controle de Subcontratante e Vendedor de Software
[Descreva como o desenvolvimento de software externo ao ambiente do projeto será incorporado..]