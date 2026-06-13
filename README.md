# SOC Operations Portal

A real-time SOC (Security Operations Center) alert monitoring portal built as a
single-page static web app. Dark cybersecurity theme, live 1-hour SLA timers,
critical alert cards, full ticket table, modal details, search/filter, and
"Simulate New Alert" support.

This project is intentionally **zero-build**: it's a single `index.html` that
loads Tailwind CSS via CDN and runs entirely in the browser, so it can be hosted
on any static host (GitHub Pages, Netlify, Vercel, S3, etc.).

## Run locally

Just open `index.html` in a browser, or serve the folder over HTTP:

```bash
# Python 3
python3 -m http.server 8000

# Node (any of)
npx serve .
```

Then visit <http://localhost:8000>.

## Public hosting via GitHub Pages

This repo ships with a GitHub Actions workflow
(`.github/workflows/deploy-pages.yml`) that publishes the site to GitHub Pages
on every push to `main`.

### One-time setup (do this once in the GitHub UI)

1. Open the repo on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.

After that, every push to `main` automatically (re)deploys the site. The
workflow can also be triggered manually from the **Actions** tab using
**Run workflow**.

### Public URL

Once the deploy workflow finishes, the site is available at:

<https://ronald7788.github.io/SOC-Testing/>

The exact URL is also printed at the end of the deploy job under
**Actions → Deploy to GitHub Pages → deploy → Deploy to GitHub Pages**.

## Features

- **Sticky header** with logo, live 24h clock, blinking "System Online"
  indicator, and analyst profile.
- **4 KPI cards** — Total Open, Finished, SLA Overdue, Within SLA.
- **Critical Alerts grid** with pulsing red borders on overdue cards, live
  MM:SS countdown or `+Xd Yh Zm OVERDUE`, color-graded progress bar
  (blue → yellow → orange → red), and "View Details" / "Mark Finished"
  buttons.
- **All Tickets table** with search (ticket / alert / GID / customer) and
  Open/Finished/All status filter.
- **Detail modal** with alert metadata, MITRE ATT&CK mapping, description,
  customer contact cards, and numbered response playbook.
- **Toast notifications** for "Mark Finished" and "Simulate New Alert".
- **Fully responsive** — 2-col KPI grid on mobile, 4-col on desktop;
  1 → 2 → 3 col alert cards; horizontally scrolling table.

## Data

All data is simulated in `index.html` (see the `alerts` array near the top of
the `<script>` block). Ticket times are calculated relative to page load, so
the SLA timers always show a realistic mix of counting-down and overdue.
