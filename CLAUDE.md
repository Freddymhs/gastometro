# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Gastometro — medidor de consumo de recursos con predicción de uso futuro (PWA local-first,
IndexedDB, offline). Derivado de `template-react-vite`. Concepto completo en
`docs/_CONCEPTO.md`. Backlog en `docs/backlog/` (ver `docs/backlog/README.md`).

## Commands

```bash
npm run dev            # dev server con HMR
npm run build           # tsc -b (type-check) + vite build -> dist/
npm run preview         # sirve el build de produccion localmente
npm run lint             # eslint sobre todo el proyecto
npm run lint:fix          # eslint --fix
npm run format            # prettier --write
npm run format:check      # prettier --check (usado en CI)
npm run type-check        # tsc -b sin build de vite
npm run test              # vitest en modo watch
npm run test:run          # vitest una sola pasada (usado en CI)
npx vitest run path/to/file.test.tsx -t "nombre del test"   # correr un test puntual
npm run test:e2e          # playwright (requiere: npx playwright install --with-deps chromium, primera vez)
```

Node fijado en `.nvmrc` (22 LTS) — `nvm use` lo toma automaticamente.

## Architecture

- **Stack**: Vite + React 19 + TypeScript strict. `tsc -b` usa project references
  (`tsconfig.app.json` para app, `tsconfig.node.json` para tooling) — no hay un `tsconfig.json`
  monolítico.
- **Tailwind CSS v4** vía `@tailwindcss/vite` — CSS-first config, sin `tailwind.config.js` ni
  `postcss.config.js`. Directivas en `src/index.css`.
- **PWA**: `vite-plugin-pwa` (Workbox) configurado en `vite.config.ts`, `registerType: 'autoUpdate'`,
  app-shell offline.
- **`src/lib/`** es donde vive la lógica de dominio del proyecto — vacío por diseño en el template,
  se puebla a medida que se implementa el concepto (tracking de consumo, predicción, etiquetas de
  gasto).
- Librerías decididas en `docs/_CONCEPTO.md` pero aún no instaladas — las instala
  `docs/backlog/FASE_0_BASE.md`: Dexie (persistencia IndexedDB real), Zustand (estado de UI),
  Recharts (gráficos), react-hook-form (formularios), Zod (validación de schemas runtime),
  date-fns (manejo de fechas).

## Testing

- Unitario: Vitest + Testing Library + jsdom (`src/test/setup.ts` trae los matchers de jest-dom).
  Config de test vive dentro de `vite.config.ts` (bloque `test:`).
- E2E: Playwright, specs en `e2e/`.

## Lint rules a tener en cuenta

`eslint.config.mjs` (flat config) fuerza, además de lo estándar:

- `prefer-const` / `no-var` como error.
- `@typescript-eslint/no-explicit-any` como error (no `any`).
- `@typescript-eslint/no-unused-vars` como error, salvo args prefijados con `_`.

## Git hooks / CI

- Husky + lint-staged + commitlint: pre-commit corre lint+format sobre archivos staged,
  commit-msg valida Conventional Commits.
- CI (`.github/workflows/ci.yml`) corre dos jobs: `quality` (type-check → lint → format check →
  unit tests → build) y `e2e` (Playwright, depende de `quality`).
- Seguridad: `.github/workflows/codeql.yml` (análisis estático JS/TS, semanal + en push/PR a `main`)
  y Dependabot (`.github/dependabot.yml` — auto-PRs de deps npm + github-actions, agrupados dev/prod).
