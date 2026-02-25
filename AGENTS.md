# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **10x Astro Starter** — a modern full-stack Astro 5 application with React 19, TypeScript 5, Tailwind CSS 4, and Shadcn/ui. It runs as an SSR Node.js server using the `@astrojs/node` adapter.

### Node.js version

The project requires Node.js **22.14.0** (specified in `.nvmrc`). Use `nvm use` to activate the correct version before running any commands.

### Key commands

See `package.json` `scripts` and `README.md` for the full list. Summary:

- **Dev server:** `npm run dev` (port 3000)
- **Lint:** `npm run lint` / `npm run lint:fix`
- **Format:** `npm run format`
- **Build:** `npm run build`
- **Preview:** `npm run preview`

### Pre-commit hooks

Husky runs `lint-staged` on commit, which applies `eslint --fix` to `*.{ts,tsx,astro}` files and `prettier --write` to `*.{json,css,md}` files. Be aware that the existing codebase has pre-existing prettier/eslint formatting issues in `src/components/ui/button.tsx` and `src/lib/utils.ts`.

### External services (not yet integrated)

`.env.example` references `SUPABASE_URL`, `SUPABASE_KEY`, and `OPENROUTER_API_KEY`, but no code currently uses these — the app runs fully without them in its current skeleton state. No `.env` file is needed to start the dev server.
