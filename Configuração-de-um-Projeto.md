# Criação da Estrutura do Projeto

O primeiro passo é a criação da estrutura do projeto seguindo os seguintes passos:(OK)
1. Adicionar um novo projeto na camada _projeto_.(OK)
2. Adicionar um novo _lote_ atrelado a _linha_produção_, _projeto_ e _escala_. Um lote é um conjunto de produtos homogêneos que terão um mesmo modo de produção, e *não* deve conter produtos deferentes (mistura dados veotirias com cartas topos ou ou cartas topo e cartas orto, ou ainda escala diferentes).(OK)
3. Criar os _produtos_ associando o _tipo_produto_ e o _lote_. Os produtos são criado com base nos equadramentos SCN ou especiais dos produtos a serem entregues.(OK)
4. Criar etapas com base no _tipo_etapa_ associando as subfases existentes utilizando a camada _etapa_. Etapas devem ser ordenadas dentro de uma subfase. Quando houver etapa do tipo _execução_ a mesma deve ser a primeira na ordem da subfase.(OK)
5. Definir restrições entre as etapas criadas. As restrições podem ser entre etapas de uma mesma subfase, ou entre subfases distintas. Atentar para cadastrar etapas que ocorrem primeiro em _etapa_anterior_id_.(OK)


# Criação das Unidades de Trabalho

Devem ser criadas as unidades de trabalho e suas atividades seguindo os seguintes passos:(OK)
1. Definir quais serão os blocos a serem urilizados na produção dos dados e cadastrar na camada _bloco_.(OK)
2. Definir banco de dados de produção na camada _dado_producao_, no padrão ip.do.servidor.dados:porta/nome_do_banco:. Ex. 10.100.11.101:5432/nome_do_banco.(OK)
3. Criar as unidades de trabalho na camada _unidade_trabalho_, associando a subfase, lote, bloco, e dado de produção e definindo a prioridade de execução entre as unidades de mesma subfase. O campo _observacao_ pode ser prenchido e essa informação será apresentada para o operador quando receber  qualquer etapa/atividade que seja associada aquela _unidade_trabalho_. Em geral a _observacao_ de _unidade_trabalho_ é mais associada a região do enquadramento da unidade de trabalho.(OK)
4. Para cada unidade de trabalho devem ser definidas quais etapas serão executadas utilizando a camada _atividade_. Ao criar as atividades somente serão preenchidos os campos _etapa_id_, _unidade_trabalho_id_ e _tipo_situacao_id_, deixando os demais null (_usuario_id_, _data_inicio_ e _data_fim_). O campo _observacao_ pode ser prenchido e essa informação será apresentada para o operador quando receber a atividade para trabalho. Em geral a _observacao_ de _atividade_ é mais voltada ao tipo de trabalho que deve ser executado pelo operador.(OK)

O passo 3 e 4 podem ser feitos em lote conforme é descrito em [[Automatização da configuração|Automatização da configuração]].

# Associação de Insumos

Insumos podem ser associados a unidades de trabalho seguindo os seguintes passos:(OK)
1. Criar os grupos de insumo, utilizando a camada _grupo_insumo_. A função principal do grupo insumo é facilitar a associação dos insumos às unidade de trabalho.(OK)
2. Criar os insumos utilizando a camada _insumo_ (deve ser associado _grupo_insumo_ e _tipo_insumo_).(OK)
3. Associar os insumos as unidades de trabalho utilizando a camada _insumo_unidade_trabalho_.(OK)

Os passos 2 e 3 podem ser feitos em lote conforme é descrito em [[Automatização da configuração|Automatização da configuração]].

# Criação do Perfil de Produção

O perfil de produção pode ser definido utilizando os seguintes passos:(OK)
1. Criar o perfil de produção associando um nome ao mesmo na camada _perfil_prodcao_(OK)
2. Após importar os usuários é necessário associar os mesmos ao perfil de produção utilizando a camada _perfil_producao_operador_.(OK)

# Criação dos Usuários

