
# Projeto PetShop - Back-End
Bem-vindo ao Projeto PetShop. Somos uma plataforma online dedicada a conectar o seu pet aos melhores produtos do mercado. Nosso objetivo é oferecer itens e medicamentos de excelência com o melhor custo-benefício, ajudando você a cuidar do seu melhor amigo de forma inteligente e econômica. Mais do que um e-commerce, nascemos com a missão de facilitar o acesso à saúde animal e apoiar toda a nossa comunidade de tutores.

## Tecnologias Utilizadas:

#### Neste projeto, utilizamos as seguintes dependências e bibliotecas para o Back-End:

Express: Framework minimalista para Node.js utilizado para o gerenciamento de rotas e requisições HTTP

Prisma ORM: Ferramenta que serve como intermediária entre o Back-End e o Banco de Dados

TypeScript: Adicionado para garantir tipagem estática

JSON Web Token (JWT): Tecnologia utilizada para a geração de tokens seguros

Bcrypt: Biblioteca utilizada para a segurança dos dados, responsável por criptografar as senhas dos usuários antes de salvá-las no banco de dados.

CORS: Middleware utilizado para liberar e controlar o acesso da API, permitindo que o Front-End (mesmo rodando em uma porta diferente) consiga se comunicar com o Back-End com segurança.

TSX: Ferramenta de desenvolvimento para executar arquivos TypeScript diretamente no Node.js em tempo de desenvolvimento, sem a necessidade de uma etapa manual de compilação.

## Como iniciar o Projeto

#### Back-End:

Esse é o arquivo de Back-End do Projeto PetShop, para iniciar o Back-End primeiro rode este comando no terminal para instalar as dependências necessárias:
 
 ``` bash
 npm install
 ```

Este comando lê o arquivo schema.prisma, cria o arquivo do banco de dados local (dev.db) e cria todas as tabelas (como as tabelas de Usuários e Produtos) automaticamente:

``` bash
npx prisma migrate dev
```

Este comando serve para atualizar o Prisma de acordo com o banco de dados. Ele faz com que o TypeScript entenda as tabelas e colunas que você criou, liberando o autocompletar na hora de programar:
 
 ``` bash
 npx prisma generate
 ```

 e depois de carregar coloque este comando para rodar

  ``` bash
 npm run dev
 ```

## Rotas Principais e o que Fazem

### Autenticação e Usuários
POST http://localhost:6767/user — Cria um novo usuário no sistema.

POST http://localhost:6767/auth/login — Realiza o login e gera o token JWT de acesso.

### CRUD de Produtos (Catálogo)
GET http://localhost:6767/products — Lista todos os produtos cadastrados.

POST http://localhost:6767/products — Adiciona um novo produto ao estoque.

PUT http://localhost:6767/products/:id — Atualiza os dados de um produto pelo ID.

DELETE http://localhost:6767/products/:id — Remove um produto do catálogo pelo ID.

### CRUD de Pedidos (Orders)
GET http://localhost:6767/orders — Lista todos os pedidos realizados.

POST http://localhost:6767/orders — Cria um novo pedido com os itens do carrinho.

PUT http://localhost:6767/orders — Atualiza o status de um pedido.

DELETE http://localhost:6767/orders — Cancela/remove um pedido do sistema.