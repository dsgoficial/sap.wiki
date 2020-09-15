dgeo.plugin
dgeo.versao_qgis
dgeo.atalhos_qgis

único tipo de pré requisito é Região concluída

Tipos de etapa:
Execução
Revisão
Correção
Revisão e Correção

Exibição da linhagem:

- Não exibir usuários na linhagem
- Exibir usuários na linhagem somente para revisores
- Sempre exibir usuários na linhagem

Tipo de restrição:

- Operadores distintos
- Operadores iguais
- Operadores no mesmo turno

Tipo de insumo

- Arquivo (cópia via rede)
- Arquivo (aberto via rede)
- Banco de dados PostGIS
- Insumo físico
- URL
- Serviço WMS
- Serviço WFS
- XYZ Tiles
- Download via HTTP

Tipo de dado de produção

- Dado não controlado pelo SAP
- Banco de dados PostGIS com controle de permissões
- Banco de dados PostGIS

Finalização somente não controlada pelo SAP

Situação da atividade:

- Não iniciada
- Em execução
- Pausada
- Finalizada
- Não finalizada

Estratégia de associação de insumo

- Centroide da unidade de trabalho contido no insumo
- Centroide do insumo contido na unidade de trabalho
- Interseção entre insumo e unidade de trabalho
- Sobreposição entre insumo e unidade de trabalho
- Associar insumo a todas as unidades de trabalho

---

projeto - nome, finalizado
linha_producao - nome, produto
produto -
fase
subfase
pre requisito subfase
etapa
requisito finalizacao
restricao etapa

perfil fime
perfil configuracao qgis
perfil estilo
perfil regras
perfil menu
perfil model qgis
perfil linhagem
camada
atributo
perfil propriedade camada
perfil monitoramento

dado producao
lote
unidade trabalho
grupo insumo
insumo
insumo unidade de trabalho
atividade

perfil producao
perfil producao etapa
perfil producao operador
fila prioritaria
fila prioritaria grupo - trocar nome para perfil
