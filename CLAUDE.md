# Backend

NestJS backend service with Prisma ORM and PostgreSQL.

## Stack

- **Framework**: NestJS (latest)
- **ORM**: Prisma
- **Database**: PostgreSQL 17
- **Runtime**: Node 22 LTS

## Commands

- `npm run start:dev` — run in dev mode with hot reload
- `npm run build` — compile TypeScript
- `npm run start:prod` — run production build
- `npm test` — run unit tests
- `npm run test:e2e` — run e2e tests
- `npx prisma migrate dev` — create/apply migrations
- `npx prisma generate` — regenerate Prisma client
- `npx prisma studio` — open Prisma Studio GUI

## Project Structure

- `src/` — application source code
- `prisma/schema.prisma` — database schema
- `generated/prisma/` — generated Prisma client (gitignored)
- `test/` — e2e tests

## Conventions

- Use NestJS module pattern: each feature gets its own module, controller, and service
- Database models are defined in `prisma/schema.prisma`
- Environment variables go in `.env` (gitignored), use `.env.example` as reference
- API is served on port 3000
- Nginx proxies `/api/*` to this service

## Database

- Local dev: `postgresql://vulcan:vulcan_secret@localhost:5432/vulcan`
- Docker: connection string is set via `DATABASE_URL` env var in docker-compose
