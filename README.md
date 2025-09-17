# ts-express-postgres-todos

Proyecto mínimo TypeScript + Express + Postgres (pg) con caso de uso de *todos*.

## Dev rápido
```bash
npm i
docker compose up -d
npm run db:migrate
npm run dev
```

**Endpoints**:
- `GET /health`
- `GET /todos`
- `GET /todos/:id`
- `POST /todos` body: `{ "title": "..." }`
- `PUT /todos/:id` body opcional: `{ "title": "...", "done": true }`
- `DELETE /todos/:id`
