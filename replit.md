# Buildix AI

A premium AI-powered PC builder platform with a futuristic glassmorphism dark UI, bilingual support (English + Arabic RTL), and 8 full pages.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/scripts run seed` — reseed the database with sample builds and 30 components
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 18 + Vite + Tailwind CSS + framer-motion + recharts + wouter + sonner
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI contract (source of truth)
- `lib/db/src/schema/builds.ts` — builds table (id, name, usage, budget, parts, performance, isFavorite, tags, shareToken)
- `lib/db/src/schema/components.ts` — components table (id, name, category, brand, price, specs, rating, valueTier, priceHistory)
- `artifacts/api-server/src/routes/` — Express routes: builds.ts, ai.ts, components.ts, stats.ts
- `artifacts/buildix-ai/src/` — React frontend
  - `pages/` — home, builder, builds, performance, compare, market, settings, about
  - `components/Layout.tsx` — collapsible sidebar with dark/light + EN/AR controls
  - `components/ParticlesBackground.tsx` — animated canvas particles
  - `contexts/LanguageContext.tsx` — EN/AR bilingual context with RTL support
  - `lib/translations.ts` — all UI strings in English and Arabic
- `scripts/src/seed.ts` — database seeder (30 components, 3 sample builds)

## Architecture decisions

- Contract-first API: OpenAPI spec → Orval codegen → typed React Query hooks + Zod validators
- AI generation is pure heuristic (no external API) — budget tiers × usage profiles × brand preference
- All mutations follow `{ id }` or `{ data }` shape from Orval-generated hooks
- Glassmorphism via `glass-panel` CSS class (backdrop-blur + semi-transparent bg)
- RGB glow effects via `glow-border` CSS class (gradient border on hover/active)

## Product

8 pages: Home (landing with particles), AI Builder (3-step form → component cards), Saved Builds (grid with search/filter/favorite/share/delete), Performance Dashboard (recharts: FPS bars, score lines, radar), Compare (side-by-side spec table with winner), Market (component browser + price trends + deals), Settings (theme/language/notifications), About.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Run `pnpm run typecheck:libs` after changing any lib schema — this rebuilds declaration files so API server sees the new exports
- `pnpm --filter @workspace/db run push` for dev DB changes (never `migrate`)
- Mutations from Orval take `{ id }` or `{ data }` directly — not `{ params: { id } }`
- Do NOT add `--no-frozen-lockfile` to pnpm commands

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
