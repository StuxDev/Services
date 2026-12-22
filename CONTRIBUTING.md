<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.dev/logo-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.dev/logo-dark.png"><img src="https://global.media.stux.dev/logo-dark.png" height="80" alt="Stux.Dev Logo"></picture>
</p>

# Contributing to Stux.Dev Services

Stux.Dev Services is a Stux.Dev project, part of the Stux.Group brand of businesses. The repository isn't open to public pull requests,
and per the [License](README.md#license) section it isn't licensed for redistribution or reuse.
This document exists for anyone with write access working on it consistently.

Questions: [hello@stux.dev](mailto:hello@stux.dev).

## Local setup

```
git clone https://github.com/StuxDev/Services.git
cd Services
./dev-server.sh          # add --lan to open it from a phone on your network
```

No install step: there's no `package.json`, no dependencies, nothing to build. `dev-server.js` is
a single dependency-free Node script; the only requirement is having Node itself installed. Pass
`--no-dev-mode` to test the site as it behaves in production (no dev banner).

## Project conventions

- **Plain HTML/CSS/JS, no framework, no build step.** Every page is a real `.html` file: no
  templating engine, no client-side router. The layout follows
  [StuxieDev Projects](https://github.com/StuxieDev/Projects), in the main Stux.Dev palette
  (accent `#fd6602`, `#be4c02` on light backgrounds), dark by default with a light theme that
  follows the system setting. Don't use the Stux.Dev Labs palette.
- The sitemap (`sitemap.xml`, `sitemap/index.html`, `robots.txt`) is generated: after adding or removing a page, edit the `PAGES` list in `scripts/build-sitemap.py` and run `python scripts/build-sitemap.py`, then commit the result. Add new root files to the copy step in `.github/workflows/pages.yml`.
- Clean URLs use a folder-per-page layout (`legal/privacy/index.html` → `/legal/privacy/`).
- Shared styles live in `assets/css/style.css`; shared behaviour in `assets/js/main.js`. Copy the
  existing header/footer block when adding a page rather than introducing a templating system.
- `assets/js/dev-mode.js` is the production default (`DEV_MODE = false`), committed as-is.
  `dev-server.js` intercepts that one path locally and serves a generated version instead.
- **Icons are self-hosted** in `assets/img/services/`, resized to 128 × 128 (the badge icons from `scripts/badge-icons.py` are 256 × 256). Take them from the
  service's own `global.media.<domain>/icon.png` or its repo.
- **Only two things load from elsewhere**, both Stux.Dev's own: live status from
  `raw.githubusercontent.com/StuxDev/Status` and the footer logo from `global.media.stux.dev`.
  SeasonalOverlaysLibrary loads from `https://seasonaloverlayslibrary.stuxapis.net` (StuxAPIs), and the hero credits it. If you add
  another external request, update the Privacy Policy.

## Adding or retiring a service card

The services list has four sections, in this order: **Featured**, **Services**, **Labs** and
**Templates**. A placeholder-page template goes under Templates with `data-state="template"`. If
something is retired, add a **Discontinued** section after Templates for it.

1. Add/update the entry in the README's services table
2. Add/update the matching `<article class="project-card">` block in `index.html`. For a service
   that belongs to another brand, add `<div class="owner">Brand</div>` above the name
3. **One badge per card**, above the description (`<span class="badge-status ...">` before
   `<p class="desc">`). Declare the state on the `<article>` with `data-state="discontinued"`,
   `"template"`, `"maintenance"` or `"soon"` and render the matching badge in the HTML (e.g.
   `<span class="badge-status soon"><i class="badge-ico" aria-hidden="true"></i>Coming soon</span>`;
   Maintenance uses the `maintenance` class and the same icon element). If several states are
   listed, the first that applies wins: Discontinued, Template, Maintenance, Coming soon
4. **Live status:** with no `data-state`, a card with `data-monitor="stux-dev:<slug>"` (a slug monitored by
   `StuxDev/Status`; the bare form defaults to the `stux-dev` source, and `stux-dev:*` is that page's
   overall status) gets one live badge from `main.js`: Online, Degraded or Offline (or, for `*`, All
   operational, Degraded, Partial outage or Major outage). Add
   `<span class="badge-status live" hidden></span>` above the description; don't hard-code a
   "Live" badge, because it can't be kept accurate. No monitor, or status unavailable: no badge
5. When a service is discontinued, move its card into a "Discontinued" section, add the `discontinued`
   class and `data-state="discontinued"`, drop any dead Website link, and add a one-line `<p class="discontinued-note">` saying why
6. Update the hero's counts if they changed

## Live status eyebrow

The pill above the hero headline doubles as a live status badge. It's a link to the status page with
`data-status-eyebrow="stux-dev:*"` (the whole status page; `"<source>:<slug>"` would follow one monitor), and holds two spans:

```html
<a class="eyebrow" href="https://status.stux.dev" target="_blank" rel="noopener" data-status-eyebrow="stux-dev:*"><span class="eyebrow-label">Stux.Dev</span><span class="eyebrow-state" hidden></span></a>
```

`main.js` fills it from the same `summary.json` fetch as the cards and the status band (no second request). Once the
status loads, it shows only the status: All operational, Degraded, Partial outage or Major outage (one monitor: Online,
Degraded or Offline), hides `.eyebrow-label`, and adds the class `up`, `degraded` (also used for partial) or `down`. The
CSS keeps the eyebrow's size, padding, font and pill shape, and takes a status badge's colours (`--ok`, `--warn`,
`--bad`: text in the colour, background at 10%, border at 30%, 35% when down) and a 7px dot that pulses when up, but
not under `prefers-reduced-motion`. If the fetch fails, nothing changes and it stays the plain "Stux.Dev" eyebrow.
Check it in dark and light, and in an outage state (swap the `summary.json` response in the browser's dev tools).

## Seasonal overlays

`main.js` asks SeasonalOverlaysLibrary for today's preset from its calendar. It plays once per
browser session (a `sessionStorage` flag), never on its own for people with
`prefers-reduced-motion`, and the hero button (labelled with today's preset) replays it. If the
library isn't present, the button stays hidden and nothing else changes.

## Legal pages

All six live under `legal/` (`privacy`, `terms`, `cookies`, `imprint`, `disclaimer`, `opt-out`),
each its own folder with an `index.html`, linked from the **Boring Legal Stuff** hub at
`legal/index.html`. Keep them in sync with what the site actually does.

## Branches and going live

- **`main` is what's live.** Nothing is pushed to it directly: it only changes when a pull request from `staging` is merged. Merging into `main` deploys the site to GitHub Pages and publishes the release's GitHub Release (`.github/workflows/release.yml`).
- **`staging` is the last check before live.** It only changes when a pull request from `test` is merged. CI runs on it, and nothing deploys from it.
- **Work happens on `test`**, or on a feature branch off `test` that's merged back into it. Releases are made on `test` too; `commit.sh` / `commit.bat` refuse to run on `staging` or `main`.
- **Going live:** push `test` with its tag (`git push origin test --tags`), open a pull request into staging (`gh pr create --base staging --head test`), check staging once it's merged, then open one from staging into main (`gh pr create --base main --head staging`). Both need CI to pass and are reviewed and merged by Leo.

## Versioning

This project uses [Date Versioning](https://datevers.ing). To release:

1. Add a `## vYY.MM.DD` entry at the top of `CHANGELOG.md`, with its sections in this order: Added, Changed, Fixed, Removed, Security, Deprecated.
2. Set `VERSION.md` to the same bare version (no `v`): today's **UTC** date as `YY.MM.DD`, or `YY.MM.DD-1`, `-2`… for later releases the same UTC day. Never a future date. Use UTC, not local time: just after midnight in the UK it is still the previous day in UTC.
3. Run `bash tests/version.sh` and `node tests/site.test.js`.
4. Run `./commit.sh` (or `commit.bat` on Windows). It checks the version, commits and tags `vYY.MM.DD`, and never pushes.
5. Push `test` with its tags (`git push origin test --tags`) and open a pull request into staging (`gh pr create --base staging --head test`). Once it's merged and staging is checked, open one from staging into main (`gh pr create --base main --head staging`).

## Before committing

- Open changed pages via `./dev-server.sh` and click through: CI checks files and local links,
  but a live look is the only real check of how it renders
- Check both the dev-mode banner (default) and `--no-dev-mode` if you touched `dev-server.js` or
  `assets/js/dev-mode.js`
- Only link a repository if it is public: no "Repository" link on a card for a private or missing repo. Run `scripts/check-repo-links.sh` (needs `gh`) to list linked repos that are not public
- Give every card its full name, in its heading and its icon's alt text ("Stux.Dev Status", not "Status"), and its own icon, never a shared or generic one. A service without a logo of its own gets a badge-style icon (the brand's mark on a round avatar, with a badge saying what the service is) from `python -I scripts/badge-icons.py stux-dev <brand icon-light.png> assets/img/services` (the mark is at `https://global.media.stux.dev/icon-light.png`); add a glyph and file name there for a new one
