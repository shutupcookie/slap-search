# slap-search.com

Static site for slapSEARCH. Everything served to visitors is in `public/`.

- `public/index.html`, `public/styles.css`: the home page
- `public/terms.html`, `privacy.html`, `refund.html`, `delivery.html`, `contact.html`: policy pages
- `public/404.html`: not-found page
- `wrangler.jsonc`: Cloudflare Worker config that serves `public/` as static assets

## Before going live

Search the project for `class="todo"` and for `TODO`. Every match is a placeholder that needs a real value or a decision.

## Deploy

Connect this repository to a Cloudflare Worker (Workers & Pages, import from Git), or run `npx wrangler deploy` from this folder.
