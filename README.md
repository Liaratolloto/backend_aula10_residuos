# SESI BCD – Aula 10 | Gestão de Resíduos

## Sobre o projeto

Este projeto foi desenvolvido durante a Aula 10 de Banco de Dados, com o objetivo de criar um backend para gerenciar ocorrências relacionadas à gestão de resíduos, utilizando Node.js, Express e MySQL.

## Tecnologias utilizadas

- Node.js
- Express
- MySQL
- MySQL2
- CORS
- JavaScript

## Funcionalidades

O sistema permite realizar operações CRUD (Create, Read, Update e Delete):

- **Cadastrar:** registrar novas ocorrências.
- **Listar:** consultar as ocorrências cadastradas.
- **Atualizar:** modificar informações de uma ocorrência.
- **Excluir:** remover uma ocorrência do banco de dados.

## Prints do projeto

### 1. Diagrama do banco de dados

![Diagrama do banco de dados](./diagrama.jpg)

### 2. Cadastro de ocorrência

![Cadastro de ocorrência](./ocorrencia-cadastrar.jpg)

### 3. Listagem de ocorrências

![Listagem de ocorrências](./ocorrencia-listar.jpg)

### 4. Atualização de ocorrência

![Atualização de ocorrência](./atualizar-ocorrencia.jpg)

### 5. Exclusão de ocorrência

![Exclusão de ocorrência](./ocorrencia-excluir.jpg)

## Estrutura do projeto

- `docs/` – Documentação do projeto.
- `src/` – Arquivos principais do backend.
- `server.js` – Arquivo principal do servidor.
- `package.json` – Dependências e configurações do projeto.

## Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/Liaratolloto/backend_aula10_residuos.git
```

2. Entre na pasta:

```bash
cd backend_aula10_residuos
```

3. Instale as dependências:

```bash
npm install
```

4. Configure o banco de dados MySQL.

5. Inicie o servidor:

```bash
npm start
```
