# ControlIA v2: multi-agent assistant

This folder holds v2 of ControlIA. The project story, architecture and agent list are in the [main README](../README.md).

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Development with hot reload |
| `npm run build` | Build with `tsdown` |
| `npm start` | Run the production build |
| `npm run typecheck` | Type check (`tsc --noEmit`) |
| `npm test` | Tests with Vitest |
| `npm run db:setup` | Enable PostGIS and pgvector, then create the tables |
| `npm run backup` | Database backup |

## Environment variables

Copy `.env.example` to `.env` and set at least `DATABASE_URL`, `OPENAI_API_KEY` and `TELEGRAM_BOT_TOKEN`. The full list, with defaults, is in `src/config/env.ts`.

## Docker

```bash
docker build -t controlia-agent .
docker run -p 3141:3141 --env-file .env controlia-agent
```
