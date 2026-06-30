# SOC-Testing

## Cursor Cloud specific instructions

### What this codebase is
This is the **SOC Operations Portal** — a single-file, fully client-side static web app
(`index.html`) that simulates a Security Operations Center real-time alert dashboard
(SLA countdown timers, KPI tiles, critical-alert cards, a tickets table, and a
"View Details" / "Mark Finished" workflow). All logic is plain vanilla JavaScript embedded
in `index.html`; styling is **Tailwind loaded from a CDN** and fonts from Google Fonts.

There is **no backend, no build step, no package manager, and no dependencies to install.**
Tailwind/fonts are fetched by the browser at runtime, so an internet connection is needed
for the page to render with full styling.

> Note: the application file (`index.html`) currently lives on the
> `cursor/soc-operations-portal-1943` branch (open PR). The `main` branch only contains
> `README.md` until that PR is merged. The GitHub Pages deploy workflow
> (`.github/workflows/deploy-pages.yml`, also on that branch) publishes the repo root as a
> static site on every push to `main`.

### Running it (development)
Serve the directory containing `index.html` with any static file server, then open it in a
browser. There is no hot-reload tooling; just refresh the page after editing `index.html`.

```bash
# from the directory containing index.html
python3 -m http.server 8000
# then open http://localhost:8000/
```

### Lint / test / build
There are **no lint, test, or build commands** configured in this repo — it is a static
HTML file. "Build" for production is simply uploading the directory as-is (see the Pages
workflow). Validate changes by opening the page in a browser and exercising the UI.
