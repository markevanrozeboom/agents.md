# AGENTS.md (repo instructions for coding agents)

This repo is a **Next.js 15** website (Pages Router) in the repository root, written in
**TypeScript + React** and styled with **Tailwind CSS**.

## Quick start (local)

1. Install deps (this repo uses **pnpm**):
   - `pnpm install`
2. Start the dev server (uses Turbopack):
   - `pnpm dev`
3. Open `http://localhost:3000`

## Development workflow rules

### Use the dev server; avoid production builds in-agent

- **Do use** `pnpm dev` while iterating (fast HMR / hot reload).
- **Do not run** `pnpm build` / `npm run build` inside agent sessions. It writes production
  artifacts to `.next` which can break or confuse iterative development. If a production
  build is truly needed, do it outside the interactive workflow.

### Keep dependencies in sync

- The package manager is **pnpm** (see `packageManager` in `package.json`).
- If you add/update deps, **commit the updated `pnpm-lock.yaml`**.
- After dependency changes, restart `pnpm dev` so Next.js picks up the new graph.

## Codebase orientation

- **Routes/pages**: `pages/` (Pages Router).
- **UI components**: `components/` (site sections live here).
- **Icons**: `components/icons/`
- **Global styles**: `styles/globals.css`
- **Static assets**: `public/` (favicons, logos, OG image).

## Coding conventions (keep diffs small)

- Prefer **TypeScript** (`.ts`/`.tsx`) for all new code.
- Keep components **simple and presentational**; this is mostly a marketing/site repo.
- Prefer **Tailwind classes** over introducing new global CSS. If you need CSS, keep it
  scoped/close to the component when practical.
- Avoid drive-by reformatting or unrelated refactors.

## Checks to run before committing

- `pnpm lint`

There is no test script currently; keep changes compatible with TypeScript/Next conventions.

## Useful commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start Next.js dev server (Turbopack). |
| `pnpm lint` | Run Next.js ESLint checks. |
| `pnpm build` | Production build (**avoid inside agent sessions**). |
