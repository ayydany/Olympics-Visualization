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

Use Bun: `bun.lock` is the only lockfile, and the deploy workflow installs with
`--frozen-lockfile`.

- `bun run dev` starts the dev server.
- `bun run test --run` runs the tests once.
- `bun run build` makes the production build.

Pushing to `master` deploys to GitHub Pages. That workflow only builds, so run
the tests yourself first.
