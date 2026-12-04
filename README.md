# AshifLabs homepage

Static site served as a Cloudflare Worker (static assets only).

- `public/index.html` is the whole site.
- `wrangler.jsonc` configures the Worker.

## Deploy
Cloudflare dashboard > Workers & Pages > Create > Import a repository > pick this repo.
Build command: none. Deploy command: `npx wrangler deploy`. Every push to `main` redeploys.

Local: `npx wrangler dev`

## Domain
Served on https://ashiflabs.com (www redirects to it) via Worker custom domains in `wrangler.jsonc`.
Security and cache headers live in `public/_headers`.
