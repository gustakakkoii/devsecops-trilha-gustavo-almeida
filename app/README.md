# API de Tarefas — Código-base da Trilha de DevSecOps (SACI)

Esta é uma API REST simples de gerenciamento de tarefas (To-Do), em
Node.js + Express, usada como **projeto-alvo** ao longo dos Blocos 2 e 3 da
trilha de DevSecOps.

## Como rodar localmente

Requer Node.js 24. Rode os comandos dentro desta pasta (`app/`):

```bash
npm ci      # instala exatamente as versões do package-lock.json
npm start
# API disponível em http://localhost:3000
```

## Como rodar com Docker

```bash
docker build -t task-api .
docker run --rm -d --name task-api -p 3000:3000 task-api
curl http://localhost:3000/health
docker stop task-api
```

Exemplos de requisições, testes dos ataques corrigidos e como rodar a pipeline e os scanners:
seção **Como rodar o projeto** do [README principal](../README.md#como-rodar-o-projeto).

## Endpoints

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| GET | `/health` | Healthcheck (usado pelo Render) |
| GET | `/api/tasks` | Lista todas as tarefas |
| GET | `/api/tasks/:id` | Busca uma tarefa pelo id |
| POST | `/api/tasks` | Cria uma nova tarefa (`{ "title": "...", "owner": "..." }`) |
| PATCH | `/api/tasks/:id` | Atualiza uma tarefa (campos aceitos: `title`, `done`, `owner`) |
| DELETE | `/api/tasks/:id` | Remove uma tarefa |
| GET | `/api/tasks/filter?done=true&owner=...&q=...` | Filtra tarefas por status, dono e texto do título |
| GET | `/api/ping?host=...` | Diagnóstico de rede (resolve o host via DNS) |
| GET | `/api/files/:filename` | Lê um arquivo da pasta `uploads/` |
