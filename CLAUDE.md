# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Project site for kiyome and its clean-room projects ronin (Nomad, Rust) and unsu (Consul), built with Hugo, Tailwind CSS 4 and daisyUI 5. Deployed to GitHub Pages on every push to `main` via `.github/workflows/pages.yml`; pull requests run the same build without deploying. That PR build is the only check Renovate (`renovate.json`) waits for before automerging minor and patch updates 3 days after release, so keep it able to fail on a broken build.

## Commands

```sh
npm ci            # installs the Tailwind CLI and daisyUI that Hugo calls
npm run dev       # hugo server → http://localhost:1313/web/ (note the subpath from baseURL)
npm run build     # hugo --minify into public/
```

- Hugo's Tailwind step needs **Node 22** (it passes `--permission`, which Node 20 rejects with `bad option: --permission`). CI uses Node 22. With an older local Node, run through npx: `npx -y -p node@22 -c 'hugo server'`.
- There are no tests or linters. A successful `hugo` build plus a look in the browser is the check.

## How the CSS pipeline works

- `layouts/_partials/css.html` runs `assets/css/main.css` through `css.TailwindCSS` inside `templates.Defer`, so CSS is built after all pages render.
- Tailwind finds class names through `hugo_stats.json` (`[build.buildStats]` in `hugo.toml`, `@source "hugo_stats.json"` in `main.css`). A class used only in a template is picked up automatically; the cachebuster in `hugo.toml` rebuilds CSS when the stats change.
- Fonts are self-hosted from the `@fontsource/*` npm packages: `main.css` imports their CSS (Hugo passes the imports on to Tailwind through `skipInlineImportsNotFound`), whose `url(./files/…)` resolves next to the built CSS, so `hugo.toml` mounts each package's `files/` to `static/css/files` with `files` globs for the weights in use. A new weight needs both its `@import` and its glob.
- `main.css` holds the daisyUI themes `ronin` (light, default) and `ronin-dark` (follows `prefers-color-scheme`, no toggle), custom colour tokens in `@theme` with their dark values in a `prefers-color-scheme: dark` block, and a few hand-written classes (`.display`, `.tategaki`, `.hanko`, `.enso-stroke`). `<html>` must not carry `data-theme`, or the dark theme never applies.
- The root font size is 18px, 20px from 1024px (`html { font-size }` in `main.css`); since everything is in rem this scales type, spacing and the `max-w-6xl` page width together. Breakpoints are unaffected. Hero `h1`s step `text-4xl sm:text-5xl lg:text-6xl xl:text-7xl` so the longest tagline word ("orchestrator.") fits its column; check that after changing either.

## Structure

- `layouts/baseof.html` wraps three pages: `layouts/home.html` (kiyome, `/`), `layouts/ronin/section.html` (`/ronin/`) and `layouts/unsu/section.html` (`/unsu/`). Each project page is a section with `project: "<name>"` in `content/<name>/_index.md`.
- Partials: `nav`, `footer`, `css`, `enso` (animated ronin hero), `project` (returns the current page's `[[params.projects]]` entry, or nothing on home), `marks/{kiyome,ronin,unsu}`.
- `hugo.toml` `[[params.projects]]` drives nav, footer, project cards, favicons and page titles. Per project: `status` is the hero label, `repoPublic` toggles source/spec links and CTAs (false until that repository is public).
- ronin content lives in `data/ronin/vows.yaml` (the three principles), not in `content/`. Both project pages render "The path to 1.0" through `_partials/path.html` from `data/<project>/path.yaml` (roadmap phases; `current: true` marks the active one, drawn as a pulsing seal dot; phases before it show as done). Take the phases from `docs/spec/11-roadmap.md` in the project repository.
- The site is served under `/web/`, so asset links go through `relURL`.
- Logo sources are in `origin/`; copies used by the site are in `static/img/<project>/`.

## Design rules ("Sumi")

- Palette: washi `#fbfaf5` background, ink `#2b2b2b` text, sumi `#595857` secondary text, shu `#c73e3a` for the ensō, the accent stroke of the kiyome and unsu marks, the seal, the current phase and buttons. Tailwind tokens: `ink`, `sumi`, `shu`, `washi`; daisyUI `primary` is shu.
- Dark mode: ink and paper swap roles. Background `#2b2b2b`, text washi `#fbfaf5`, sumi becomes ginnezumi `#afafb0`, shu becomes sangoshu `#ee836f` for links and small text (original shu reaches only 2.8:1 on ink). `#c73e3a` stays in both modes through the `seal` token (`--color-seal`, `--color-seal-content` washi) and daisyUI `primary`: the ensō, the roadmap marker, the shu stroke of the kiyome and unsu marks, the hanko, the large `aria-hidden` kanji and red button fills (washi on it is 4.8:1). Never use `seal` for readable text in dark mode. Use the tokens, never raw hex, so both modes follow; the ronin code block uses daisyUI `neutral`, which stays dark in both.
- Flat colours only: no gradients, blur, glow, grain or noise overlays. Classic Japanese colours; keep it plain.
- The ensō logo must stay as it is. Its geometry (circle `r=80`, `stroke-dasharray="455 48"`, `rotate(-62 100 100)` in a 200×200 viewBox, from `origin/ronin-mark.svg`) is inlined in nav, footer, `_partials/marks/ronin.html` and `_partials/enso.html`; keep them in sync.
- The kiyome mark (Sanzui) and the unsu mark (Kasumi) are three round-capped strokes, two in `currentColor`, one in shu. Geometry from `origin/kiyome-mark.svg` and `origin/unsu-mark.svg`; keep `_partials/marks/` in sync with them.
- Motion: only the ensō brush-draw on load of the ronin page and the pulsing dot of the current roadmap phase, both disabled under `prefers-reduced-motion`.
- Contrast: on washi, `text-base-content` below about `/85` opacity fails 4.5:1. Use `text-sumi` for secondary text instead of lower opacities. Check new colours in both modes.
- Grid columns that hold code or long words need `grid-cols-1` / `min-w-0` so they can shrink on phones.
- Site copy is English.
