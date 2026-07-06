# cursor

A [reveal.js](https://revealjs.com/) presentation web app, bundled with [Vite](https://vitejs.dev/).

## Getting started

```bash
npm install
npm run dev
```

Then open the printed URL (default `http://localhost:5173`).

## Editing the deck

- Slide content lives in `index.html` (each `<section>` is a slide; nested `<section>`s are vertical slides).
- Reveal.js configuration and plugins live in `src/main.js`.
- Custom styles live in `src/styles.css`.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot reload |
| `npm run build` | Build a static production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Lint JavaScript with ESLint |

## Presenter tips

- Press `S` to open the speaker notes view.
- Press `Esc` (or `O`) for the slide overview.
- Press `F` for fullscreen.
