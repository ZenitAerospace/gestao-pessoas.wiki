## Histórico de versão
| Data | Versão | Descrição | Autor |
|---|---|---|---|---|
| 19/08/2016 | 1.0 | Criação do Documento de visão                   | Eduardo Nunes   |
| 20/08/2016 | 1.1 | Adição de tópicos da descrição do problema | Matheus Miranda |
| 24/08/2016 | 1.2 | Revisão do tópico de envolvidos e usuário | Marcelo Ferreira |
| 27/08/2016 | 1.3 | Revisão do tópico de posicionamento e organização da empresa | Artur Bersan |
| 30/08/2016 | 1.4 | Adição de casos de usos | Eduardo Nunes |
## 1) Introdução
&nbsp;&nbsp;&nbsp;&nbsp; A finalidade deste documento é facilitar o desenvolvimento do projeto, tornando os objetivos e características deste mais claros, para que todos os envolvidos no projeto possam visualizar a aplicação da gestão de pessoas da Zenit da mesma forma.

### 1.1) Escopo
&nbsp;&nbsp;&nbsp;&nbsp; O escopo deste documento foi desenvolvido com o objetivo de explicitar as características deste projeto. A empresa júnior de aeroespacial da Universidade de Brasília da Faculdade do Gama, a Zenit Aerospace, busca automatizar alguns processos da empresa na área de gestão de pessoas diminuindo assim, sua atual ineficiência neste setor.

### 1.2) Visão Geral
Este documento foi dividido em seções as quais foram organizadas da seguinte forma:	
+ Posicionamento, tópico 02 , é exposto uma descrição sobre a oportunidade de negócio, tópico 2.1, e o problema ao qual nossa aplicação se dispõem a resolver, no tópico 2.2. A seção de problema, se subdivide em mais 3 seções, sendo estas: 

  * Subdivisões do problema, tópico 2.2.1, na qual será descrita as subdivisões do problema de ineficiência na gestão de pessoas;
  * Solução, tópico 2.2.2, trata das soluções adotadas para cada subproblema e analise dos problemas que serão solucionados pelo sistema em questão;
  * Beneficiados da solução, tópico 2.2.3, expõe atores que serão beneficiados com o software;
  
+ Descrição dos envolvidos e usuários, tópico 3, tópico que aborda e detalha os atributos dos principais envolvidos e usuários do sistema;
  * Resumo dos envolvidos, tópico 3.1, descreve os atributos nome, decrição e responsabilidade para cada um dos envolvidos;
  * Resumo dos usuários, tópico 3.2, descreve os atributos nome e descrição para cada um dos usuários;

+ Funcionalidades do produto, tópico 4, descreve as funcionalidades que o sistema deve possuir mapeadas em requisitos funcionais. Esta seção engloba também outros requisitos da aplicação relacionados à aspectos de segurança, integridade, usabilidade e etc, estes estão mapeados em requisitos não funcionais.
  * Requisitos funcionais, tópico 4.1, descreve cada uma das funcionalidades do sistema;
  * Requisitos não funcionais, tópico 4.2, descreve cada um dos requisitos não funcionais do sistema;

## 2) Posicionamento
### 2.1) Oportunidade de Negócios

  <p> &nbsp;&nbsp;&nbsp;&nbsp; Dentro do contexto de uma empresa, é de extrema importância que seja feito com qualidade o processo de gerenciamento de recursos humanos. A forma como as pessoas são gerenciadas influi diretamente no bom andamento dos processos da empresa e o sucesso de suas atividades. Sendo os aspectos de recursos humanos de extrema importância para contextos de negócios, torna-se igualmente importante a existência de um processo para gerenciamento desses recursos.</p>
	<p> &nbsp;&nbsp;&nbsp;&nbsp; A Zenit é uma Empresa Júnior da Universidade de Brasília – Faculdade do Gama, em que os funcionários são os próprios alunos da universidade. Devido a diversos fatores, a empresa percebeu que possui sérias dificuldades para gerenciar seus membros, com falhas em vários setores da empresa. Além disso, muitas vezes, fatores como motivação, falta de tempo disponível e outros possíveis motivos que influenciam no desempenho dos membros, não estão recebendo a devida atenção, consequentemente reduzindo a qualidade das atividades dos membros na empresa, o que por sua vez afeta diretamente ela como um todo.</p>
	<p> &nbsp;&nbsp;&nbsp;&nbsp; Tendo em vista tais aspectos, o principal objetivo da solução de software descrita neste documento é auxiliar a empresa no gerenciamento de seus Recursos Humanos. Tal ferramenta influenciará seu processo, possuindo o objetivo de ampliar a qualidade dos serviços prestados pela empresa.</p> 	


