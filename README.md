# mr-smart

The "sign" Cloudflare Worker for Mr. Smart: live.mrsmart.net (the owners' live page), parent.mrsmart.net (parents' page and sign-in), file.mrsmart.net file pages, and mrsmart.net/privacy and /terms.

- `worker.js`: the Worker, built as one file.
- `wrangler.jsonc`: deploy settings. A push to `main` deploys through Cloudflare Workers Builds.
- Secrets live in Cloudflare (Worker settings), never in this repo.
