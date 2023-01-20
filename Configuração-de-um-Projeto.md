Antes de iniciar a configuração do projeto é importante ter o plugin [[Ferramentas de Gerência|Uso do plugin Ferramentas de Gerência]]. Nele pode ser utilizada a função `Gerar projeto de acompanhamento` para criar um projeto padrão do QGIS para configuração do SAP.

# Criação da Estrutura do Projeto

O primeiro passo é a criação da estrutura do projeto seguindo os seguintes passos:
1. Adicionar um novo projeto na camada _projeto_.
2. Adicionar um novo _lote_ atrelado a _linha_produção_, _projeto_ e _denominador_escala_. Um lote é um conjunto homogêneo de produtos que terão um mesma linha de produção, e *não* deve conter produtos deferentes (misturar dados vetoriais com cartas topográficas ou ou cartas topográficas e cartas ortoimagens, ou ainda escala diferentes).
3. Criar os _produtos_ associando o _tipo_produto_ e o _lote_. Os produtos são criado com base nos enquadramentos SCN ou especiais dos produtos a serem entregues.
* A camada deve ser de geometria multipolygon
* Os campos obrigatórios são uuid, denominador_escala
* Atentar para unicidade do UUID
4. Criar etapas com base no _tipo_etapa_ associando as subfases existentes utilizando a camada _etapa_. Etapas devem ser ordenadas dentro de uma subfase. Quando houver etapa do tipo _execução_ a mesma deve ser a primeira na ordem da subfase. Quando houve uma etapa do tipo _revisão_ ou _revisão final_ a mesma deve ser conter uma etapa de _correção_ posterior.
5. Definir restrições entre as etapas criadas. As restrições podem ser entre etapas de uma mesma subfase, ou entre subfases distintas. Atentar para cadastrar etapas que ocorrem primeiro em _etapa_anterior_id_.

# Criação das Unidades de Trabalho

Devem ser criadas as unidades de trabalho e suas atividades seguindo os seguintes passos:
1. Definir quais serão os blocos a serem utilizados na produção dos dados e cadastrar na camada _bloco_.
2. Definir banco de dados de produção na camada _dado_producao_, no padrão [IP]:[PORTA]/[NOME_BANCO_DADOS]:. Ex. 10.100.11.101:5432/mapeamento_rj.
3. Criar as unidades de trabalho na camada _unidade_trabalho_, associando a subfase, lote, bloco, dado de produção e definindo a prioridade de execução entre as unidades de mesma subfase. O campo _observacao_ pode ser prenchido e essa informação será apresentada para o operador quando receber  qualquer etapa/atividade que seja associada aquela _unidade_trabalho_. Em geral a _observacao_ de _unidade_trabalho_ é associada a região do enquadramento da unidade de trabalho. Pode ser utilizada a função `Gera unidades de trabalho` do Ferramentas de Gerência para auxiliar a criar os polígonos de UT.
4. Para cada unidade de trabalho devem ser definidas quais etapas serão executadas utilizando a camada _atividade_. Ao criar as atividades somente serão preenchidos os campos _etapa_id_, _unidade_trabalho_id_ e _tipo_situacao_id_, deixando os demais null (_usuario_id_, _data_inicio_ e _data_fim_). O campo _observacao_ pode ser preenchido e essa informação será apresentada para o operador quando receber a atividade para trabalho. Em geral a _observacao_ de _atividade_ é mais voltada ao tipo de trabalho que deve ser executado pelo operador.

Obs.1: Recomenda-se que as _unidade_trabalho_ não sejam polígonos muito complexos (muitos vértices), para evitar problemas com o filtro espacial que será criado ao distribuir a atividade.

Obs.2: É necessário que haja sobreposição entre as unidades de trabalho dentro de uma mesma subfase, de modo que as unidades de trabalho em execução bloqueiem as unidades de trabalho vizinhas para não serem executadas/revisadas enquanto um operador ainda pode alterar os vetores na região da ligação. As regiões vizinhas só serão distribuídas quando não houver nenhum vizinho sendo executado. Isso ocorre devido a configuração de _pre_requisito_subfase_ conter restrições do tipo "região em execução" da subfase com ela mesma.

# Associação de Insumos

