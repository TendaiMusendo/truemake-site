# TrueMake website

Live at https://truemake.co.uk (GitHub Pages, branch `master`, root). Domain
setup notes in `DOMAIN-SETUP.md`.

## Pages

| File | Page |
|---|---|
| `src/pages/index.html` | Home |
| `src/pages/services.html` | Services |
| `src/pages/approach.html` | How we work |
| `src/pages/about.html` | About |
| `src/pages/contact.html` | Contact |

`src/layout.html` holds the shared styles, header, footer and script. Each page
file is the body only.

## Editing and building

Edit a page under `src/pages/` (or the layout), then rebuild every page:

```
python -I tools/build_site.py .
```

That writes `index.html` plus `services/`, `approach/`, `about/` and
`contact/` folders (clean URLs, no .html), each with the document skeleton, a
Content-Security-Policy carrying the inline script's hash, favicon and
metadata. Page titles and descriptions live in `PAGES` inside the build script.
Commit and push to `master`; Pages republishes in about a minute. Never edit
the root HTML files by hand.

## Logo

`brand/` holds the three-bar logo, copied from the brand guide's own files. Use the
files; never retype or redraw the wordmark.

| File | Use |
|---|---|
| `logo.svg` | Black logo with the ocean blue bar, on beige or white |
| `logo-mono.svg` | The same with a grey bar, where blue is not wanted |
| `logo-dark.svg` | White logo with the light ocean blue bar, on black |
| `mark.svg` | The mark alone |
| `favicon.svg` | App icon, for browser tabs |

Site colours follow the TrueMake brand guide v1.1: black `#111111`, grey `#77776F`,
beige `#F4F1EA`, white `#FFFFFF`; small grey text `#5F5F58`. One accent, ocean blue `#1F6078`
(`#8CC3D6` on black), for the logo's bottom bar and small details only. Font: Space Grotesk.
