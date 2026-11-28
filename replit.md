# CivicTwin AI

CivicTwin AI is a mobile decision-intelligence companion for Gram Panchayat officers, helping them compare development strategies, simulate trade-offs, and learn from historical outcomes.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/civic-twin-ai/app/index.tsx` — mobile experience and deterministic demo decision engine
- `artifacts/civic-twin-ai/constants/colors.ts` — shared dark operational palette
- `artifacts/civic-twin-ai/assets/images/icon.png` — CivicTwin app icon
- `attached_assets/Pasted-Build-a-hackathon-SIH-ready-web-application-called-CIVI_1787061646099.txt` — product specification and MVP priorities

## Architecture decisions

- The first mobile build is frontend-first and uses local demo data with AsyncStorage for saved scenarios and citizen reports.
- Budget strategy scores, what-if outcomes, need-vs-demand values, equity comparisons, and assistant numbers are deterministic; the assistant only explains stored calculations.
- The app is intentionally framed as decision support: simulated estimates, assumptions, confidence, and the human decision boundary are visible in the UI.

## Product

- Overview of Rampur Gram Panchayat's village development score and active signals
- Tap-through village twin with ward conditions, map visualization, assets, and need-vs-demand comparison
- Budget simulator with population-benefit, urgency, and balanced/equitable strategies
- What-if rainfall stress test and before/after water-security estimate
- Rural Ripple Engine for connected project effects
- Decision Memory showing predicted versus actual outcomes
- Citizen issue reporting and deterministic CivicTwin assistant

## User preferences

_No explicit preferences recorded yet._

## Gotchas

- Keep numeric decision outputs in deterministic client-side calculations or a future data layer; do not let natural-language AI invent costs, populations, or impacts.
- The Expo preview uses the managed `artifacts/civic-twin-ai: expo` workflow and hot reloads normal UI changes.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
