<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Docker To-Do: Task manager with React, Express and MySQL in Docker"></p>

A personal task manager ("Mis Tareas") with a React client, an Express REST API and a MySQL database, wired together with Docker Compose. Published by Carlos Mora in June 2024.

> **Status:** finished in 2024. Kept as an archive; not maintained.

## What it does

- Lists tasks, creates them, edits their title and description, and deletes them.
- Marks a task as done or not done; done tasks show a check mark.
- Exposes a REST API under `/api` (`GET`, `POST`, `PUT /:id`, `DELETE /:id`).
- The server follows MVC: controllers call a `TareaModel` class and never touch SQL, so the data source could be swapped.
- Docker Compose starts three containers: MySQL with the schema from `init.sql`, the API and the client.

```mermaid
flowchart LR
  C[React client :3001] -->|axios| A[Express API :3000]
  A -->|mysql2| D[(MySQL tareas_db)]
```

## Stack

| Part | Tools |
|---|---|
| Client | React 18 · Vite · React Router · Axios |
| Server | Node.js · Express · mysql2 · Morgan |
| Data | MySQL |
| Run | Docker · Docker Compose |

## Run it

Untested since 2024. From `docker-compose.yml`:

```bash
docker compose up
# client on http://localhost:3001, API on http://localhost:3000/api
```

As committed, Compose may need two small fixes: the API service runs `npm start` but `server/package.json` only defines `dev`, and Compose looks for `client/Dockerfile` while the file is named `client/dockerfile`.

Without Docker, from the old instructions:

```bash
cd server && npm install && npm run dev    # needs a MySQL server; schema in init.sql
cd client && npm install && npm run dev
```

## Structure

```
client/             React app (pages, components, context, api calls)
server/             Express API
  controllers/      request handlers
  models/           TareaModel, the SQL queries
  routes/           /api routes
  database/         connection pool and schema
init.sql            schema loaded by the MySQL container
dockerfile          MySQL image with init.sql
docker-compose.yml  db, backend and client services
```

## Credits

Carlos Mora. The original setup notes pointed to a repository under the `diegobauto` account.
