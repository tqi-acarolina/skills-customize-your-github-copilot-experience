# 📘 Assignment: Construindo APIs REST com FastAPI

## 🎯 Objective

Aprender a criar uma API REST simples utilizando o framework FastAPI em Python. O estudante irá construir endpoints para manipular dados de uma lista de tarefas (to-do list).

## 📝 Tasks

### 🛠️ Criar Estrutura Básica da API

#### Description
Configure um projeto FastAPI e crie um endpoint inicial que retorna uma mensagem de boas-vindas.

#### Requirements
Completed program should:

- Inicializar um app FastAPI
- Criar endpoint GET `/` que retorna uma mensagem JSON de boas-vindas
- Rodar o servidor localmente

### 🛠️ Endpoints de CRUD para Tarefas

#### Description
Implemente endpoints para criar, listar, atualizar e remover tarefas de uma lista em memória.

#### Requirements
Completed program should:

- Criar endpoint GET `/tasks` para listar todas as tarefas
- Criar endpoint POST `/tasks` para adicionar uma nova tarefa
- Criar endpoint PUT `/tasks/{id}` para atualizar uma tarefa existente
- Criar endpoint DELETE `/tasks/{id}` para remover uma tarefa
- Utilizar modelos Pydantic para validação dos dados

### 🛠️ Documentação Interativa

#### Description
Explore a documentação automática gerada pelo FastAPI e teste seus endpoints.

#### Requirements
Completed program should:

- Acessar a documentação interativa em `/docs`
- Testar todos os endpoints usando a interface
- Adicionar exemplos de requisições/respostas no README
