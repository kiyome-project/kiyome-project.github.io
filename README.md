# web

Project site for [kiyome](https://github.com/kiyome-project) and its projects, [ronin](https://github.com/kiyome-project/ronin) (Nomad) and [unsu](https://github.com/kiyome-project/unsu) (Consul).
Built with Hugo, Tailwind CSS 4 and daisyUI 5. Replaces `ronin-web`.

```sh
npm ci          # installs the Tailwind CLI and daisyUI from package-lock.json
npm run dev     # hugo server on http://localhost:1313/web/
npm run build   # production build into public/
```

- Pages: `/` (kiyome), `/ronin/`, `/unsu/`
- Projects: `[[params.projects]]` in `hugo.toml` (name, kanji, tagline, summary, status, repo, `repoPublic`)
- Templates: `layouts/home.html`, `layouts/ronin/section.html`, `layouts/unsu/section.html`, partials in `layouts/_partials/`
- Marks: `layouts/_partials/marks/{kiyome,ronin,unsu}.html` (inline SVG), animated ronin ensō in `_partials/enso.html`
- Content data: `data/ronin/vows.yaml`, `data/ronin/path.yaml`
- Logos: `origin/` (sources), copied per project to `static/img/<project>/`

## Adding a project

1. Add a `[[params.projects]]` entry in `hugo.toml`.
2. Create `content/<name>/_index.md` with `project: "<name>"` in the front matter.
3. Add `layouts/<name>/section.html` and `layouts/_partials/marks/<name>.html`.
4. Put the logo set in `origin/` and `static/img/<name>/`.

Nav, footer, the project cards and the favicon pick the new project up from `hugo.toml`.

## Deployment

Every push to `main` builds the site and deploys it to GitHub Pages via `.github/workflows/pages.yml`
(Pages source: GitHub Actions). The workflow sets `baseURL` from the Pages configuration, so a custom domain works without changes here.
