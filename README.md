# Projeto Backend
Esse projeto é um backend em Node.js para gerenciar usuários, categorias e produtos.

## O que ele faz
- cadastra usuários
- faz login e gera token JWT
- cria, consulta, atualiza e exclui categorias
- cria, consulta, atualiza e exclui produtos
- usa PostgreSQL com Sequelize para armazenar dados

## Como usar
1. Instale dependências:
   - `npm install`
2. Crie o arquivo `.env` com as variáveis de conexão:
   - `PORT`
   - `JWT_SECRET`
   - `JWT_EXPIRES_IN`
   - `DB_HOST`
   - `DB_USER`
   - `DB_PASSWORD`
   - `DB_NAME`
   - `DB_PORT`
   - `DB_DIALECT`

3. Inicie o servidor:
   - `npm start`
   - ou `npm run dev` para modo de desenvolvimento

   Obs:Verfique que o terminal esteja em `/project-root`
   caso não esteje ultilize o comando `cd project-root`

4. Acesse as rotas com base em:
   - `/v1/usuario`
   - `/v1/categoria`
   - `/v1/produto`

## Como testar
- Rode `npm test`