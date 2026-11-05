# tiffany-boccieri.github.io

Tiffany Boccieri's site: Laguna Hills, District 4. It began as her 2026 City
Council campaign site; after the November 3, 2026 election it carries her
thank-you note, keeps the 2026 campaign research online as a dated record, and
hosts occasional new posts on City Council decisions (English only).
Plain static HTML/CSS — no build step, no framework.

The campaign-era site is preserved at the git tag `election-day-2026`.

Served by GitHub Pages directly from the `main` branch, at the custom domain
in [`CNAME`](CNAME).

## Local preview

No dependencies needed — just Python's built-in server:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in a browser. Stop the server with Ctrl+C.

## Structure

- `index.html` — the English home page: thank-you note (`#thanks`), about, issues, contact
- `es/index.html`, `fa/index.html` — Spanish and Farsi (right-to-left) thank-you pages, frozen
- `positions/` — the research section, shown as "Research" (`index.html` plus one folder per post); `es/positions/` and `fa/positions/` hold the frozen 2026 translations
- `style.css` — all styles, shared by every language
- `sitemap.xml` — every page, with `hreflang` alternates for the 2026 translated pages
- `assets/` — images
- `CNAME` — custom domain for GitHub Pages

## Languages

Spanish and Farsi were maintained through the 2026 campaign and are now frozen:
`/es/` and `/fa/` carry the translated thank-you note, and every 2026 post keeps
its translation with a translated "2026 campaign archive" banner. New content is
English only, with no `hreflang` alternates. Keep the frozen pages working
(links, email address, stylesheet version) but do not add new translations.

On Farsi pages, wrap any English words (place names, the committee name, etc.) in
`<bdi lang="en">` so they display correctly in right-to-left text.

## Research posts

Each post is its own page at `/positions/<slug>/` so it can be linked from social
posts and found by search. Slugs are permanent once shared; the `/positions/`
path stays even though the section is labeled "Research".

The ten 2026 campaign posts keep their approved text unchanged. Each has an
`archive-note` banner under the byline saying it was written during the campaign
and that facts and figures are as of the date shown. Do not edit their text; the
dated record is the point.

For a new post: copy an existing English folder, remove the archive banner and
the campaign answer box framing, update the title, description, canonical, Open
Graph, JSON-LD (headline, dates), breadcrumb, sources, and the "More from" cards,
drop the `hreflang` links, then add the page (with its date) to
`positions/index.html` and `sitemap.xml` and link it from the matching issue card
on the home page. Every factual claim needs a source in the page's Sources list.

## Campaign disclosure

Pages still carry the "Paid for by Tiffany Boccieri for Laguna Hills City Council
2026" line until the committee files its termination (Form 410). After that,
replace it on every page with a plain copyright line for Tiffany Boccieri.

## Performance (weak mobile signal)

The site is built to load fast on poor connections, so keep it light:

- **No third-party requests.** Fonts are self-hosted in `assets/fonts/` (Latin and
  Arabic subsets, SIL Open Font License, see `assets/fonts/LICENSE.txt`) and declared in
  `style.css` with `font-display: swap`. Every page preloads its main fonts (two for
  Latin pages, one for Farsi). Do not add Google Fonts or other external scripts or
  stylesheets.
- **Images are WebP.** The hero uses `hero-720.webp` on phones (a centred slice, which
  is all `cover` shows there) and `hero-1280.webp` on wider screens; the about photo uses
  `headshot-480.webp` / `headshot-800.webp` with `srcset` and lazy loading. The original
  JPEGs stay in `assets/` as sources (`headshot.jpg` is also the social-share image).
  The hero's overlay colour was calibrated so the average colour is exactly `#B7396E`;
  re-check that if the photo is re-encoded.
- **Share cards.** Every page that is shared (home pages, the Positions index and each position) has a 1200x630 social-share image in
  `assets/share/<page>-<lang>.jpg` (headline, headshot, brand line and the small "Paid for by" line; regenerate with `make_share_cards.py`, kept outside the repo), referenced by
  `og:image` and `twitter:image`. The cards show the page headline, so if a position's title changes, regenerate its
  three cards (English, Spanish, Farsi). `headshot.jpg` stays as the Person image in the structured data.
- Keep `width`/`height` on new images and use `loading="lazy"` below the fold.
- **Version the stylesheet.** Browsers may keep `style.css` for 10 minutes, so every page
  links it as `style.css?v=<hash>`. Whenever `style.css` changes, update that `?v=` on
  every page in the same commit (otherwise a phone can pair new HTML with an old cached
  stylesheet, which breaks fonts and layout).

## Workflow

- Commit directly to `main` for small edits — GitHub Pages redeploys
  automatically within a minute or two of a push.
- For anything you want to review before it's live, work on a branch and
  open a pull request instead.
