# Website and social preview

The project has two public-facing visual surfaces besides the README:

| Surface | Source | Published at |
|---|---|---|
| Project website | [`site/`](../site/) | <https://matteobaccan.github.io/AgentReady/> |
| GitHub social preview | [`docs/assets/social-preview.svg`](assets/social-preview.svg) → [`social-preview.png`](assets/social-preview.png) | the link card shown when the repo URL is shared |

Both reuse the brand defined by [`logo.svg`](assets/logo.svg) — the 0–5 level
meter, emerald `#10B981` on a dark slate background (decision D6 in
[`DECISIONS.md`](DECISIONS.md)).

---

## 1 · Social preview

### Requirements (GitHub)

- PNG, JPG or GIF, **under 1 MB**.
- Recommended **1280 × 640 px** (2:1); minimum 640 × 320.
- Important content kept away from the edges, because some platforms crop.

The shipped PNG is 1280 × 640 and about **120 KB**.
`docs/verify/verify_assets.py` fails the build if it ever grows to 1 MB or
loses its 2:1 size, so a careless re-export cannot slip through CI.

### Editing it

The SVG is the source of truth; the PNG is a build product that is committed
because GitHub needs an uploaded raster file.

1. Edit `docs/assets/social-preview.svg`.
2. Re-render the PNG (ImageMagick 7 with librsvg):

   ```bash
   cd docs/assets
   magick -background none social-preview.svg -resize 1280x640! -strip PNG24:social-preview.png
   ```

   Any SVG renderer works (Inkscape, `rsvg-convert`, a headless browser) as
   long as the output is 1280 × 640.
3. Run `python docs/verify/verify_assets.py` to confirm size and dimensions.

### Uploading it

GitHub has no API for the social preview, so this step is manual:

1. Repository → **Settings** → **General**.
2. Under **Social preview**, click **Edit** → **Upload an image…**.
3. Select `docs/assets/social-preview.png`.

The website also uses the same image as its `og:image` / `twitter:image`.

---

## 2 · Website

A single static page, no build tool, no JavaScript, no dependencies — in
keeping with decision D2.

```
site/
  index.html    the page (OpenGraph tags + SoftwareApplication JSON-LD)
  styles.css    all styling
  llms.txt      curated entry point for LLMs, pointing at the docs
  sitemap.xml   sitemap for the published URLs
  .nojekyll     tells Pages to serve the files as-is
```

`site/assets/` does **not** exist in the repository. The workflow copies
`docs/assets/*.svg` and `*.png` into it at build time, so the logo and the
social preview live in exactly one place and cannot drift between README and
website.

### Deployment

[`.github/workflows/pages.yml`](../.github/workflows/pages.yml) builds and
deploys the site with the official Pages actions
(`configure-pages` → `upload-pages-artifact` → `deploy-pages`).

It runs:

- on every push to `main` that touches `site/**`, `docs/assets/**` or the
  workflow itself;
- on demand, via **Actions** → **Website** → **Run workflow**.

### One-time activation

GitHub Pages must be told to take its content from Actions rather than from a
branch:

1. Repository → **Settings** → **Pages**.
2. **Build and deployment** → **Source** → **GitHub Actions**.

Equivalent with the GitHub CLI (needs admin rights on the repo):

```bash
gh api -X POST repos/matteobaccan/AgentReady/pages -f build_type=workflow
```

After that, every qualifying push republishes the site. The deployment URL is
shown on the workflow run and under the `github-pages` environment.

### Previewing locally

Because the assets are copied in at build time, reproduce that step first:

```bash
mkdir -p _site && cp -r site/. _site/ && mkdir -p _site/assets
cp docs/assets/*.svg docs/assets/*.png _site/assets/
python -m http.server -d _site 8000
```

Then open <http://localhost:8000/>. `_site/` is git-ignored.

### A note on the site's own agent readiness

The site is published under a project path
(`matteobaccan.github.io/AgentReady/`), not at an origin root. Checks that
probe the root — `robotsTxt`, `.well-known/*` — are therefore outside its
control and it will not score highly on its own scanner. GitHub Pages also
cannot do `Accept: text/markdown` negotiation. `llms.txt`, the sitemap,
semantic HTML, JSON-LD and server-rendered content are the parts it can, and
does, get right. A custom domain would lift this ceiling.