Insumos podem ser associados a unidades de trabalho seguindo os seguintes passos:
1. Criar os grupos de insumo, utilizando a camada _grupo_insumo_. A função principal do grupo insumo é facilitar a associação dos insumos às unidade de trabalho.
2. Criar os insumos utilizando a camada _insumo_ (deve ser associado _grupo_insumo_ e _tipo_insumo_).
3. Associar os insumos as unidades de trabalho utilizando a camada _insumo_unidade_trabalho_.


# Criação do Perfil de Produção

O perfil de produção pode ser definido utilizando os seguintes passos:
1. Criar o perfil de produção associando um nome ao mesmo na camada _perfil_producao_
2. Associar etapas ao perfil de produção utilizando _perfil_producao_etapa_

# Importação dos Usuários

A configuração de usuários pode ser definida utilizando os seguintes passos:
1. Os usuários não são criados no SAP. Os mesmos devem ser importados do serviço de autenticação a partir da função `Importar usuários` do plugin Ferramentas de Gerência. Não há a possibilidade de criar os usuários diretamente no SAP.
2. Associar os mesmos ao perfil de produção utilizando a camada _perfil_producao_operador_
3. Após associar ao perfil de produção, é necessário associar os mesmos a um bloco de produção, ordenando a prioridade dos blocos por operador, utilizando a camada _perfil_bloco_operador_.
4. Opcionalmente pode-se associar o operador a um _perfil_perfil_dificuldade_operador_ que estabelece como a dificuldade de unidade de trabalho afeta a fila de distribuição do operador.

# Definição da Sequência de Execução (fila)

A fila de execução pode ser definida utilizando os seguintes passos:
1. Alterar a ordem de prioridade dos blocos na camada _bloco_. **Atenção**, alterações de bloco influenciam em todos os usuários.
2. Alterar a ordem de prioridade das etapas de um perfil de produção na camada _perfil_producao_etapa_.**Atenção**, alterações de etapas influenciam em todos os usuários que tenham o mesmo perfil de produção.
3. Alterar a ordem de prioridade das unidades de trabalho dentro uma mesma subfase na camada _unidade_trabalho_. **Atenção**, alterações de ordem de unidades de trabalho influenciam em todas as etapas que são associadas a unidade de trabalho.

Obs.1: A fila é calculada no momento que o operador demanda nova atividade. Não existe fila pré-determinada para todo o SAP, elas dependem das configurações acima elencadas, e cada operador pode ter uma fila diferente. 

Obs.2: As regras acima são ignoradas quando são usadas as camadas _fila_prioritaria_grupo_ e _fila_prioritaria_ para distribuição em casos especiais. A _fila_prioritaria_grupo_ libera as atividades com prioridade para operadores uma determinado _prefil_producao_. Já a _fila_prioritaria_ estabelece uma atividade com prioridade para um determinado operador específico.

# Configurações das Subfases

Cada atividade a ser distribuída pode ser configurada da seguinte forma:
1. Cadastrar camadas que serão editadas e que existem no banco de dados de produção na camada _camada_.
2. Utilizar a camada _atributo_ para criar alias nos atributos desejados para exibição no QGIS.
3. Utilizar a camada _perfil_propriedades_camada_ para definir quais camadas o usuário terá acesso durante a execução de uma determinada subfase.
4. Utilizar a camada _perfil_estilo_ para definir quais estilos o o usuário terá acesso durante a execução de uma determinada subfase.
5. Utilizar a camada _perfil_menu_ para definir quais menus de classificação o o usuário terá acesso durante a execução de uma determinada subfase.
6. Utilizar a camada _perfil_model_qgis_ ou _perfil_workflow_dsgtools_ para definir quais rotinas de validação o o usuário terá acesso durante a execução de uma determinada subfase.
7. Utilizar a camada _perfil_regras_ para definir quais regras de atributação o o usuário terá acesso durante a execução de uma determinada subfase.
8. Utilizar a camada _perfil_fme_ para definir quais rotinas do FME Manager o o usuário terá acesso durante a execução de uma determinada subfase.
9. Utilizar a camada _perfil_linhagem_ para definir em quais etapas os operadores terão acesso a linhagem daquela subfase.
10. Utilizar a camada _perfil_requisito_finalizacao_ para definir o checklist de finalização de uma determinada subfase.

# Camadas de Acompanhamento

Carregar as camadas de acompanhamento criadas dinamicamente utilizando a função `Carregar camadas de acompanhamento` do Ferramentas de Gerência.
