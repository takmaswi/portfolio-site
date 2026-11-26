# Hosting: Cloudflare Workers

This app moved from Vercel to Cloudflare Workers on 2026-11-26. Vercel is no longer used. Ignore Vercel instructions in older docs; `vercel.json` is kept only for reference.

- Worker: `portfolio-site` on the takmaswi Cloudflare account
- Live URL: https://portfolio-site.takmaswi.workers.dev
- Deploys: Workers Builds, connected to this repo. Every push to `main` builds and deploys.
  - Build command: `npm run build`
  - Deploy command: `npx wrangler deploy`
- Config lives in this repo: `wrangler.jsonc`. Headers and redirects that used to be in `vercel.json` are in `public/_headers` and `public/_redirects`.
- Build variables are set in Cloudflare (Worker > Settings > Builds): none needed (static Astro site).
- Custom domain: takundamaswi.com (registered at Hostinger, DNS on Cloudflare) is attached to this Worker.
