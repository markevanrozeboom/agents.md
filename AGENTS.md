# AGENTS Guidelines for This Repository

This repository contains a Next.js application for the AGENTS.md project website. When
working on the project interactively with an agent (e.g., Cursor, Codex CLI, etc.) please
follow the guidelines below so that the development experience—in particular Hot Module
Replacement (HMR)—continues to work smoothly.

## Project Overview

- **Framework:** Next.js 15 with Turbopack
- **Language:** TypeScript
- **Styling:** Tailwind CSS 4 with dark mode support
- **Package Manager:** pnpm (required)

## 1. Use the Development Server, **not** `pnpm build`

* **Always use `pnpm dev`** while iterating on the application. This starts Next.js in
  development mode with Turbopack and hot-reload enabled.
* **Do _not_ run `pnpm build` inside the agent session.** Running the production build
  command switches the `.next` folder to production assets which disables hot reload
  and can leave the development server in an inconsistent state. If a production build
  is required, do it outside of the interactive agent workflow.

## 2. Project Structure

```
/
├── components/          # React components
│   ├── icons/           # Icon components (SVG-based)
│   └── *.tsx            # Feature/section components
├── pages/               # Next.js pages (Pages Router)
│   ├── _app.tsx         # App wrapper
│   ├── _document.tsx    # Document wrapper
│   └── index.tsx        # Homepage
├── public/              # Static assets
│   └── logos/           # Logo SVG files
├── styles/
│   └── globals.css      # Global styles and Tailwind imports
└── AGENTS.md            # This file
```

## 3. Keep Dependencies in Sync

If you add or update dependencies:

1. Use `pnpm add <package>` or `pnpm add -D <package>` for dev dependencies.
2. The lockfile (`pnpm-lock.yaml`) will be updated automatically.
3. Restart the development server so that Next.js picks up the changes.

## 4. Coding Conventions

### TypeScript
* Use TypeScript (`.tsx`/`.ts`) for all new components and utilities.
* Prefer explicit types over `any`.

### Components
* Export components as default exports: `export default function ComponentName()`.
* Use functional components with hooks.
* Place icon components in `components/icons/`.

### Styling
* Use Tailwind CSS utility classes for styling.
* Support both light and dark modes using `dark:` variant classes.
* Global styles go in `styles/globals.css`.

### Imports
* Use the `@/` path alias for imports (e.g., `import Component from "@/components/Component"`).

## 5. Useful Commands

| Command          | Purpose                                                    |
| ---------------- | ---------------------------------------------------------- |
| `pnpm dev`       | Start the Next.js dev server with Turbopack and HMR.       |
| `pnpm lint`      | Run ESLint checks.                                         |
| `pnpm build`     | **Production build – _do not run during agent sessions_**  |
| `pnpm start`     | Start the production server (requires prior build).        |

---

Following these practices ensures that the agent-assisted development workflow stays
fast and dependable. When in doubt, restart the dev server rather than running the
production build.
