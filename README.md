# SmartShrimp Backend

SmartShrimp is a shrimp farming management and technical advisory system. This repository contains the REST API and background jobs used by the SmartShrimp web and mobile clients.

## Features

- Manage accounts, farm personnel, farms, ponds, and production cycles.
- Record water quality, shrimp health, daily operations, inventory movements, and harvests.
- Coordinate disease cases and the preparation, approval, and execution of production and treatment protocols.
- Provide dashboards, scheduled reminders, and notifications. Integrate with separate services for image-based disease assessment and document-based assistance.

## Technology

The API runs on Node.js and Express. Prisma connects to PostgreSQL on Supabase. Redis supports caching, shared rate limits, and Socket.IO event delivery. The database model is defined in the [Prisma schema](prisma/schema.prisma).

## Getting started

### Local development

Use Node.js 22 or later and a PostgreSQL database with the SmartShrimp schema already installed. Create a local `.env` with `NODE_ENV=development`, `DATABASE_URL`, `JWT_ACCESS_SECRET`, and `JWT_REFRESH_SECRET`. Set `WEB_BASE_URL` and `CORS_ORIGIN` if your web client uses a different origin from the local defaults. Keep credentials in your local environment.

```sh
npm ci
npx prisma generate
npm run dev
```

Redis is optional for local development. Configure email, file storage, AI services, and mobile push credentials when testing those features.

### Docker Compose

Use Docker Compose 2.30 or later. Set the database connection, JWT secrets, `WEB_BASE_URL`, and `CORS_ORIGIN` in `.env.container`. The [Compose configuration](compose.yml) starts the API and separate Redis instances for caching and rate limiting. PostgreSQL runs outside this stack.

```sh
docker compose config --quiet
docker compose up --build -d --wait
```

## API reference

The default address is `http://localhost:3000`.

| Path | Purpose |
| --- | --- |
| `/api/v1` | REST API prefix |
| `/api-docs` | Swagger UI |
| `/health` | HTTP liveness |
| `/ready` | Startup and database readiness |

Run `npm run lint` to check the backend source.

## Project team

**Mentor** — Nguyễn Đình Vinh

**Members**

- Phạm Hải Đăng
- Nguyễn Thị Kim Soàn
- Phạm Quốc Tự
- Liêu Tấn Đạt
- Cô Thái Bảo
