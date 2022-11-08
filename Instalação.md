# Instalação do NodeJS

O serviço do SAP foi testado no NodeJS versão 16.15. Instalar esta versão, ou versão LTS superior.
É necessário o NodeJS, e o NPM (https://www.npmjs.com/), normalmente instalados juntos.

## Windows

Basta realizar o download do instalador no site https://nodejs.org/en/

Caso haja dúvida se já possui node e o npm instalados, é possível verificar digitando `node -v` e `npm -v` no terminal. 
Se o node estiver instalado o comando `node -v` irá retornar v<version>, por exemplo "v18.12.1" (Deve ser igual ou superior 18.12.1). Se o npm estiver instalado o comando `npm -v`  irá retornar apenas <version>, por exemplo "8.19.2".

## Linux

Nas distribuições baseadas em Ubuntu, os repositórios das versões 16.04 e 18.04 não possuem a versão adequada para o sap. Sendo assim, é necessário adicionar repositórios adicionais por meio do recurso curl:

`sudo apt-get install curl`

`curl -sL https://deb.nodesource.com/setup_10.x | sudo bash -`

Em seguida, rodar o comando:

`sudo apt-get install nodejs`

Nas distribuições baseadas em CentOS, o repositório para versões 7 e 8 não possuem a versão adequada. De forma similar, os comandos necessários são:

`sudo yum install curl`

`curl -sL https://rpm.nodesource.com/setup_10.x | sudo bash -`

`sudo yum install nodejs`

## Configuração do proxy

Caso se utilize um servidor proxy pode ser necessário configurar as variáveis de proxy:

`SET HTTP_PROXY=http://{user}:{password}@{server}:{port}`

`SET HTTPS_PROXY=http://{user}:{password}@{server}:{port}`

# Instalação do Serviço do SAP

É necessário que exista um banco de dados PostgreSQL instalado. Não necessariamente precisa ser na mesma máquina que o serviço do SAP, porém deve ser possível ter o acesso via rede. O serviço foi testado nas versões 9.5, 9.6 e 10.6.

Deve existir um [Serviço de Autenticação](https://github.com/1cgeo/auth_server) em funcionamento.

Instalar [PM2](http://pm2.keymetrics.io/) de forma global: `npm install pm2 -g`

Realizar o download do repositório e extrair o conteúdo.

Navegar até a pasta executar o comando `npm run install-all` para instalar as dependências. É necessário acesso a internet. Dependendo da rede pode ser necessário a configuração de proxy.

Executar o comando `npm run build` para criação de uma build do cliente web.

Executar o comando `npm run config` para configurar o serviço. Uma série de perguntas será feita e ao final o banco de dados PostgreSQL que persiste os dados do serviço e o arquivo de configuração serão criados. As seguintes perguntas serão feitas:

1. Qual endereço de IP do banco de dados PostgreSQL?
2. Qual a porta do banco de dados PostgreSQL?
3. Qual o nome do usuário do PostgreSQL para interação com o SAP (já existente no banco de dados e ser superusuario)?
4. Qual a senha do usuário do PostgreSQL para interação com o SAP?
5. Qual o nome do banco de dados do SAP?
6. Qual a porta do serviço do SAP?
7. Deseja criar o banco de dados do SAP?
8. Qual a URL do serviço de autenticação (iniciar com http:// ou https://)?
9. Qual o nome do usuário já existente Serviço de Autenticação que será administrador do SAP?
10. Qual a senha do usuário já existente Serviço de Autenticação que será administrador do SAP?

Executar o comando `npm run start` para iniciar o serviço utilizando PM2.

# Configuração do Projeto

Passo a passo para configurar um projeto em [[Configuração de um Projeto|Configuração de um Projeto]].

Mais informações sobre o sistema em [[Descrição do sistema|Descrição do sistema]].

# Plugin QGIS

## Ferramentas de Produção

Os operadores deverão utilizar o plugin [Ferramentas de Produção](https://github.com/dsgoficial/Ferramentas_Producao) no QGIS para se comunicar com o SAP.

Mais informações em [[Uso do plugin Ferramentas de Produção|Uso do plugin Ferramentas de Produção]].

## Ferramentas de Gerência

Para configurar o SAP é recomendável o plugin [Ferramentas de Gerência](https://github.com/dsgoficial/Ferramentas_Gerencia).

Mais informações em [[Uso do plugin Ferramentas de Gerência|Uso do plugin Ferramentas de Gerência]].