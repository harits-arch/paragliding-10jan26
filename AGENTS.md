## Cursor Cloud specific instructions

This is a Vite + React + TypeScript SPA for a paragliding booking & loyalty app. There is no backend server—the app talks to Supabase (BaaS) for admin features only.

### Quick reference

| Task | Command |
|------|---------|
| Install deps | `npm install` |
| Dev server | `npm run dev` (Vite on port 5173) |
| Lint | `npm run lint` |
| Typecheck | `npm run typecheck` |
| Build | `npm run build` |

### Caveats

- **Node.js**: requires Node 20+. nvm is installed; run `source $NVM_DIR/nvm.sh` before any `npm`/`node` command if nvm is not already loaded.
- **Supabase env vars**: The app needs `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in a `.env` file to avoid console errors on startup. The customer-facing booking flow works fully client-side without real Supabase credentials; only the admin Dashboard (`/` → lock icon → password `admin123`) requires a live Supabase project.
- **Pre-existing typecheck errors**: `npm run typecheck` reports 2 TS errors in `src/components/Dashboard.tsx` (union type narrowing on `status` field). These are pre-existing in the repo, not caused by environment setup.
- **No automated test suite**: The repo has no test framework or test files. Validation is done via lint, typecheck, and manual testing.
