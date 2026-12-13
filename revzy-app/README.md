# Revzy: Reviews made easy

QR scanners that help customers write a Google review. Hosted on Netlify with two small
serverless functions and Netlify Blobs.

## Files (all at the repo root)

| File | What it does |
|---|---|
| `index.html` | Admin page. Creates a blank scanner and QR code, and sets up a business (name, Google review link, questions). |
| `r.html` | The customer page. Reached through short links like `/r/abc123`. |
| `questions-default.js` | Default questions and the bank of review phrasings. |
| `_redirects` and `netlify.toml` | Make `/r/abc123` open `r.html`. |
| `netlify/functions/get-config.js`, `save-config.js` | Read and save each business's details. |
| `package.json` | Installs `@netlify/blobs` for the functions. |
| `logo-mark.png`, `logo-horizontal-small.png`, `favicon-32.png`, `apple-touch-icon.png` | Brand images used by the pages. |

## Deploying

Push the whole folder to the GitHub repo that is connected to Netlify. Each push to `main`
triggers a production deploy (15 credits on the credit-based plans). Batch your changes into
one commit where you can.

## Things not to change

- **The Blobs store name `reviewbridge-businesses`** in both functions. It is an internal name,
  not a brand name. Renaming it would make every saved scanner look unconfigured.
- **The Netlify site address** (for example `review-bridge.netlify.app`) while printed QR codes
  point to it. Renaming a Netlify site frees the old address and breaks those codes. To get a
  Revzy address, add a custom domain instead and keep the existing one working.

## Customer links

- Short link: `/r/<id>`
- Older links `r.html?id=<id>` and `r.html?d=<encoded>` still work.
- Admin link for a scanner: `index.html?id=<id>`
