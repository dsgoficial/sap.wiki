O plugin Ferramentas de Gerência pode ser acessado em [Ferramentas de Gerência](https://github.com/dsgoficial/Ferramentas_Gerencia)

Para utilizar o plugin Ferramentas de Gerência é necessário ser um administrador do SAP.

#  Gerência Projeto

## Abrir atividade

Abre a atividade pelo ID.

Utilizar uma view de acompanhamento e selecionar uma unidade de trabalho para pegar o ID da atividade.

## Abrir atividade operador

Abre a atividade de um operador, podendo ser a atual ou a próxima.

## Bloquear unidade de trabalho

Tais unidades de trabalho não farão parte da fila de distribuição.

## Desbloquear unidades de trabalho

Tais unidades de trabalho voltarão a fazer parte da fila de distribuição.

## Pausar atividades em execução

Interrompe a execução da atividade, tornando o registro atual "não finalizado" e criando um novo registro "pausado". 

Pode ser utilizado por exemplo se um operador entrou de férias para não contabilizar o tempo de produção.

Atividades pausadas não serão distribuídas para outros operadores.

## Reiniciar atividades em execução ou pausadas

Torna o registro atual "não finalizado" e cria um novo registro "não iniciado".

Deve ser utilizado para trocar o operador atual de uma atividade.

## Definir atividades prioritárias

Utilizado para definir uma atividade prioritária para um operador.

Utilizar uma view de acompanhamento e selecionar uma unidade de trabalho para pegar o ID da atividade.

## Definir atividades prioritárias de grupo

Utilizado para definir uma atividade prioritária para todos os operadores de um perfil de produção.

Utilizar uma view de acompanhamento e selecionar uma unidade de trabalho para pegar o ID da atividade.


## Avançar atividades para próxima etapa

Avança atividades que não estão em execução ou não estão em filas prioritárias para a etapa desejada.

Utilizar uma view de acompanhamento e selecionar uma unidade de trabalho para pegar o ID da atividade.

## Retornar atividades para etapa anterior

É utilizada em atividades concluídas para tornar elas não iniciadas, e assim serem executadas novamente.

A opção manter usuário faz a atividade ficar pausada para o mesmo usuário que a executou, sendo assim a próxima prioridade do operador.

## Preencher Observações
## Carregar camadas de acompanhamento

Pode ser utilizada a opção _Projetos em andamento_ para restringir o carregamento a somente projetos em andamento.

## Criar telas de acompanhamento

Em desenvolvimento.

## Redefinir permissões

Executa as regras de permissão novamente para banco de dados com permissão controladas via SAP.

## Revogar permissões

Remove todas as permissões de um determinado banco de dados.

## Copiar configurações para modo local

Em desenvolvimento.

# Criação do Projeto

## Gerar projeto de acompanhamento

Baixa um QPT padrão para auxiliar na configuração do SAP.

## Gerenciador de estilos

Associa estilos à camadas no SAP.

## Configurar perfil de estilos

Associa estilos a subfases e lotes no SAP.

## Gerenciador de modelos

Adiciona modelos do QGIS no SAP.

## Configurar perfis de modelos

Associa modelos do QGIS a subfases e lotes no SAP.

## Gerenciador de regras

Adiciona regras de atributação no SAP.

## Configurar perfis de regras

Associa regras de atributação a subfases e lotes no SAP.

## Configurar servidores do gerenciador FME

Adicionar um servidor do gerenciador do FME
## Configurar perfil de rotinas FME

Associa rotinas do FME carregadas no gerenciador do FME a subfases e lotes no SAP.

## Gera unidades de trabalho

Gera uma camada temporária para ser carregada como unidade de trabalho. Pode ser definido tamanho das unidades e sobreposição entre elas.

Tais poligonos podem ser corrigidos manualmente conforme necessidade e posteriormente copiados para a camada de unidade de trabalho.

## Carregar unidades de trabalho

Carrega polígonos de unidade de trabalho no SAP.
## Copiar unidades de trabalho

Copia unidades de trabalhos entre diferentes etapas.

## Criar atividades

Cria atividade de uma determinada etapa para as unidades de trabalho selecionadas.

## Deletar atividades

Deleta atividades não iniciadas.

## Importar usuários

Importa usuários do serviço de autenticação.

## Sincronizar informações de usuários

Atualiza as informações do usuário com o serviço de autenticação

## Modificação permissões dos usuários

Modifica as permissões de acesso ao Ferramentas de Produção e Ferramentas de Gerência

## Importar camadas
## Configurar camadas
## Alterar Bloco

Altera o bloco associado as unidades de trabalho selecionadas

## Criar produtos

Carrega polígonos de produtos no SAP.

## Associar insumos

Associa insumos a unidades de trabalho.

## Deletar insumos

Deleta insumos associados a unidades de trabalho.

## Deletar unidades de trabalho

Deleta unidades de trabalho sem atividades associadas.

## Associar usuários a blocos

Associa usuários aos blocos que eles podem executar.

## Associar usuário à perfil de produção 

Associa um perfil de produção ao usuário. Permite também a criação de perfis.

## Gerenciador de menu

Adiciona menus de digitalização ao SAP

## Configurar perfis de menu

Associa menus de digitalização a subfases e lotes.

# Zona de Perigo

## Remover feições em área

Utilizado para remover todas as feições de todas as camadas carregadas que intersectem com o polígono, clipando ou não.

## Limpar atividades do usuário

Deleta todas as atividades de um usuário.