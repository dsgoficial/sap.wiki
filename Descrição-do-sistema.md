# Descrição Geral

O SAP é composto por três partes, um serviço HTTP (este repositório) desenvolvido em Node.Js, um plugin QGIS utilizado como cliente ([Ferramentas de Produção](https://github.com/1cgeo/Ferramentas_Producao)), e um plugin QGIS utilizado para Gerência ([Ferramentas de Gerência](https://github.com/1cgeo/Ferramentas_Gerencia)).

# Descrição das Classes

[[/images/modelagem_projeto.PNG|Modelagem do Projeto]]


## projeto

A produção deve ser organizada em projetos. O projeto possui os atributos `nome`, `nome_abrev`, `descricao`.

## linha_producao

Uma linha de produção tem o objetivo de gerar um ou mais produtos (`produto`) de um tipo específico (`tipo_produto`) e possui os atributos `nome`, `nome_abrev` e `descricao`.

Uma linha de produção é uma sequência de produção específica, com fases e subfases fixas.

O SAP possui linhas de produção padrão, mas também podem ser criadas linhas de produção personalizadas.

Exemplos de linha de produção já existentes no SAP: CDGV EDGV 3.0 sem reambulação, Carta Topográfica ET-RDG, CDGV EDGV Ortoimagem 3.0, Carta Ortoimagem, CDGV EDGV 2.1.3 e Carta Topográfica T34-700 

## lote

Um projeto é composto de vários lotes, onde cada lote utiliza uma única linha de produção. O lote é definido com um conjunto homogêneo de produtos, possuindo assim o mesmo `denominador_escala` e método de produção (materializado pela linha de produção). Lote também possui os atributos `nome`, `nome_abrev` e `descricao`.

Linhas de produção de projetos longos podem mudar com o tempo, e devem ser materializadas como uma novo lote de produção no SAP, com uma nova linha de produção.

## produto

Informações sobre os produtos que são gerados em um lote do projeto de um projeto. Possui os seguintes atributos `uuid`, `nome`, `mi`, `inom`, `denominador_escala`, `edicao`.

Um produto possui um tipo (`tipo_produto`), que são os tipos de produto padrão da DSG, como Carta Topográfica e Conjunto de dados geoespaciais vetoriais.

## fase

Uma linha de produção é composta de uma ou mais fases de produção. As fases são de um determinado _tipo_fase_. As fases são ordenadas dentro de de uma linha de produção.


Os `tipo_fase` são as fases padrão da produção cartográfica da Diretoria de Serviço Geográfico, por exemplo, _Extração_, _Reambulação_, _Validação_, _Edição_, etc.

## subfase

As subfases são os processos que os Centros de Geoinformação realizam de fato, estando em uma granularidade maior que a fase. Exemplos de subfase são: _Digitalização_de_Transportes_, _Digitalização_de_Edificações_, etc.
Uma subfase pertence a fase. As subfases podem ocorrer em paralelo dentro de uma fase.

A divisão de fases em subfase é parte da metodologia de microprodução. Em geral fases são divididas para focar em uma ou poucas classes, além de possibilitar o paralelismo na linha de produção.

## pre_requisito_subfase

Podem ser definidas dois tipos de restrição entre duas subfases que afetam a distribuição de atividades:
- Região concluída: Uma atividade só pode ser distribuída se a região já estiver concluída na outra subfase.
- Região não estar em execução: Uma atividade não será distribuída se a mesma região já estiver em execução na outra subfase.

A segunda restrição também pode ser utilizada para impedir que unidades de trabalho adjacentes sejam executadas simultaneamente utilizando unidades de trabalho com sobreposição e aplicando a restrição dentro da mesma subfase.

## etapa

As subfases são executadas através de uma ou mais etapas. Etapas são parte do ciclo de controle de qualidade da subfase, podendo ser personalizada dependendo do nível de experiência da equipe. As etapas são ordenadas dentro de uma subfase.

Os tipos de etapa são:
- Execução: Execução da subfase em si.
- Revisão: Etapa exclusiva para criação de apontamos. Tal etapa tem por finalidade identificar e diminuir erros sistemáticos da linha de produção, dando um feedback para o usuário que executou a subfase.
- Correção: Etapa exclusiva para correção de apontamentos definidos na revisão. Deve ser executada imediatamente após uma revisão, e o operador deve ser preferencialmente o mesmo da _Execução_.
- Revisão/Correção: Etapa onde o revisor identifica e corrige os erros encontrados. Tal etapa tem por finalidade diminuir erros aleatórios da linha de produção.
- Revisão final: Especialização da etapa de _Revisão_ com finalidade de estabelecer um revisor final. Não necessariamente precisa ser utilizado.

## restricao_etapa

Etapas podem ter restrição de distribuição baseado em quem executou uma etapa anterior. Um padrão comum na DSG é que que executou uma etapa não pode revisá-la, ou quem deve corrigir os apontamentos de uma revisão é o mesmo operador que executou a determinada subfase. Esse tipo de lógica pode ser inserida no sistema com restricao_etapa.

Os tipos de restrição implementados no sistema, sendo eles _Operadores distintos_, _Operadores iguais_, _Operadores no mesmo turno_.


## unidade_trabalho

Camada espacial em 4326 que define onde um usuário irá executar sua atividade. Tal camada permite que o projeto seja subdividido geograficamente em polígonos arbitrários (não necessariamente MI). Unidades de trabalho possuem _nome_, _epsg_. Unidades de trabalho podem estar disponíveis ou não (atributo _disponivel_), no sentido que unidades de trabalho não disponíveis não são distribuídas pelo sistema. Unidades de trabalho são vinculadas a um dado de produção (em geral um banco de dados) e a uma única subfase. Elas também pertencem obrigatoriamente a um lote. Unidades de trabalho possuem uma prioridade dentro de uma subfase (e um lote).

O atributo _disponivel_ deve ser utilizado para bloquear atividades com problemas até que este seja resolvido.

O atributo observação pode ser utilizado pelo gerente para passar uma explicação específica da região para o usuário. Tal observação será exibida pelo Ferramentas de Produção.

O atributo _dificuldade_ pode ser utilizado como uma outra forma de ordenamento das atividades conforme configurado em _perfil_dificuldade_operador_.

## bloco

Blocos organizam a prioridade em que unidades de trabalho são executadas. Eles possuem atributo _nome_ e _prioridade_ e pertencem a um lote.

## dado_producao

Definição do banco de dados de produção (onde a manipulação de geometria será feita). Possui atributo _nome_, e _configuracao_producao_ e um tipo de dado de produção.

A configuração de produção deve ser da seguinte forma [IP]:[PORTA]:[NOME_BANCO].

Os tipos são:
- Dado não controlado pelo SAP: Para atividades que não serão realizadas no QGIS ou em banco de dados. O SAP será utilizado somente para iniciar e finalizar a atividade. Neste modo pode ser utilizado a interface web do SAP.
- Banco de dados PostGIS com controle de permissões: O SAP irá criar usuários temporários no banco de dados PostgreSQL, e irá atribuir permissões a esses usuários.
- Banco de dados PostGIS: O SAP não irá atribuir permissões no banco de dados. O gerente deve criar usuários no banco de dados PostgreSQL manualmente com o mesmo usuário e senha do Serviço de Autenticação.

## grupo_insumo

Classe utilizada para categorizar insumos, de modo a facilitar a associação pelo gerente de produção.

## insumo

Camada espacial em 4326 para cadastramento dos insumos utilizados na produção. Contém os atributos _nome_, _caminho_ (onde a localização é armazenada), _epsg_ (sistema de coordenadas do insumo). Insumos são de categorizados em _tipo insumo_.

O tipo do insumo para que o SAP lide com cada tipo de uma forma diferente. Os tipos atualmente são:
- Arquivo (cópia via rede)
- Arquivo (aberto via rede)
- Banco de dados PostGIS
- Insumo físico
- URL
- Serviço WMS
- Serviço WFS
- XYZ Tiles
- Download via HTTP

## insumo_unidade_trabalho

Associação entre unidades de trabalho e insumos. Quando um insumo é associado a unidade de trabalho ele passa a ser distribuído para o operador.

Pode ser definido um caminho padrão para download na máquina do usuário.

## atividade

Classe onde é armazenada as informações de execução de uma etapa. Contém informações de _data de ínicio_, _data fim_ e _usuario_. Uma atividade é associada a uma única unidade de trabalho, e a uma única etapa. As atividades possuem um determinado _tipo situacao_.

As atividades que são distribuídas aos operadores, baseado nas propriedades dos operadores, unidade de trabalho e das etapas. Sendo assim elas devem ser criadas para que o sistema as distribua.

Os tipos possíveis de situação de uma atividade, sendo eles _Não iniciada_, _Em execução_, _Pausada_, _Finalizada_, _Não finalizada_.

O gerente pode adicionar uma observação ao usuário na atividade, que será exibida pelo Ferramentas de Produção.

## problema_atividade

Camada espacial que armazena as atividades reportadas como problema. Os seguintes tipos de problema estão disponíveis:

- Insumo não é suficiente para execução da atividade
- Problema em etapa anterior, necessita ser refeita
- Erro durante execução da atividade atual
- Problema em unidade de trabalho vizinha
- Grande quantidade de objetos na unidade de trabalho, necessita ser dividida
- Problema nas rotinas
- Outros

## alteracao_fluxo

Camada espacial que armazena as atividades que o operador solicitou uma mudança no fluxo de trabalho. 

# Configuração do usuário

[[/images/usuario.PNG|Modelagem do usuário]]

## usuario

Usuario que executa as atividades do SAP. Possui atributos _nome_, _nome_guerra_, _login_ e _ativo_. Possui um turno de trabalho (_tipo_turno_id_) e um posto ou graduação (_tipo_posto_grad_id_).

O atributo _ativo_ auxilia o gerente de produção a controlar quais usuários ainda estão na produção.

Os usuários são importados a partir do serviço de autenticação.

## perfil producao

Cria um perfil de produção. Possui o atributo _nome_.

## perfil_producao_etapa

Define a prioridade de etapas de um perfil de produção.  Deve ser definida uma etapa (_etapa_id_) e a prioridade correspondente a esta etapa. É associado a um _perfil_producao_ (_perfil_producao_id).

Para um perfil de produção deve-se criar quantos perfil_producao_etapa quanto necessário para definir as possíveis etapas que o perfil de produção pode executar. O ordenamento dessas etapas influencia na fila de produção.

## perfil_producao_operador

Associa um perfil_producao a um operador (_usuario_).

## perfil_bloco_operador

Associa um bloco a um operador (_usuario_). Somente operadores associados podem executar o bloco.

## perfil_dificuldade_operador

Associa um tipo de perfil de dificuldade a ser utilizado em uma subfase de um projeto pelo operador.

Os perfis de dificuldade são:
- Distribuir atividades mais fáceis
- Distribuir atividades mais difíceis
- Distribuir de forma balanceada

A distribuição é baseada no atributo dificuldade da unidade de trabalho.

Tal configuração é opcional.

## fila_prioritaria

Classe utilizada para casos especiais de distribuição de atividades. Ela associa um operador (_usuario_) a uma _atividade_ com uma certa prioridade. Sempre que existir uma atividade na fila prioritária de um operador esta será distribuída em detrimento da fila padrão.

A prioridade permite ordenar multiplas _atividades_ a um operador.

Em geral deve-se utilizar a fila padrão, somente utilizar fila_prioritaria quando por algum motivo se exigir que uma determinada pessoa execute uma determinada tarefa (de forma pontual).

Não respeita restricao_etapa, perfil_producao e ordenamento de etapas.

## fila_prioritaria_grupo

Classe utilizada para casos especiais de distribuição de atividades. Ela associa um _perfil_producao_ a uma _atividade_ com uma certa prioridade. Sempre que existir uma atividade na fila prioritária de perfil de produção esta será distribuída para qualquer usuário daquele perfil em detrimento da fila padrão.

A prioridade permite ordenar multiplas _atividades_ a um perfil de produção.

Em geral deve-se utilizar a fila padrão, somente utilizar fila_prioritaria_grupo quando por algum motivo existirem atividades que não podem ser executadas pelo operador original (por estar de férias por exemplo) e qualquer operador de um determinado perfil puder executar aquela tarefa.

Não respeita restricao_etapa, perfil_producao e ordenamento de etapas.


# Configuração de trabalho

## perfil_requisito_finalizacao

Utilizados para associar um checklist de ações a uma subfase a serem realizadas durante uma etapa. Tal checklist é exibido no plugin Ferramentas de Produção, e somente permite a finalização da atividade se todo o checklist for marcado.

## perfil_fme

Utilizado para associar rotinas do FME a uma subfase.

O serviço do gerenciador do FME deve estar cadastrado no SAP (tabela _gerenciador_fme_)

## perfil_configuracao_qgis

Utilizado para definir configurações do QGIS a uma subfase.

As seguintes configurações estão previstas:
- Grid
- DSGTools - Mão livre
- DSGTools - Seletor Genérico
- DSGTools - Ângulo Retos

## perfil_estilo

Permite a configuração dos estilos disponíveis para uma subfase.

Os estilos devem estar cadastrados no SAP (tabela _layer_styles_)

Múltiplos estilos podem estar associado a uma subfase.

## perfil_regras

Permite a configuração de regras de atributação para uma subfase. 

As regras devem estar cadastradas no SAP (tabela _layer_rules_).

Múltiplos grupos de regras podem estar associado a uma subfase.

## perfil_menu

Permite a configuração de menus de atributação para uma subfase.

Os menus devem estar cadastradas no banco de dados (tabela _qgis_menus_).

Múltiplos menus podem estar associado a uma subfase.

## perfil_model_qgis

Permite a configuração de rotinas para uma subfase.

Os modelos devem estar cadastradas no banco de dados (tabela _qgis_models_).

Múltiplas rotinas podem estar associado a uma subfase.

## perfil_workflow_dsgtools

Permite a configuração de workflows de validação do DSGTools para uma subfase.

Os workflows devem estar cadastradas no banco de dados (tabela _workflow_dsgtools_).

## perfil_propriedades_camada

Associa uma camada do banco de dados de produção a uma etapa. É utilizado para definir que camadas um usuário tem acesso durante a execução de uma etapa.


## camada

Classe que guarda o nome das camadas do banco de dados geográficos de trabalho, por exemplo _constr_edificacao_a_..

Não é fixado os nomes das camadas da ET-EDGV de modo a dar flexibilidade ao uso de outras modelagens, como a EDGV Pro e MGCP.

Camada possui o atributo _alias_ que permite modificar o nome que é exibido para a camada no QGIS.

Camada possui o atributo _documentacao_ que permite informar um link para acesso a documentação daquela camada. O plugin _Ferramentas_de_Produção_ cria um action dinamicamente para abrir o link.

## atributo

Classe que guarda o nome dos atributos de uma determinada camada, e tem objetivo de definir _aliais_ para os atributos. Utilizado principalmente para o projeto MGCP.

## perfil_linhagem

Classe utilizada para exibir a linhagem de produção de uma subfase para uma determinada etapa. A linhagem de produção é exibida no plugin _Ferramenta_Produção_. As seguintes opções estão disponíveis:

- Não exibir usuários na linhagem
- Exibir usuários na linhagem somente para revisores
- Sempre exibir usuários na linhagem

## versao_qgis

Permite definir uma versão mínima do QGIS para login no SAP.

## plugin

Permite definir versões mínimas de plugins para login no SAP.


# Funcionamento da Fila

A distribuição automática de atividades é baseada em uma fila dinâmica que é calculada no momento que o usuário requisita uma nova atividade. Seguindo a ordem de prioridade do bloco, perfil_producao_etapa, perfil de dificuldade (se for o caso), prioridade de unidade de trabalho.

Caso não tenha nenhuma atividade disponível o plugin Ferramentas_Producao avisará o usuário para entrar em contato com Gerente de Produção.

A fila respeita a ordem das etapas em uma subfase, a restricao_etapa, o pre_requisito_subfase, e se a unidade_trabalho está disponível.

## Casos especiais

Utilizando as classes _fila_prioritaria_ e fila_prioritaria_grupo_ pode-se distribuir atividades foram da fila padrão de distribuição, inclusive ignorando a ordem das etapas em uma subfase e a restricao_etapa.

Em geral _fila_prioritaria_ é utilizada para distribuir uma atividade específica para um operador específico, que normalmente ocorre quando uma região é complicada e se deseja que um operador mais experiente a execute.

Em geral _fila_prioritaria_grupo_ é utilizada para distribuir atividade de operadores de férias, normalmente correção, que não seriam distribuídas pelo sistema devido a restricao_etapa.

A _fila_prioritaria_ (individual) tem a maior prioridade de distribuição, sendo seguida pela _fila_prioritaria_grupo_. Após as filas prioritarias o sistema verifica se o existe alguma carta pausada disponível do usuário, e somente então o sistema verifica a fila dinâmica.


# Camadas de acompanhamento

Para cada lote será gerada uma materialized view de acompanhamento no nível produto, podendo ser acompanhado em que fase se encontra o produto.

Para cada subfase será gerada uma materialized view de acompanhamento no nível unidade de trabalho, podendo ser acompanhado em que etapa se encontra a unidade de trabalho.

O gerente deve acompanhar as tabelas problema_atividade e alteracao_fluxo caso algum usuário reporte algum problema.