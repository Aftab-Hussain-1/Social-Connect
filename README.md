# Social Connect

A pnpm monorepo scaffold (generated via Replit Agent) set up as the starting point for a social-networking app. **At this stage the project is an empty base template** — the architecture, tooling, and workspace wiring are in place, but no app-specific features (users, posts, feeds, connections, etc.) have been built yet.

## Current State

- ✅ Workspace, build tooling, and codegen pipeline are fully wired up.
- ✅ API server runs with a single `/api/healthz` health-check endpoint.
- ✅ Database package is set up but has **no tables/schema defined yet**.
- ✅ A mockup/design sandbox is available for previewing UI components.
- ❌ No customer-facing frontend ("store"-style app) exists yet.
- ❌ No domain features (auth, users, posts, feed, friends/follows, messaging, etc.) are implemented yet — these need to be built out.

## Project Structure

```
Social-Connect-main/
├── artifacts/
│   ├── api-server/        # Express REST API — currently only has a health route
│   └── mockup-sandbox/    # Vite sandbox for previewing UI/design mockups
├── lib/
│   ├── db/                # Drizzle ORM schema & DB client (@workspace/db) — schema is empty, ready for tables
│   ├── api-spec/          # OpenAPI specification (source of truth for the API contract) — only /healthz defined
│   ├── api-zod/           # Auto-generated Zod schemas/types from the OpenAPI spec
│   └── api-client-react/  # Auto-generated React Query hooks for a future frontend
├── scripts/               # Misc workspace scripts
├── pnpm-workspace.yaml     # pnpm workspace + dependency catalog config
└── package.json            # Root workspace scripts
```

## Tech Stack

| Layer          | Technology                                   |
|----------------|-----------------------------------------------|
| Package manager| pnpm workspaces (Node.js 24, TypeScript 5.9) |
| Backend        | Express 5, pino/pino-http (logging), cors    |
| Database       | PostgreSQL, Drizzle ORM, drizzle-zod          |
| Validation     | Zod (`zod/v4`)                                |
| API Codegen    | Orval (generates Zod schemas + React Query hooks from the OpenAPI spec) |
| Build          | esbuild (API server bundle), Vite (mockup sandbox) |

## Getting Started

### Prerequisites
- Node.js 24
- pnpm
- A PostgreSQL database

### Setup

1. Install dependencies:
   ```bash
   pnpm install
   ```
2. Set the required environment variable:
   ```bash
   export DATABASE_URL="postgres://<user>:<password>@<host>:<port>/<db>"
   ```
3. Once DB tables are added to `lib/db/src/schema/`, push the schema (dev only):
   ```bash
   pnpm --filter @workspace/db run push
   ```

### Run the API server
```bash
pnpm --filter @workspace/api-server run dev
```
Runs on **port 5000**. Currently exposes only `GET /api/healthz`.

### Other useful commands
```bash
pnpm run typecheck                                    # Typecheck all packages
pnpm run build                                        # Typecheck + build everything
pnpm --filter @workspace/api-spec run codegen         # Regenerate API hooks/Zod schemas from the OpenAPI spec
```

## How to Build This Out

1. **Define the DB schema** — add tables (users, posts, follows, comments, etc.) in `lib/db/src/schema/`, following the pattern commented in `index.ts` (Drizzle table + `drizzle-zod` insert schema + inferred types), then export each from `schema/index.ts`.
2. **Extend the OpenAPI spec** — add new paths/schemas to `lib/api-spec/openapi.yaml` for each feature (auth, posts, feed, etc.).
3. **Regenerate the client** — run the `codegen` script so `lib/api-zod` and `lib/api-client-react` pick up the new types and hooks.
4. **Implement routes** — add corresponding route handlers under `artifacts/api-server/src/routes/` and register them in `routes/index.ts`.
5. **Build a frontend** — create a new artifact (e.g. a Vite + React app similar to `mockup-sandbox`) for the actual user-facing app, wired to `@workspace/api-client-react`.

## Notes

- This project was scaffolded using **Replit Agent**.
- `pnpm-workspace.yaml` enforces a minimum npm package release age (supply-chain security measure) — do not disable this.
- The `mockup-sandbox` artifact is for design/UI previewing only, not the production app.
