# Deploy Flow — Pianoles Lars Nelissen (Cloudflare Pages)

## How it works

This repo is a pure-static site (no build step). Every HTML file in the root
is deployed as-is by Cloudflare Pages. Images live in `/images/`, plugin/theme
JS and fonts live in `/assets/`.

## Update flow

1. Edit the HTML file for the page you want to change:
   - Homepage: `index.html`
   - Lessons page: `pianoles/index.html`
   - Bio page: `about/index.html`
   - Contact page: `contact/index.html`

2. Commit and push to `main`:
   ```
   git add -A
   git commit -m "update: description of change"
   git push
   ```

3. Cloudflare Pages automatically picks up the push and deploys in ~30 seconds.
   No build command is needed — the output directory is `/` (repo root).

## Add a new image

Drop the image into `/images/`, reference it as `/images/filename.ext` in the HTML.

## GHL forms

The contact forms are GoHighLevel iframes — do NOT modify the `src=` URL or
form ID in the HTML. They post directly to Lars's GHL account.

- Home + About newsletter form ID: `pzx9xNKcHmwGOskY5n3I`
- Contact page form ID: `Z9hDJyeQIUcdPiQC42O6`

## Routes

| URL | File |
|-----|------|
| `/` | `index.html` |
| `/pianoles/` | `pianoles/index.html` |
| `/about/` | `about/index.html` |
| `/contact/` | `contact/index.html` |
| `/over-mij/` | → 301 redirect to `/about/` |
