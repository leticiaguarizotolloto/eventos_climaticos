# Eventos Climáticos

## Sobre o projeto

Projeto desenvolvido como atividade prática da disciplina de Programação Back-End (PBE).

O sistema tem como objetivo realizar o gerenciamento de eventos climáticos, permitindo registrar, consultar, atualizar e excluir informações sobre eventos, além de gerenciar os usuários da aplicação.

A aplicação foi desenvolvida utilizando Node.js, Express e MySQL, seguindo o padrão de arquitetura MVC (Model-View-Controller).

## Tecnologias utilizadas

- Node.js
- Express
- JavaScript
- MySQL
- Thunder Client

## Funcionalidades

- Cadastro de eventos climáticos.
- Listagem de eventos.
- Alteração de eventos cadastrados.
- Exclusão de eventos.
- Listagem de usuários.
- Exclusão de usuários.
- Resumo dos eventos climáticos.
- Integração com banco de dados MySQL.

## Estrutura do projeto

```text
eventos_climaticos/
│
├── db/
│   └── script.sql
│
├── docs/
│   ├── alterar_evento.png
│   ├── cadastrar_evento.png
│   ├── diagrama (2).png
│   ├── excluir_evento.png
│   ├── excluir_usuario.png
│   ├── listar_eventos.png
│   ├── listar_usuario.png
│   ├── merderconceitual.png
│   └── resumo_eventos.png
│
├── src/
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

## Modelo Entidade-Relacionamento (MER/DER)

Diagrama conceitual utilizado para representar a estrutura do banco de dados.

![Diagrama conceitual](./docs/merderconceitual.png)

Diagrama complementar:

![Diagrama](./docs/diagrama%20(2).png)

## Prints da aplicação

### Cadastro de evento

![Cadastrar evento](./docs/cadastrar_evento.png)

### Listagem de eventos

![Listar eventos](./docs/listar_eventos.png)

### Alteração de evento

![Alterar evento](./docs/alterar_evento.png)

### Exclusão de evento

![Excluir evento](./docs/excluir_evento.png)

### Resumo dos eventos

![Resumo de eventos](./docs/resumo_eventos.png)

### Listagem de usuários

![Listar usuários](./docs/listar_usuario.png)

### Exclusão de usuário

![Excluir usuário](./docs/excluir_usuario.png)

## Banco de dados

O banco de dados utilizado é o MySQL. O script de criação e configuração está disponível na pasta `db`, no arquivo `script.sql`.

## Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/leticiaguarizotolloto/eventos_climaticos.git
```

2. Entre na pasta do projeto:

```bash
cd eventos_climaticos
```

3. Instale as dependências:

```bash
npm install
```

4. Execute o script SQL no MySQL.

5. Inicie o servidor:

```bash
npm start
```
