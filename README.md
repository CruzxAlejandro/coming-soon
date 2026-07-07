# Coming Soon Page

A static "coming soon" page implementing the **Friends for Life in Oregon ·
Prevent Overdose** Figma design: a cream background with a forest-green headline,
the FFL wordmark, Oregon Health Authority + Oregon Department of Education partner
logos, and a green rounded panel with the naloxone illustration whose raised arm
breaks out over the background. Markup and styles live in
[index.html](index.html); images live in [images/](images/). No build step, no framework.

The headline font is **Fraunces** (loaded from Google Fonts), used as a free stand-in
for the design's licensed **New Spirit SemiBold**. If you have the New Spirit web font
files, add an `@font-face` and switch the `--font-display` CSS variable in `index.html`.
To keep the page fully offline, remove the Google Fonts `<link>` tags in the `<head>`;
it falls back to a serif system stack.

## Preview locally

Just open the file in a browser:

```bash
open index.html
```

Or serve it (any static server works):

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploy to DigitalOcean App Platform (static site)

DigitalOcean deploys from a **git repository**, so:

1. Push this folder to a GitHub/GitLab repo.
2. In DigitalOcean: **Apps → Create App → pick your repo**.
3. DigitalOcean auto-detects it as a **Static Site**. Confirm/set:
   - **Source Directory:** `/` (or `coming-soon` if this lives in a subfolder)
   - **Build Command:** leave empty
   - **Output Directory:** `/` (the folder containing `index.html`)
4. Choose the **Starter (free)** static site plan and deploy.

The included [.do/app.yaml](.do/app.yaml) pre-fills these settings — edit the
`repo` field to match yours and DigitalOcean will use it automatically.

## Customize

- **Text / branding:** edit the `<h1>` headline and logo `alt` text in `index.html`.
- **Colors:** tweak the CSS variables in the `:root` block at the top of the `<style>` —
  `--cream` (background) and `--green` (headline + panel).
- **Fonts:** swap `--font-display` (see note above) to change the headline typeface.
- **Images:** the logos and illustration live in [images/](images/). The FFL and OHA
  logos are SVGs; the illustration is a downscaled PNG.
