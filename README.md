# ujjwalraj-maintenance

Standalone temporary maintenance page for `ujjwalraj.online`, deployed independently on Cloudflare Workers with Static Assets so it can be replaced later without affecting archived portfolio deployments.

## Project Structure

- `Back Soon-ish (Maintenance Screen).html` — Original standalone maintenance HTML file.
- `public/index.html` — Production static asset entrypoint served at `/`.
- `wrangler.jsonc` — Cloudflare Workers static-assets deployment configuration.

## Dependencies

`public/index.html` uses inline CSS and JavaScript alongside external CDN resources (no build step or local backend required):

- Google Fonts (`Bungee` and `Space Mono`)
- React 18 (`cdn.jsdelivr.net`)
- ReactDOM 18 (`cdn.jsdelivr.net`)
- Framer Motion 10 (`cdn.jsdelivr.net`)

## Local Preview

Serve the static directory locally:

```bash
python3 -m http.server 8080 --directory public
```

Or preview with Wrangler:

```bash
npx wrangler dev
```

## Deployment

Deploy to Cloudflare Workers with Static Assets:

```bash
npx wrangler deploy
```

## Replacing Later

This Worker serves `ujjwalraj.online/*` via a Cloudflare Worker Route (`wrangler.jsonc`), leaving `archive001.ujjwalraj.online` on the separate `myportfolioweb` Pages project completely untouched.

When the new portfolio is ready:

1. Remove the `ujjwalraj.online/*` route from this Worker (in `wrangler.jsonc` or the Cloudflare Dashboard under Workers Routes).
2. Point `ujjwalraj.online` to the new portfolio deployment (updating or removing the legacy apex DNS record if switching to a Worker Custom Domain).

