# Travel Experience Optimizer AI

A full-stack AI-powered travel planning SaaS — the ultimate command center for modern travelers.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/travel-optimizer run dev` — run the frontend (port 25104)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `AI_INTEGRATIONS_OPENAI_BASE_URL`, `AI_INTEGRATIONS_OPENAI_API_KEY` — OpenAI via Replit AI Integrations

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite + Wouter + TanStack Query + Tailwind CSS + shadcn/ui + Recharts
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- AI: OpenAI via Replit AI Integrations proxy (streaming SSE)
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — Source-of-truth OpenAPI specification
- `lib/db/src/schema/` — Drizzle DB schema (trips, packing, conversations, messages)
- `lib/api-client-react/src/generated/api.ts` — Generated React Query hooks
- `lib/api-zod/src/generated/api.ts` — Generated Zod schemas for validation
- `artifacts/api-server/src/routes/` — All Express route handlers
- `artifacts/travel-optimizer/src/pages/` — All frontend pages
- `artifacts/travel-optimizer/src/App.tsx` — Routes and sidebar layout

## Product

**13 full-featured pages:**
- `/` — Landing page with hero section and feature grid
- `/dashboard` — Stats cards (total/upcoming/completed trips, budget), recent trips list, quick access
- `/planner` — Trip creation form (destination, dates, travelers, budget, style, interests)
- `/trips` — Trip list with status badges and delete action
- `/trips/:id` — Trip detail with AI itinerary streaming generation (SSE)
- `/flights` — Flight search with popular routes
- `/hotels` — Hotel search with featured hotels, filtering by type/budget
- `/outfits` — Outfit recommendations by traveler type, climate, style — with store links
- `/packing` — Smart packing checklist generator with category collapse and check-off
- `/insights` — Charts dashboard: destination popularity bar chart, travel times line chart, budget donut chart, crowd prediction heatmap
- `/cabs` — Ride-hailing options with ETA, price, availability, app links
- `/contacts` — Emergency contacts directory, grouped by category, filterable by country
- `/ai-assistant` — Streaming AI chat (SSE) with conversation history and suggested prompts

## Architecture decisions

- Contract-first API design: OpenAPI spec → codegen → frontend hooks + Zod validators
- SSE streaming for AI features (itinerary generation and chat) to give real-time feedback
- Rich data simulation in route handlers (no external APIs needed) — flights, hotels, outfits, cabs, contacts, insights all return rich structured data
- Drizzle ORM with PostgreSQL for persistent trips and packing checklists
- Conversations and messages stored in DB for AI chat history

## User preferences

_Populate as you build._

## Gotchas

- Always run `pnpm --filter @workspace/api-spec run codegen` after changing `openapi.yaml`
- Always run `pnpm --filter @workspace/db run push` after changing DB schema files
- Run `pnpm run typecheck:libs` before `@workspace/api-server run typecheck` to ensure lib types are fresh
- The AI routes use `model: "gpt-5.4"` via Replit's AI Integrations proxy

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
