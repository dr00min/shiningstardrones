# Parallax Aerial — Website

Static marketing site for [parallaxaerial.uk](https://parallaxaerial.uk) — GVC-qualified construction progress monitoring and aerial site records from Slough across Berkshire, Bucks, the M4 corridor, and Greater London.

## What's here

| File | Purpose |
|---|---|
| `index.html` | Landing page (services, showreel, areas, pricing, contact form) |
| `film.html` | Brand film / FPV, at `/film`. **Split out of `index.html` on 2026-08-07** — FPV rates next to a progress pack invite a commercial manager to price this as videography |
| `experiences.html` | Virtual Drone Experience, at `/experiences`. Live drone-view sessions for care homes — a separate business line with a separate buyer. **Kept off the hero deliberately**: a resident activity next to a progress pack confuses both audiences |
| `articles/index.html` | Articles index, at `/articles/`. Field notes on measurement, method and limits |
| `articles/*.html` | One file per article, at `/articles/<slug>`. **Asset paths must be root-relative (`/brand/…`)** — these pages sit one directory down |
| `capability-statement.html` | One-page proof artifact for procurement teams |
| `PLAN-CONSTRUCTION-2026-08.md` | Repositioning backlog: what shipped, what is gated on evidence, and what must not be claimed before it is true |
| `CNAME` | Vestigial. The live site is a Cloudflare Worker, not GitHub Pages. |
| `robots.txt` | Crawler directives |
| `sitemap.xml` | Search-engine sitemap |
| `SEO.md` | SEO audit, scorecard, and implementation backlog (checkboxes) |

**`quote-generator.html` was removed from this repo on 2026-08-04 and must not come
back.** It is an internal pricing calculator — it exposes the rate card, assistant and
travel costs, multi-site multipliers and deposit terms, it carried a "Manual Price
Override" control, and it was branded "Shining Star Media" rather than "Shining Star
Drones". Nothing linked to it, but it was listed in `sitemap.xml` with no `noindex`, so
it was reachable and indexable. It now lives at `quotes/quote-generator.html` in the
pipeline repo.

The site is **fully static** — no build step, no dependencies. Open `index.html` in a browser to preview locally.

## Editing

This is a vanilla HTML/CSS/JS site. No framework, no bundler. Edit the files directly and push.

- **Copy / pricing changes** → edit `index.html` directly
- **Service list** → search for the `<section class="services">` block
- **Contact form** → Formspree endpoint is set to `https://formspree.io/f/mbdeaqgg`. Submissions go to `info@parallaxaerial.uk`. Verify the form works by submitting a test message after deploy.
- **LocalBusiness JSON-LD** → search for `"@type": "LocalBusiness"` in `index.html`

## Deployment

The site is set up to deploy to either **GitHub Pages** (free) or **Netlify** (free tier with form handling). Both work with the current file layout.

### Option A — GitHub Pages

1. Settings → Pages → Source: `main` branch, root
2. Custom domain: `parallaxaerial.uk`
3. DNS: see `docs/dns.md` (when added)

### Option B — Netlify

1. New site → Import from Git → select this repo
2. Build command: *(none — leave blank)*
3. Publish directory: `.` (root)
4. Custom domain: `parallaxaerial.uk`
5. Enable Forms for the contact form to work without Formspree

### Option C — Cloudflare Pages (current host)

1. Cloudflare dashboard → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
2. Select `dr00min/parallaxaerial` → **Begin setup**
3. Project name: `shining-star-drones`
4. Production branch: `main`
5. Framework preset: **None**
6. Build command: *(empty)*
7. Build output directory: `/` (root)
8. **Custom domains** tab → add `parallaxaerial.uk` — Cloudflare handles DNS + SSL automatically
9. Staging URL: `https://shining-star-drones.pages.dev` (visit first to verify deploy)

## Scheduled publishing

**The live site is a Cloudflare Worker that deploys on every push to `main`** (the
GitHub Pages / Netlify / Pages notes above are historical). To publish on a date, put
the release on a branch named `scheduled/YYYY-MM-DD` (Europe/London). The
`Scheduled publish` Action (`.github/workflows/scheduled-publish.yml`) runs every
morning at 06:37 and 07:23 UTC, merges every scheduled branch whose date has arrived,
pushes `main` and deletes the merged branch.

```bash
git push origin HEAD:refs/heads/scheduled/2027-01-12   # schedule
git push origin --delete scheduled/2027-01-12          # cancel
git ls-remote --heads origin 'scheduled/*'             # what is waiting
```

Stack releases (each branch built on the one before) so a later merge only brings its
own commits. If `main` has moved and a merge conflicts, the run fails without pushing
anything and GitHub emails the repo owner. Pushing a branch dated today or earlier
publishes it straight away.

## Local preview

```bash
# From the website/ directory
python3 -m http.server 8080
# Visit http://localhost:8080
```

## Asset notes

- All imagery is embedded or external (YouTube iframes)
- No build artefacts, no `node_modules`
- See `capability-statement.html` for the one-page "leave behind" for procurement teams

## License

© Parallax Aerial. All rights reserved.