### 2.2) Organização da empresa
<p> &nbsp;&nbsp;&nbsp;&nbsp; O diagrama a seguir representa a organização da empresa:  
</p>
[[images/ZenitOrganize.png]]
figura 01-Organização Zenit

### 2.3) Descrição do Problema

| O problema da empresa é:           | Ineficiência na gestão  |
|---|---| 
| **Afeta:**                         | Os gestores da Zenit    |
| **As consequências são:**          | Ineficiência de escolha de membros para os projetos e a desmotivação para realizar certas atividades dos membros. |
| **Uma solução bem sucedida seria:** | Um sistema que centralizaria as informações dos membros da empresa. |

&nbsp;&nbsp;&nbsp;&nbsp; O principal problema que a empresa deseja solucionar é a ineficiência na gestão de pessoas. Este problema é ocasionado por sub problemas que estão apresentados no diagrama de causa e efeito representado pela figura 02:

[[images/fishbone.png]]
figura 02- fishbone

### 2.3.1) Subdivisões do problema
Nesse tópico será descrita as subdivisões do problema de ineficiência na gestão de pessoas.

#### Motivação dos membros
<p> &nbsp;&nbsp;&nbsp;&nbsp; O departamento de gestão de pessoas, preocupa-se com a falta de motivação de seus membros, pois esta, impacta no rendimento desses na empresa, por não haver um reconhecimento na realização de trabalhos resulta na diminuição de sua proatividade e empenho na execução das tarefas. </p>
<p> &nbsp;&nbsp;&nbsp;&nbsp; Atualmente, não há nenhum processo aplicado para resolver esse problema, apenas um desenho de uma solução que ainda não é executada.</p>

#### Acompanhamento individual
  <p> &nbsp;&nbsp;&nbsp;&nbsp; O departamento de gestão de pessoas, não consegue acompanhar as atividades internas e externas desempenhadas pelos membros dentro da própria empresa. Entende-se como atividades internas aquelas relacionadas ao desempenho delas dentro da própria empresa, atribuídas pelos gestores dos departamentos a seus assessores, assim como as dos gestores de projetos ao integrantes. Como externas, os trabalhos realizados pelos membros que não estejam associadas a empresa, tais como participações em congressos, outros projetos. </p>
   <p> &nbsp;&nbsp;&nbsp;&nbsp; Apenas os próprios gestores, ao qual o membro é subordinado, conseguem acompanhar as tarefas internas dos projetos e do departamento destinadas a ele. Dessa forma, o departamento não é capaz de saber quais membros possuem um bom desempenho e atividades externas o membro tem.</p>
   <p> &nbsp;&nbsp;&nbsp;&nbsp; Além disso, os gestores traçam um perfil ideal, ao qual o assessor deve seguir. Atualmente, isto é feito em papel, o que dificulta o gestor de pessoas acompanhar a evolução do perfil do membro e se este está realmente tendo alguma evolução.</p>


