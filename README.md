# Eventos Climáticos

## Sobre o projeto

Este projeto foi desenvolvido como atividade prática da disciplina de Programação Back-End (PBE).

O sistema tem como objetivo realizar o gerenciamento de registros de eventos climáticos, permitindo cadastrar, consultar, listar, atualizar e excluir informações relacionadas aos eventos registrados.

A aplicação utiliza Node.js e Express para desenvolver uma API REST, com integração a banco de dados MySQL e organização do código seguindo o padrão MVC.

## Tecnologias utilizadas

- Node.js
- Express
- JavaScript
- MySQL
- Thunder Client

## Funcionalidades

- Cadastro de eventos climáticos.
- Listagem dos registros cadastrados.
- Consulta de eventos por identificador.
- Atualização de informações.
- Exclusão de registros.
- Integração com banco de dados MySQL.
- Organização da aplicação utilizando o padrão MVC.

## Estrutura do projeto

```text
eventos_climaticos/
│
├── db/
│   └── script.sql
│
├── docs/
│   └── (documentação do projeto)
│
├── src/
│   ├── controllers/
│   ├── models/
│   └── routes/
│
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
├── thunder-collection_registros_climaticos.json
└── README.md
```

## Testes da API

Os testes das rotas foram realizados utilizando o Thunder Client, permitindo verificar o funcionamento das requisições HTTP.

### Prints dos testes

<!-- Adicione aqui os prints dos testes realizados -->

## Banco de dados

O projeto utiliza o MySQL para armazenar os registros dos eventos climáticos.

O script de criação e configuração do banco de dados está disponível na pasta `db`, no arquivo `script.sql`.

## Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/leticiaguarizotolloto/eventos_climaticos.git
```

2. Acesse a pasta:

```bash
cd eventos_climaticos
```

3. Instale as dependências:

```bash
npm install
```

4. Configure o banco de dados MySQL utilizando o script disponível em `db/script.sql`.

5. Inicie o servidor:

```bash
npm start
```

Para iniciar em modo de desenvolvimento:

```bash
npm run dev
```

O servidor será executado na porta 3000.

## Prints da aplicação

### Cadastro de evento
![Cadastro](./docs/cadastro.png)

### Listagem de eventos
![Listagem](./docs/listagem.png)

### Consulta de evento
![Consulta](./docs/consulta.png)

### Atualização de evento
![Atualização](./docs/atualizacao.png)

### Exclusão de evento
![Exclusão](./docs/exclusao.png)
