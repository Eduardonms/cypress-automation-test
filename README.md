# ![RealWorld Example App](logo.png)

> **Base de código em React / Vite + SWC / Express.js / Sequelize / PostgreSQL contendo exemplos do mundo real (CRUD, autenticação, padrões avançados etc.) e seguindo a especificação e a API do [RealWorld](https://realworld.io/).**

Este projeto foi criado para demonstrar uma aplicação full stack completa desenvolvida com **React / Vite + SWC / Express.js / Sequelize / PostgreSQL**, incluindo operações CRUD, autenticação, roteamento, paginação e muito mais.

**[Aplicação de demonstração](https://conduit-realworld-example-app.fly.dev/)&nbsp;&nbsp;|&nbsp;&nbsp;[Com Create React App](https://github.com/TonyMckes/conduit-realworld-example-app/tree/create-react-app)&nbsp;&nbsp;|&nbsp;&nbsp;[Outros exemplos do RealWorld](https://codebase.show/projects/realworld?category=fullstack)**

> Para mais informações sobre como este projeto funciona com outros frontends/backends, visite o repositório [RealWorld](https://github.com/gothinkster/realworld).

---

## Primeiros passos

Estas instruções ajudarão você a instalar e executar o projeto em seu computador para desenvolvimento e testes.

### Pré-requisitos

Antes de executar o projeto, certifique-se de que as seguintes ferramentas e softwares estejam instalados em seu computador:

- Editor de texto/IDE (por exemplo, VS Code, Sublime Text ou Atom)
- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/en/download/) `v18.11.0+`
- [NPM](https://www.npmjs.com/) (geralmente incluído no Node.js)
- Banco de dados SQL
- (Opcional) [Docker](https://www.docker.com/products/docker-desktop/) para executar o PostgreSQL em um contêiner

### Instalação

Para instalar o projeto em seu computador, siga estas etapas:

1. Clone o repositório em sua máquina local.

   ```bash
   git clone https://github.com/TonyMckes/conduit-realworld-example-app.git
   ```

2. Acesse o diretório do projeto.

   ```bash
   cd conduit-realworld-example-app
   ```

3. Instale as dependências do projeto executando o comando:

   ```bash
   npm install
   ```

### Configuração do banco de dados

O backend usa PostgreSQL. Você pode executá-lo instalado diretamente no computador ou em um contêiner Docker. O driver do PostgreSQL já está incluído nas dependências do projeto.

Escolha uma das opções abaixo. Em ambas, configure as credenciais em `backend/.env` (crie esse arquivo; ele não deve ser enviado ao Git):

```dotenv
PORT=3001
JWT_KEY=use-uma-chave-local

DEV_DB_USERNAME=postgres
DEV_DB_PASSWORD=postgres
DEV_DB_NAME=database_development
DEV_DB_HOSTNAME=127.0.0.1
DEV_DB_DIALECT=postgres
DEV_DB_LOGGING=false
```

Altere usuário e senha para corresponderem à sua instalação do PostgreSQL. O usuário configurado precisa ter permissão para criar o banco de dados.

#### Opção 1: PostgreSQL instalado no computador (sem Docker)

1. Instale o PostgreSQL e inicie o serviço.
2. Crie ou escolha um usuário com permissão para criar bancos de dados.
3. Configure `backend/.env` com o usuário, a senha e o host desse PostgreSQL. Para uma instalação local, o host geralmente é `127.0.0.1`.
4. Siga as etapas de [criação do banco e inicialização do projeto](#criar-o-banco-e-iniciar-o-projeto).

#### Opção 2: PostgreSQL com Docker

1. Instale e inicie o Docker Desktop (ou outro runtime compatível).
2. Crie e inicie o contêiner PostgreSQL:

   ```bash
   docker run --name conduit-postgres -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=postgres -p 5432:5432 -d postgres:16
   ```

3. Use as credenciais correspondentes no arquivo `backend/.env` mostrado acima.
4. Siga as etapas de [criação do banco e inicialização do projeto](#criar-o-banco-e-iniciar-o-projeto).

O contêiner continua disponível após parar o Docker. Para pará-lo e iniciá-lo novamente:

```bash
docker stop conduit-postgres
docker start conduit-postgres
```

> **Atenção:** não remova o contêiner se quiser preservar os dados locais do banco.

#### Criar o banco e iniciar o projeto

Execute os comandos abaixo na pasta raiz do repositório, depois de iniciar o PostgreSQL e configurar `backend/.env`:

```bash
npm run sqlz -- db:create
npm run sqlz -- db:migrate
npm run dev
```

O primeiro comando cria o banco de desenvolvimento, o segundo aplica as migrações e o terceiro inicia o frontend e o backend. O comando `npm run sqlz` executa o Sequelize CLI; use `npm run sqlz -- --help` para consultar outros comandos.

Opcionalmente, carregue dados de exemplo:

```bash
npm run sqlz -- db:seed:all
```

Para executar o backend e o frontend separadamente, abra dois terminais na raiz do repositório e use `npm run dev -w backend` em um e `npm run dev -w frontend` no outro.

### Uso

#### Servidor de desenvolvimento

Depois de concluir as etapas de [configuração do banco](#configuração-do-banco-de-dados), execute `npm run dev` na raiz do repositório. Com os servidores em execução:

- A página inicial estará disponível em [`http://localhost:3000/`](http://localhost:3000).
- Os endpoints da API estarão disponíveis em [`http://localhost:3001/api`](http://localhost:3001/api).

Se a porta 3000 já estiver ocupada, o Vite selecionará outra porta disponível e exibirá o endereço no terminal. Mantenha livre a porta 3001 para a API.

#### Executando os testes

Para executar os testes unitários, use o seguinte comando na raiz do projeto:

```bash
npm run test
```

#### Executando os testes E2E com Cypress

Os testes E2E e os comandos do Cypress ficam na pasta `testAutomation`. Instale as dependências e execute os comandos a partir dessa pasta:

```bash
cd testAutomation
npm install
```

- Para abrir o Cypress com a configuração local:

  ```bash
  npm run run:e2e:local
  ```

- Para abrir o Cypress com a configuração de produção:

  ```bash
  npm run open:e2e:prod
  ```

- Para executar os testes de produção no terminal:

  ```bash
  npm run run:e2e:prod
  ```

Para os testes locais, inicie também o frontend e o backend, conforme as instruções acima. A configuração local está em [`cypress_dev.config.js`](testAutomation/cypress_dev.config.js); ela precisa definir `baseUrl` como `http://localhost:3000` para que os testes que usam caminhos relativos acessem a aplicação local. Os testes ficam em [`testAutomation/cypress/e2e/`](testAutomation/cypress/e2e/).

#### Produção

O comando a seguir cria a versão de produção da aplicação:

```bash
npm run start
```

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para obter detalhes.

## Agradecimentos

- [RealWorld](https://realworld.io/)
- [RealWorld (GitHub)](https://github.com/gothinkster/realworld)
- [CodebaseShow](https://codebase.show/)
- [Como escrever um bom README](https://bulldogjob.com/news/449-how-to-write-a-good-readme-for-your-github-project)
