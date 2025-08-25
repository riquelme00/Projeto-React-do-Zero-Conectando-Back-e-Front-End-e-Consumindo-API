# API de Autenticação e Gestão de Usuários

## Sobre o Projeto

Este projeto consiste em uma API RESTful completa para autenticação e gerenciamento de usuários, construída com **Node.js**, **Express** e **Prisma ORM**, e conectada a um banco de dados **MongoDB**.

A aplicação foi desenvolvida com o objetivo de criar uma base sólida e segura para sistemas que necessitam de controle de acesso, incluindo funcionalidades como:

-   Cadastro de novos usuários
-   Login com validação de credenciais
-   Rotas protegidas que exigem autenticação

## Tecnologias Utilizadas

-   **Node.js**: Ambiente de execução para o JavaScript no servidor.
-   **Express**: Framework para a criação de APIs de forma rápida e organizada.
-   **Prisma**: ORM (Object-Relational Mapper) para a interação com o banco de dados.
-   **MongoDB**: Banco de dados NoSQL utilizado para o armazenamento dos dados.
-   **Dotenv**: Para o gerenciamento de variáveis de ambiente.

## Funcionalidades

-   **Cadastro de Usuários**: Endpoint para a criação de novos usuários, com validação de dados.
-   **Autenticação**: Endpoint de login que retorna um token de acesso para o usuário.
-   **Rotas Protegidas**: Exemplo de rotas que só podem ser acessadas com um token de autenticação válido.

## Como Executar o Projeto

### Pré-requisitos

-   Node.js (v18 ou superior)
-   npm ou Yarn
-   Uma instância do MongoDB (local ou na nuvem, como o MongoDB Atlas)

### Instalação

1.  Clone o repositório:
    ```bash
    git clone [https://github.com/seu-usuario/seu-projeto.git](https://github.com/seu-usuario/seu-projeto.git)
    ```
2.  Navegue até o diretório do projeto:
    ```bash
    cd seu-projeto
    ```
3.  Instale as dependências:
    ```bash
    npm install
    ```
4.  Crie um arquivo `.env` na raiz do projeto e adicione a sua variável de ambiente do banco de dados:
    ```
    DATABASE_URL="sua-url-de-conexao-com-o-mongodb"
    ```
5.  Execute as migrações do Prisma para sincronizar o schema com o banco de dados:
    ```bash
    npx prisma db push
    ```
6.  Inicie o servidor de desenvolvimento:
    ```bash
    npm run dev
    ```

A API estará disponível em `http://localhost:3000`.

## Contato

[Seu Nome] - [Seu Email]

Link do Projeto: [https://github.com/seu-usuario/seu-projeto](https://github.com/seu-usuario/seu-projeto)
