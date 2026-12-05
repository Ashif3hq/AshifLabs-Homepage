# AshifLabs homepage

Static site served by a Cloudflare Worker (assets only, no build step). Live at https://ashiflabs.com.

## Layout
- `public/index.html`: the whole homepage (markup, CSS, JS inline). Apps sections live here.
- `public/founder.html`: founder page.
- `public/legal/`: terms, privacy, cookies, mentions-legales (French EI legal notices).
- `public/fonts/`: self-hosted woff2 + `fonts.css`.
- `public/_headers`: security and cache headers. `public/robots.txt`.
- `wrangler.jsonc`: Worker config, custom domains ashiflabs.com + www.

## Run / deploy
- Local: `npx wrangler dev` (or open `public/index.html` directly).
- Deploy: Cloudflare Workers Builds redeploys on every push to `main` (`npx wrangler deploy`). No build command.

## Working with AJ (owner)
- Keep token use minimal: read only the files the task needs, no repo-wide exploration, short replies.
- Screenshots only for visual changes, not for small tweaks.
- AJ names the app and the place in a request (e.g. "IRcanvas, export button"); go straight there.
- Brand is written "AshifLabs" (one word). Keep the shared AshifLabs colours and logo.
- One PR per task. Don't commit build output or large data (see .gitignore).
