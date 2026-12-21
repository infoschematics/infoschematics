# Cloudflare hosting

This is the one guide for every Cloudflare aspect of this repository. The split rule: [`apps/site/wrangler.jsonc`](../../../apps/site/wrangler.jsonc) owns everything it can express — the Worker name (`info-infoschematics`, the hostname reversed, as every Personal-account Worker is named), the served assets directory, single-page-application not-found handling, both custom-domain routes, and observability. This guide records only the dashboard-owned settings, as the exact values an operator enters, so the dashboard can be reconstructed from the repository alone. A dashboard change and its edit to this guide travel together.

The Worker lives in the **Kit** Cloudflare account (`08c2b231fcf136f225cdb985fd3ac196`), but the `infoschematics.info` zone, and so its DNS and the redirect rule below, is in the Knowledge Islands Cloudflare account, not the Personal one.

## workers.dev

The `workers.dev` subdomain does **not** serve: both the workers.dev route and preview URLs are disabled for `info-infoschematics`, declared as `workers_dev` and `preview_urls` in `wrangler.jsonc` and shown at Worker → Settings → Domains & Routes. The custom domains below are the only public endpoints.

## Custom domains and redirects

One custom domain, the apex `infoschematics.info`, is attached to the Worker, created by the `routes` declaration in `wrangler.jsonc` (`custom_domain: true`); Cloudflare manages its DNS record automatically. `www.infoschematics.info` is not a Worker custom domain (WWW-REDIRECT a): its DNS record is a proxied `AAAA` record at `100::`, which exists only so the redirect rule can answer.

A zone-level redirect rule (`infoschematics.info` → Rules → Redirect Rules → **`www → apex`**) sends `www.infoschematics.info` to the apex:

- Filter: `(http.host eq "www.infoschematics.info")`
- Action: redirect to a **dynamic** target URL `concat("https://infoschematics.info", http.request.uri.path)`, type **301**, preserve query string

The target URL must be the dynamic expression, not static text — a static `https://infoschematics.info${http.request.uri.path}` redirects every visitor to that literal broken URL.

## Deployment — Workers Builds

Workers Builds is connected under Settings → Build → Git repository `infoschematics/infoschematics`, branch `main`, so a push to `main` triggers Cloudflare to build and deploy automatically:

- Build command: `bun run self:cf:build`
- Deploy command: `bun run ki:site:deploy`
- Root directory: `/`

`self:cf:build` is the repository-owned Cloudflare build entry point, and it exists because the Workers Builds configuration above names it. It builds the packages, reinstalls, then delegates to `build`, so it is not a second definition of how this repository builds: `turbo run build` orders every workspace by the dependency graph and so builds the packages before the site, producing the `dist/` output that workspace packages such as `@infoschematics/view-studio` need to resolve. Those outputs are gitignored, so a fresh Workers Builds clone has none of them and a site-only build command fails during the Vite build. The reinstall matters for the same reason: Bun links a workspace binary only when its target exists, so on a fresh clone the `infoschematics` command that the examples' `check` scripts call is missing until `@infoschematics/cli` has built and `bun install` runs again. The examples' `build` tasks now order that reinstall themselves through `//#self:cli:link`, so a plain `bun run build` also works on a fresh clone; the reinstall here is kept so the Cloudflare entry does not depend on it.

The name is therefore load-bearing outside this repository. Renaming or removing the script breaks the deploy at the next push to `main`, and nothing in the gate can see it — the only record that Cloudflare calls this command is this guide. Change the Workers Builds setting first, in the same pass.

A manual deploy from the repository root remains available when needed:

```bash
bun run ki:site:deploy
```
