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

### Configuração

1. Crie um arquivo `.env` na raiz do projeto.
2. Adicione as variáveis de ambiente necessárias conforme especificado no arquivo [`.env.example`](backend/.env.example).
3. (Opcional) Atualize os parâmetros de configuração do Sequelize no arquivo [`config.js`](backend/config/config.js).
4. Se você **não** estiver usando PostgreSQL, talvez também precise instalar o driver correspondente ao seu banco de dados:

   <details>
   <summary>Use um dos seguintes comandos para instalar:</summary><br/>

   > Observação: a opção `-w backend` é usada para instalar o pacote no [`package.json`](backend/package.json) do backend.

   ```bash
   npm install -w backend pg pg-hstore  # Postgres (já instalado)
   npm install -w backend mysql2
   npm install -w backend mariadb
   npm install -w backend sqlite3
   npm install -w backend tedious       # Microsoft SQL Server
   npm install -w backend oracledb      # Oracle Database
   ```

   > :information_source: Consulte [Sequelize - Instalação](https://sequelize.org/docs/v6/getting-started/#installing) para obter mais informações.

   ***

   </details>

5. Crie o banco de dados especificado na configuração executando:

   > :warning: Certifique-se de que você já criou um superusuário para o banco de dados.

   ```bash
   npm run sqlz -- db:create
   ```

   ```bash
   npm run sqlz -- db:migrate
   ```

   > :information_source: O comando `npm run sqlz` é um apelido para `npx -w backend sequelize-cli`.
   > Execute `npm run sqlz -- --help` para ver mais comandos disponíveis do `sequelize-cli`.

6. Opcionalmente, você pode executar o comando a seguir para preencher o banco de dados com dados fictícios:

   ```bash
   npm run sqlz -- db:seed:all
   ```

#### Opção: executar PostgreSQL com Docker

Como alternativa ao PostgreSQL instalado diretamente no computador, você pode iniciar um contêiner Docker:

```bash
docker run --name conduit-postgres -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=postgres -p 5432:5432 -d postgres:16
```

Para parar e remover o contêiner posteriormente:

```bash
docker stop conduit-postgres
docker rm conduit-postgres
```

Quando o contêiner estiver ativo, configure o PostgreSQL no arquivo `.env` do backend com os seguintes valores de exemplo:

```dotenv
DEV_DB_USERNAME=postgres
DEV_DB_PASSWORD=postgres
DEV_DB_NAME=database_development
DEV_DB_HOSTNAME=127.0.0.1
DEV_DB_DIALECT=postgres
DEV_DB_LOGGING=true

TEST_DB_USERNAME=postgres
TEST_DB_PASSWORD=postgres
TEST_DB_NAME=database_testing
TEST_DB_HOSTNAME=127.0.0.1
TEST_DB_DIALECT=postgres
TEST_DB_LOGGING=true
```

Em seguida, execute a criação e migração dos bancos normalmente:

```bash
npm run sqlz -- db:create
npm run sqlz -- db:migrate
```

### Uso

#### Servidor de desenvolvimento

Para executar o projeto, siga estas etapas:

1. Na raiz do projeto, inicie o frontend e o backend juntos:

   ```bash
   npm run dev
   ```

   Para iniciar cada parte separadamente, abra dois terminais na raiz do projeto:

   - No primeiro terminal, inicie o backend:

     ```bash
     npm run dev -w backend
     ```

   - No segundo terminal, inicie o frontend:

     ```bash
     npm run dev -w frontend
     ```

2. Com os servidores em execução, abra um navegador e acesse:
   - A página inicial estará disponível em [`http://localhost:3000/`](http://localhost:3000).
   - Os endpoints da API estarão disponíveis em [`http://localhost:3001/api`](http://localhost:3001/api).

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
