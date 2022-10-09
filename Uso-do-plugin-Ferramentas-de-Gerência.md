O plugin Ferramentas de Gerência pode ser acessado em [Ferramentas de Gerência](https://github.com/dsgoficial/Ferramentas_Gerencia)

Para utilizar o plugin Ferramentas de Gerência é necessário ser um administrador do SAP.

#  Gerência Projeto

## Abrir atividade
## Abrir atividade operador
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
## Retornar atividades para etapa anterior

É utilizada em atividades concluídas para tornar elas não iniciadas, e assim serem executadas novamente.

A opção manter usuário faz a atividade ficar pausada para o mesmo usuário que a executou, sendo assim a próxima prioridade do operador.


## Preencher Observações
## Carregar camadas de acompanhamento

Pode ser utilizada a opção _Projetos em andamento_ para restringir o carregamento a projetos em andamento.

## Criar telas de acompanhamento

## Redefinir permissões

Executa as regras de permissão novamente para banco de dados com permissão controladas via SAP.

## Revogar permissões

Remove todas as permissões de um determinado banco de dados.

## Copiar configurações para modo local


# Criação do Projeto

## Gerar projeto de acompanhamento
## Gerenciador de estilos
## Configurar perfil de estilos
## Gerenciador de modelos
## Configurar perfis de modelos
## Gerenciador de regras
## Configurar perfis de regras
## Configurar servidores do gerenciador FME
## Configurar perfil de rotinas FME
## Gera unidades de trabalho

Gera uma camada temporária para ser carregada como unidade de trabalho. Pode ser definido tamanho das unidades e sobreposição entre elas.

Tais poligonos podem ser corrigidos manualmente conforme necessidade e posteriormente copiados para a camada de unidade de trabalho.

## Carregar unidades de trabalho
## Copiar unidades de trabalho
## Criar atividades
## Importar usuários

Para sincronizar as informações de usuários do SAP com o Serviço de Autenticação utilizar a função `Sincronizar informações de usuários`.

Para ativar/desativar usuários e para definir administradores do SAP utilizar a função `Modificar permissões de usuários`. Somente administradores do SAP podem utilizar as Ferramentas de Gerência.


## Sincronizar informações de usuários
## Modificação permissões dos usuários
## Importar camadas
## Configurar camadas
## Alterar lote
## Criar produtos
## Associar insumos
## Deletar insumos
## Deletar unidades de trabalho
## Associar usuários a projetos
## Associar usuário à perfil de produção 


# Zona de Perigo

## Remover feições em área

## Limpar atividades do usuário

## Deletar atividades


