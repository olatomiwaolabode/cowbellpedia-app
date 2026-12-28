# Brain Arena

Brain Arena is a production-oriented monorepo for a 60-second academic quiz competition.

## Stack

- Next.js App Router, React, TypeScript and Tailwind CSS
- Express.js REST API with Zod and secure HTTP-only session cookies
- Neon PostgreSQL and Drizzle ORM
- pnpm workspaces

## Development

1. Install dependencies: `pnpm install`
2. Copy `.env.example` to `.env` and configure `DATABASE_URL`
3. Start both apps: `pnpm dev`
4. Open `http://localhost:3000`

The API includes an in-memory development store for immediate local gameplay. Set `DATABASE_URL` for Neon-backed persistence and use `pnpm db:generate` for migrations.

## Scripts

- `pnpm dev:web` - Next.js frontend
- `pnpm dev:api` - Express API
- `pnpm db:generate` - generate Drizzle migrations
