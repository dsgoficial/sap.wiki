O plugin Ferramentas de Produção pode ser acessado em [Ferramentas de Produção](https://github.com/dsgoficial/Ferramentas_Producao)

Para habilitar o download de insumos em ambientes linux, instalar os seguintes pacotes: smbc, python-smbc e python3-smbc.

# Login

O plugin habilita um botão adicional no QGIS, que ao usuário clicar abre a tela do login. Basta o usuário preencher o endereço do serviço do SAP, seu usuário e senha do serviço de autenticação.

**Atentar para utilizar http:// no endereço do SAP**

[[/images/login.PNG|Login]]

# Iniciando uma atividade

Após efetuar o login, o sistema verificará se já existe uma atividade em execução para o usuário. Caso não exista o sistema perguntará se o usuário deseja iniciar uma nova atividade.

Após o inicio da atividade aparecerá a tela principal do sistema, onde aparece o nome da atividade a ser realizada e observações sobre a atividade se for o caso.

[[/images/atividade.PNG|Atividade]]

Após finalizar uma atividade o sistema também perguntará se o usuário deseja iniciar uma nova atividade.

# Carregando camadas e insumos

O botão `Carregar Camadas` carrega as camadas e estilos necessários para o usuário. No botão `?` pode ser verificado as camadas que irão ser carregadas.

As camadas são carregadas organizadas alfabeticamente e por geometria. Em todas as camadas é aplicado um filtro espacial conforme a unidade de trabalho correspondente. Também é criada uma camada virtual de moldura.

Caso o usuário deseje apenas trocar os estilos de uma conjunto de camadas já carregados não é necessário remover as camadas e carregar novamente. O sistema detectará que as camadas já estão carregadas e aplicará a troca de estilos.

O usuário pode selecionar múltiplos insumos, e clicar em `Carregar Insumos`. O FP baixará os insumos se necessário e irá carregar.
O usuário deve atentar para utilizar pastas sem caracteres especiais ou espaços para salvar os insumos.

# Executando Rotinas

Na divisão de rotinas são acessadas as rotinas do FME e as rotinas do _perfil_model_qgis_, sendo opaco para usuário qual o tipo de rotina está sendo executada. Os parâmetros também são preenchidos automaticamente pelo plugin.

Após a execução da rotina aparecerá uma mensagem informando se ela foi realizada com sucesso.

# Regras de Atributação e Estatística de Regras

Caso tenha regras de atributação definidas, ao carregar as camadas podem ser carregadas um ou mais conjuntos de regras de atributação. Tais regras serão avaliadas na tabela de atributos e ao formulário de feições, atribuindo cores a atributos que falharam uma determinada regra.

A aba estatística de regras permite que o usuário veja um sumário de que camadas possuem feições que falharam algum grupo de regras de atributação.

Uma rotina será adicionada para verificar as estatísticas de regras.

# Linhagem

Na aba `Linhagem` o usuário pode verificar a atividades realizadas naquela região geográfica.

# Atalhos

Na aba `Atalhos` o usuário pode verificar os atalhos que o Ferramentas de Produção define como padrão no QGIS.

# Menu de classificação

Caso tenham menus de classificação definidos eles podem ser acessados a partir do botão `Carregar menu`. O botão abrirá o menu com a configuração disponível.

# Workflows

Caso tenham workflows definidos eles podem ser acessados a partir de configurar Workflows.

# Grid de revisão

Automatiza o uso do Grid de revisão do DSGTools.

# Finalizando uma atividade

Uma vez que o usuário completou a atividade ele pode finalizar na tela principal do sistema clicando no botão `Finalizar`, confirmando seu login para finalizar a atividade de fato.

Caso tenha um problema na atividade o usuário pode utilizar `Reportar problema` informando o tipo de problema e uma breve descrição. A atividade será pausada e bloqueada, e o usuário receberá uma nova atividade. O gerente deve verificar o problema, e desbloquear a atividade quando resolvido.

# Outras funcionalidades

## Bloqueio de edição fora da moldura

O Ferramenta de Produção não permite a edição de feições fora da moldura.

## Aviso para salvar

A cada 5 minutos, caso alguma camada tenha feições não salvas aparecerá um aviso relembrando o usuário de salvar.