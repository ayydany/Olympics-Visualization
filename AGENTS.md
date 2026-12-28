# Olympics Visualization

A React, TypeScript, Vite and D3 dashboard of Summer Olympics data from 1896 to
2012. See [README.md](README.md) for the features and setup.

## Structure

- `src/features/dashboard/components/` holds the charts, each with its own CSS
  file.
- `src/utils/api.ts` loads and types the CSV and JSON files in `public/data/`
  at runtime.
- `src/stores/useYearStore.ts` is the shared Zustand store.
- `src/types/index.ts` holds the shared types. Import from `src` with `@/`.

## Commands

Use pnpm, pinned in `package.json`. The deploy workflow installs with
`--frozen-lockfile`.

- `pnpm dev` starts the dev server.
- `pnpm test --run` runs the tests once.
- `pnpm build` makes the production build.

Pull requests run the type check, tests and build (`.github/workflows/ci.yml`).
Pushing to `master` deploys to GitHub Pages. That workflow only builds, so run
the tests yourself before pushing there directly.