#### Falta de dados sobre os membros
<p> &nbsp;&nbsp;&nbsp;&nbsp; Atualmente, a empresa contém apenas os dados pessoais dos membros, tais como: número de contato, e-mail, nome, endereço, idade, entre outros, estes  considerados superficiais pelo gestor de pessoas.  Como consequência, os gestores não tem conhecimento sobre as habilidades e capacidades dos integrantes da empresa, o que dificulta o direcionamento destes para novos projetos e atividades a serem desempenhadas em nome da empresa.</p>
#### Não cumprimento de horários
<p> &nbsp;&nbsp;&nbsp;&nbsp; O não cumprimento de horários é ocasionado por vários fatores, entre eles a falta de motivação dos membros, a sobre carga com outras atividades fora da empresa e o monitoramento ineficiente de presença, atrapalhando assim, o desempenho dos membros nas atividades designadas a eles.
Atualmente, a empresa tem uma lista de presença em papel, nela os membros assinam seu nome, todos os dias que foram trabalhados. Sendo que, ninguém monitora se isso ocorre ou não, e muitas das vezes eles esquecem de preenchê-la, com isso conclui-se que estes membros não estão cumprindo com suas obrigações. </p>

###2.3.2) Solução
<p> &nbsp;&nbsp;&nbsp;&nbsp; Esse tópico trata das soluções adotadas para cada subproblema descrito no tópico anterior, analisando os problemas que serão solucionados pelo sistema em questão.
Motivação dos membros <p>
<p> &nbsp;&nbsp;&nbsp;&nbsp; O gestor de pessoas tem um processo desenhado que  ajuda a entender quais as motivações dos assessores e bonifica quem cumpre com os critérios a serem definidos por ele, resolvendo em tese, todos os derivados desse problema apresentado na Figura 01. Por conseguinte, ao considerar que o problema possui uma solução completa definida por um processo, este produto o automatizará. </p>

#### Acompanhamento individual

<p> &nbsp;&nbsp;&nbsp;&nbsp; Para que o gestores possam cumprir suas funções e acompanhar as atividades e desempenho dos membros, a solução é produzir um histórico de realizações dos membros preenchidas pelos gestores responsáveis, de forma que somente os gestores e o próprio membro tenham acesso.
O gestor salva um perfil ideal e o atual de um assessor e atualiza as informações de acordo com o desenvolvimento dele, mantendo um histórico para que o gestor responsável, o gestor de pessoas e o próprio integrante possam visualizar a evolução.</p>
#### Falta de dados sobre os membros
<p> &nbsp;&nbsp;&nbsp;&nbsp; Armazenar todas as informações pessoais em um banco de dados, além de adicionar as demais informações que a empresa tem interesse em conhecer sobre os seus membros.</p>
<p> &nbsp;&nbsp;&nbsp;&nbsp; A solução não determinará um processo para a atualização das informações, apenas disponibilizará que estes possam ser manipulados e armazenados em uma base de dados. </p>
#### Não cumprimento de horários
<p> &nbsp;&nbsp;&nbsp;&nbsp; Como o problema de não cumprimento de horário, é relacionado também a sobre carga dos alunos com o outras atividades, essa parte do problema não terá uma solução em software. Sendo assim, será tratado apenas a ineficiência na lista de presença com uma lista de presença digital cuja assinatura é feita de forma automática, gerando uma visualização gráfica da assiduidade, eliminando a parte do problema do membro esquecer de assinar ou simplesmente, algum membro assinar por outro, com possibilidade de alertar para o gesto de pessoas caso hajam muitas faltas de um membro. </p>

### 2.3.3) Beneficiados da solução
#### O gestor de pessoas
<p> &nbsp;&nbsp;&nbsp;&nbsp; A solução proposta, está focada em facilitar o processo do gestor de pessoas da Zenit, proporcionando a este a automatização dessas atividades tornando-as mais eficientes e eficaz, aumentando assim, sua produtividade.</p> 
#### Os gestores
<p> &nbsp;&nbsp;&nbsp;&nbsp; Uma das caraterísticas do sistema, é o conhecimento dos assessores pelos seus gestores. O sistema possibilita ao gestor dados do perfil do membro para que este  possa traçar medidas para moldar os seus assessores de modo que seus perfis  cheguem o mais perto do perfil ideal de cada necessidade do seu gestor.</p>
#### Os assessores
<p> &nbsp;&nbsp;&nbsp;&nbsp; Como cada gestor terá um maior domínio dos conhecimentos sobre seus assessores, sendo assim os assessores serão melhor geridos, além do que, uma das características do sistema é motivar seus membros, e os assessores serão bonificados por essa característica do sistema.</p>

