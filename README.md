# AccuSim · Academic Accounting Interface

An academic accounting prototype, with a React/Vite interface and a Node/Express server. This repository is best treated as a local demo with fictional data.

## Front-end setup

1. Install Node.js and run `npm install`.
2. If testing features that need Gemini, set your own `GEMINI_API_KEY` in a local `.env.local` file. Never commit credentials.
3. Run `npm run dev` for the Vite development server. Use `npm run build` for a local build.

The package also defines `npm start` for the Express server. Check the server's local configuration separately before starting it; the Vite command alone does not set up its database or external services.

## Project map

- [`src/`](src/) — application interface and supporting modules.
- [`api/`](api/) and [`server.js`](server.js) — server-side entry points and API code.

Do not use real customer or financial records in this prototype. Production deployment, security, and integration behavior are not verified here.