A configuração de usuários pode ser definida utilizando os seguintes passos:(OK)
1. Os usuários não são criados no SAP. Os mesmos devem ser importados do serviço de autentcação a partir do plugin _ferramentas_de_gerencia_. Não há a possibilidade de criar os usuários diretamente no SAP.(OK)
2. definir quais etapas cada perfil pode executar e definir a prioridade dentro de cada perfil, utilizando a camada _perfil_producao_etapa_.(OK)
3. Após associar ao perfil de produção, é necessário associar os mesmos ao projeto, ordenando a prioridade dos projetos por operador, utilizando a camada _perfil_projeto_operador_.(OK)

# Definição da Sequência de Execução

A fila de execução pode ser definida utilizando os seguintes passos:(OK)
1. Alterar a ordem de prioridade de projetos, por usuários, na camada perfil_projeto_operador.(OK)
2. Alterar a ordem de prioridade dos blocos na camada _bloco_. **Atenção**, alterações de bloco influenciam em todos os usuários.(OK)
3. Alterar a ordem de prioridade das etapas de um perfil de produção na camada _perfil_producao_etapa_.**Atenção**, alterações de etapas influenciam em todos os usuários que tenham o mesmo perfil de produção.(OK)
4. Alterar a ordem de prioridade das unidades de trabalho dentro uma mesma subfase na camada _unidade_trabalho_. **Atenção**, alterações de ordem de unidades de trabalho influenciam em todas as etapas que são asociadas a unidade de trabalho.(OK)

As regras acima são ignoradas quando são usadas as camadas _fila_prioritaria_grupo_ e _fila_prioritaria_ para distribuição em casos especiais.

# Configurações das Atividades

Cada atividade a ser distribuída pode ser configurada da seguinte forma:
1. Cadastrar camadas que serão editadas e que existem no banco de dados de produção na camada _camada_.
2. Utilizar a camada _perfil_propriedades_camada_ para definir quais camadas o usuário terá acesso durante a execução de uma determinada etapa.
3. Utilizar a camada _perfil_estilo_ para definir quais estilos o o usuário terá acesso durante a execução de uma determinada etapa.
4. Utilizar a camada _perfil_menu_ para definir quais menus de classificação o o usuário terá acesso durante a execução de uma determinada etapa.
5. Utilizar a camada _perfil_rotina_ para definir quais rotinas de validação o o usuário terá acesso durante a execução de uma determinada etapa.
6. Utilizar a camada _perfil_regras_ para definir quais regras de atributação o o usuário terá acesso durante a execução de uma determinada etapa.
7. Utilizar a camada _perfil_fme_ para definir quais rotinas do FME Manager o o usuário terá acesso durante a execução de uma determinada etapa.
8. Utilizar a camada _perfil_linhagem_ para definir em quais etapas os operadores terão acesso a linhagem daquela subfase. **(em desenvolvimento)**
9. Utilizar a camada _perfil_monitoramento_ para definir qual tipo de monitoramento será aplicado a determinada etapa. **(em desenvolvimento)**
10. Utilizar a camada _atributo_ para criar alias nos atributos desejados para exibição no QGIS.
11. Utilizar a camada _requisito_finalizacao_ para definir o checklist de finalização de uma determinada etapa.

# Camadas de Acompanhamento

Carregar as camadas de acompanhamento criadas dinamicamente no schema _acompanhamento_. Mais informações sobre camadas de acompanhamento e outras configurações do projeto em [[Personalização do Projeto QGIS|Personalização do Projeto QGIS]].

# Camadas adicionais para fins de geração de metadados

**(Em desenvolvimento)**

# Camadas adicionais para criação de questionários

**(Em desenvolvimento)**

# Camadas adicionais para fins de Relatório Técnico Mensal

**(Em desenvolvimento)**
1. Preenchimento da camada _meta_anual_ para cada fase de cada projeto para o ano atual.
2. Utilização da camada _perda_recurso_humano_ para informar perda de tempo de produção de certos operadores.