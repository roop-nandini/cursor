# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single **reveal.js + Vite** presentation web app (no backend, no database).

- **Dev server:** `npm run dev` (Vite, serves on `http://localhost:5173`). This is a long-running process — start it in a background/tmux session, not a blocking foreground call.
- **Slide content** lives in `index.html` (each top-level `<section>` is a slide; nested `<section>`s are vertical slides). Reveal config/plugins are in `src/main.js`; styles in `src/styles.css`.
- **Build:** `npm run build` outputs a static bundle to `dist/`. The single JS chunk is large (~1 MB) because reveal.js + fonts are bundled; the Vite "chunk larger than 500 kB" warning is expected and not an error.
- **Lint:** `npm run lint` (flat ESLint config in `eslint.config.js`).
- **Vite is pinned to v8+** intentionally to avoid the dev-server `esbuild` advisory that affects older Vite. Keep `npm audit` at 0 vulnerabilities when bumping deps.
