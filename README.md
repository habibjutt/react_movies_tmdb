# React Movie Search

A small React 19 app that searches The Movie Database (TMDB) and records trending search terms in Appwrite.

This repository uses Vite, TailwindCSS and Appwrite for persistence. It fetches movies from TMDB and shows trending search terms stored in an Appwrite database.

## Features

- Search movies using TMDB API
- Persist search counts and trending items to Appwrite
- Debounced search input and loading states

## Prerequisites

- Node.js (recommended 18+)
- npm or yarn
- TMDB API key (https://www.themoviedb.org)
- Appwrite project with a Database and Collection configured

## Important env variables

Create a `.env` (or `.env.local`) file in the project root with the following variables. Vite requires any variables exposed to client-side code to be prefixed with `VITE_`.

Example `.env`:

```bash
VITE_TMDB_API_KEY=your_tmdb_api_key_here
VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
VITE_APPWRITE_DATABASE_ID=your_appwrite_database_id
VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id
# Optional: If using a different Appwrite endpoint (self-hosted), update the endpoint inside `src/appwrite.js`
```

Notes:
- `VITE_TMDB_API_KEY` — required to call TMDB's API. You can obtain this from your TMDB account.
- `VITE_APPWRITE_PROJECT_ID`, `VITE_APPWRITE_DATABASE_ID`, `VITE_APPWRITE_COLLECTION_ID` — required for the Appwrite SDK usage in `src/appwrite.js`.

The Appwrite SDK in `src/appwrite.js` currently points to `https://fra.cloud.appwrite.io/v1` as the endpoint. If you self-host Appwrite, update that value or override it in the source.

## Install

Install dependencies:

```bash
npm install
# or
# yarn
```

## Running locally (development)

Start the Vite dev server:

```bash
npm run dev
```

Open http://localhost:5173 (Vite prints the correct URL). The app will use environment variables from `.env` (Vite reads `.env`, `.env.local`, `.env.development`, etc.).

## Build (production)

Build the optimized production bundle:

```bash
npm run build
```

The output is written to the `dist/` directory.

To preview the production build locally (runs a local static server):

```bash
npm run preview
```

Or serve `dist/` using a static server (example):

```bash
npm install -g serve
serve -s dist
```

## Deployment

The app is a static SPA. You can deploy the `dist/` directory to most static hosts. Common providers:

- Vercel
- Netlify
- Cloudflare Pages
- GitHub Pages (with proper routing setup)

Vercel (recommended quick setup):

1. Connect the repository to Vercel.
2. Set the Environment Variables in your Vercel project settings using the same names from above (VITE_TMDB_API_KEY, VITE_APPWRITE_PROJECT_ID, VITE_APPWRITE_DATABASE_ID, VITE_APPWRITE_COLLECTION_ID).
3. Set the Build Command to `npm run build` and the Output Directory to `dist`.

Netlify:

1. Connect the repository to Netlify.
2. In Site settings, add the environment variables (VITE_... keys).
3. Build command: `npm run build`.
4. Publish directory: `dist`.

Notes for Appwrite when deploying:

- Make sure the Appwrite project allows requests from your deployed domain (CORS/origins). Configure your Appwrite project's Web Origins or CORS settings accordingly.
- The Appwrite endpoint is set inside `src/appwrite.js` — ensure it's correct for your hosted Appwrite instance.

## Project structure (important files)

- `index.html` — single page entry
- `src/main.jsx` — React entry
- `src/App.jsx` — main app logic (TMDB fetch and UI)
- `src/appwrite.js` — Appwrite client + helper functions (updateSearchCount, getTrendingMovies)
- `src/components/*` — UI components: `Search`, `MovieCard`, `Spinner`

## Troubleshooting

- Blank screen / import.meta.env undefined: make sure your `.env` file is in the project root and variables are prefixed with `VITE_`. Restart the dev server after changing `.env`.
- TMDB 401/403: verify `VITE_TMDB_API_KEY` is correct and active.
- Appwrite errors: verify project/database/collection IDs are correct, and the Appwrite endpoint is reachable. Also check that your Appwrite project's CORS/Web Origins allow your dev and production URLs.

## Linting

This project includes an ESLint script:

```bash
npm run lint
```

## Contributing

Feel free to open PRs. Keep env-sensitive data out of commits (use `.env` and add it to `.gitignore`).

## License

This repository does not include a license file. Add one if you intend to open-source the code.

---

If you'd like, I can also:

- Add a sample `.env.example` file (without real keys) to the repo
- Add a CI workflow for building and deploying to Vercel/Netlify
- Add more deployment instructions specific to Appwrite configuration

Let me know which you'd prefer.
# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
