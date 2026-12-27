# Daytrip San Francisco

A snapshot of 1,457 San Francisco event listings for December 26, 2026 through January 2, 2027. Browse photos, filter public Partiful events, follow official organizer sites and separate registration links, explore Tech, filter events, explore the map or calendar, and open source listings to confirm times and prices. Bookmarks stay in the visitor’s browser.

## Run locally

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1 --directory public` and open http://127.0.0.1:8000/.

## Host the site

Serve the contents of `public/` as a static website. The entry point is `public/index.html`. Keep the adjacent `img/` directory in place. No build command or credentials are required to render the site.

For an optional Cloudflare Workers configuration check, use Node.js 26 LTS, run `npm ci`, then `npm run check`. The check runs Wrangler in dry-run mode.