##3) Descrição dos Envolvidos e dos Usuários

###3.1) Resumo dos Envolvidos:

| Nome  | Descrição  | Responsabilidades  |
|---|---|---|
| Desenvolvedores | Alunos da disciplina de Desenho de Software  | Gerênciar o desenvolvimento, projetar, documentar, implementar e implantar o software |
| Cliente | Dono do produto  | Informar requisitos do sistema, validar o que foi construído, aceitar mudanças no projeto |
| Professora | Ministra a disciplina de Desenho de Software | Acompanhar, avaliar e auxiliar o desenvolvimento do projeto |
| Monitores | Monitores da disciplina de Desenho de Software | Auxiliar equipe de desenvolvedores |
	
###3.2) Resumo dos Usuários:
| Nome | Descrição | Tipo de usuário |
|---|---|---|
| Gestores | Controlam as informações de todos os usuários, interessados em buscar análise dos dados registrados. | Primário |
| Trainees | Possuem acesso temporário a empresa, podendo se tornarem assessores ou não. | Secundário |
| Assessores | São os membros comuns da empresa, que podem apenas manter seus dados e fazer buscas.  | Primário |

### 4) Funcionalidades do produto
<p> &nbsp;&nbsp;&nbsp;&nbsp; As funcionalidades do produto descreverão as características e benefícios que o sistema proporcionará a quem se beneficiará dele.</p>

####4.1) Requisitos Funcionais
| Funcionalidade  | Descrição  |
|---|---|
| **Administrar informações acadêmicas** | Os membros da empresa precisam inserir e manter atualizada suas informações acadêmicas, para permitir à empresa conhecê-los. |
| **Administrar informações profissionais** | Os membros da empresa precisam inserir e manter atualizada suas informações profissionais, para permitir à empresa conhecê-los. |
| **Administrar informações de participações em projetos** | Os membros da empresa precisam inserir e manter atualizada suas informações relativas aos projetos da faculdade e da própria Zenit, para permitir à empresa conhecê-los.|
| **Administrar informações pessoais** | Os membros da empresa precisam inserir e manter atualizada suas informações relativas aos dados pessoais, para permitir à empresa conhecê-los.|
| **Gerenciamento de perfis profissionais** | Os gestores precisam inserir o perfil dos assessores para poder acompanhar a evolução do perfil deles até o ideal.|
|**Acompanhamento motivacional dos membros** | O gestor de pessoas quer saber o quanto os funcionários tiveram de desempenho baseados nos critérios pontuados por ele, para poder bonificar, com o prêmio escolhido pelos próprios funcionários, os que obtiveram maior desempenho. |
| **Suporte ao acompanhamento dos gestores** | Os gestores da Zenit querem ter acesso as informações dos membros e poder notificar ao gestor de pessoas os membros que não estejam bem. | 
| **Acompanhamento de presença** | Responsável por gerenciar o quadro de horários dos membros da empresa, com a geração de um relatório de presença, a fim de identificar membros não assíduos. |
| **Inserir grade horária** |  Adicionar e atualizar a grade horária do respectivo semestre, com os dados das disciplinas que cada membro está cursando.|
| **Manter disciplinas** |  Adicionar, alterar,visualizar e excluir as disciplinas disponíveis na faculdade para os demais membros adicionarem aos seus perfis.|

#### 4.2) Requisitos não funcionais
|Nome | Descrição|
|---|---|
| **Segurança** | Apenas usuários com privilégio de acesso de Gestor poderão visualizar informações de desempenho. |
| **Integridade** | A atualização das informações do usuário é feita pelo próprio usuário ou usuários com perfil de acesso de gestor. |
| **Design** | O sistema deve ter uma interface que permita integrar com outros módulos de sistemas a serem construídos. Uso do padrão arquitetural em três camadas: model-view-controller. |
| **Usabilidade** | O sistema deve adaptar as interfaces de interação com o usuário de acordo com a resolução dos dispositivos.|
| **Disponibilidade** | O sistema deve estar disponível de segunda a sábado, 24 horas por dia. O sistema deve estar disponível para acesso a qualquer rede. |