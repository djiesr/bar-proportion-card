# AGENTS.md

## Cursor Cloud specific instructions

This project is a **Home Assistant custom Lovelace card** (pure frontend web component). There is no backend, database, or Docker dependency.

### Key commands

See `package.json` `scripts` for the full list:

| Command | Description |
|---------|-------------|
| `npm run build` | Webpack production build → `dist/bar-proportion-card.js` |
| `npm run start` | Webpack dev server on port **8081** (serves from `dist/`) |
| `npm run watch` | Webpack watch mode (rebuild on change) |
| `npm run lint` | ESLint (see caveat below) |

### Caveats

- **ESLint config missing:** The repo declares `npm run lint` but no `.eslintrc*` or `eslint.config.*` file exists. Lint will fail until a config is added.
- **No automated tests:** The project has no test framework or test scripts configured.
- **Dev server test page:** A `dist/index.html` test page with mock Home Assistant data can be used to visually verify the card. It is served automatically by `npm run start` on port 8081.
- **No lock file:** There is no `package-lock.json`, `yarn.lock`, or `pnpm-lock.yaml`. `npm install` generates a fresh lock each time.
