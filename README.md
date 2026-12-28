# sidecartridge-microfirmwares-store

The store of the microfirmwares (microservices) available for the SidecarTridge Multidevice
platforms and publishers.

**Live:** https://md-store.sidecartridge.com/

A public, static site so anyone can browse the catalog of microfirmwares available for the
SidecarTridge Multidevice family, with no device attached.

## Stack

Plain static site — no build step. The repo root is served as-is. (The site content —
`index.html`, styles, assets — is not in place yet; this repo currently carries the project
scaffolding, hosting, and backlog conventions.)

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Deploy

Pushing to `main` publishes to GitHub Pages via `.github/workflows/deploy.yml` (no build; the
repo root is uploaded as-is). The site is served over HTTPS on the custom domain in `CNAME`
(`md-store.sidecartridge.com`). In the repository settings, Pages → Build and deployment →
Source is **GitHub Actions**.

## Build guide

The `/build/` section is a step-by-step guide to writing a microfirmware. Its eleven Atari ST step
pages are **generated** from `tools/guide-src/` by `tools/build_guide.py`, which stamps identical
chrome, the step rail and the pager onto each one. Edit the source and re-run it:

```bash
python3 tools/build_guide.py
```

This is not a build step. It runs by hand and its output is committed, so the site is still served
as-is. See [`tools/guide-src/README.md`](tools/guide-src/README.md) for which files are generated
and which are hand-written.

## Catalog widget

`widget/carousel.js` shows the live catalog as a carousel on any page, such as the docs site:

```html
<div data-md-store-carousel data-platform="atari-st">
  <a href="https://md-store.sidecartridge.com/#atari-st">Browse all apps in the Store</a>
</div>
<script src="https://md-store.sidecartridge.com/widget/carousel.js" defer></script>
```

Add `data-creator="Retro Homebrew Collective"` (a creator's name or id) to show only that creator's apps.

It fetches `<platform>/apps.json` from this site at page load and renders inside a shadow root. Each
card opens its app through the store's `#<platform>/<uuid>` deep link. The snippet and live previews
are at [`/widget/`](https://md-store.sidecartridge.com/widget/).

## Cookies and analytics

Every page uses the same cookie banner and Google Analytics property as sidecartridge.com, from
`consent/`. Analytics only load after the visitor accepts them, and only when the page is served
from a sidecartridge.com host, so nothing is sent to Google before consent. A choice made on
either site applies to both. The banner is orestbida/cookieconsent v2.9.2 (MIT).

## Pulling an app from the catalog

`blacklist/<platform>.json` withholds app `uuid`s from that platform's catalogs. Add an entry:

```json
{ "uuid": "…", "name": "the app's name", "reason": "why it was pulled", "date": "YYYY-MM-DD" }
```

to the `blocked` array, commit, and the next build drops the app from every channel of that
platform (stable, test and dev), whoever published it. The next rebuild (every 6 hours) picks it up;
run `.github/workflows/rebuild-catalog.yml` by hand to make it immediate. Removing the entry puts the
app back. This affects the catalog only, so a device that already downloaded the app keeps it.

## Backlog

Development is tracked in `docs/epics/` (a local-only, git-ignored backlog; run
`./docs/epics/cockpit.sh` to regenerate `docs/epics/STATUS.md`).
