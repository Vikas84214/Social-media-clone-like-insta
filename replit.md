# SocialSphere AI

A full-stack Instagram/X/LinkedIn-inspired social media platform invented by Vikas Verma. Creators, professionals, and communities connect in a fast, vibrant, and alive ecosystem.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at `/api`)
- `pnpm --filter @workspace/socialsphere run dev` — run the React frontend (proxied at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `SESSION_SECRET` — JWT signing secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + TailwindCSS, TanStack Query, React Router
- API: Express 5, JWT auth (jsonwebtoken + bcrypt), Zod validation
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI source of truth for all endpoints
- `lib/db/src/schema/` — Drizzle table definitions (users, posts, stories, notifications, messages)
- `artifacts/api-server/src/routes/` — Express route handlers (auth, users, posts, stories, feed, notifications, messages, search, trends)
- `artifacts/api-server/src/middlewares/auth.ts` — JWT auth middleware
- `artifacts/api-server/src/lib/` — shared server helpers (userHelpers, postHelpers, logger)
- `artifacts/socialsphere/src/` — React frontend (pages, components, hooks, auth context)
- `lib/api-client-react/src/generated/` — generated TanStack Query hooks
- `lib/api-zod/src/generated/` — generated Zod schemas

## Architecture decisions

- Contract-first API: OpenAPI spec → Orval codegen → typed hooks + Zod schemas
- JWT-based auth (30-day tokens) stored in localStorage, sent as Bearer token
- Drizzle ORM with strict schema types; route handlers use Zod for validation
- Express 5 async route handlers typed as `Promise<void>`, no try/catch wrapping (Express 5 handles rejections)
- Shared proxy routes traffic: `/api` → api-server (port 8080), `/` → socialsphere (port 20456)

## Product

- **Feed** — chronological + algorithmic posts from followed users
- **Stories** — 24-hour ephemeral image/video stories
- **Reels** — short video posts
- **Explore** — trending posts, hashtags, and suggested users
- **Profiles** — user profiles with follow/unfollow, post grid, analytics
- **Messages** — real-time DM conversations
- **Notifications** — likes, comments, follows, mentions
- **Search** — full-text search across users and posts
- **Analytics** — creator dashboard with engagement metrics
- **Auth** — register/login with JWT, bcrypt-hashed passwords

## Seed accounts

All seed accounts use password `password123`:
- `vikasverma` / `vikas@socialsphere.ai` — Founder & CEO (verified)
- `sarah_creates` / `sarah@example.com` — Digital artist (verified)
- `alex_tech` / `alex@example.com` — Developer
- `mia_lifestyle` / `mia@example.com` — Travel blogger (verified)
- `james_fitness` / `james@example.com` — Personal trainer
- `priya_design` / `priya@example.com` — UX designer

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Run `pnpm run typecheck:libs` before checking API server if you've changed `lib/db` or `lib/api-spec` — stale lib declarations cause false TS2305 errors
- bcrypt requires build script approval (`pnpm approve-builds`) in the Replit environment
- API server uses `process.env.SESSION_SECRET` for JWT signing (falls back to a dev default)
- `listMessages` takes only a path param `id` (conversation ID) — no query params — to avoid TS2308 hook name collision

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
