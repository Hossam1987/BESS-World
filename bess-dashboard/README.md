# BESS Market Dashboard

Single-page React dashboard surveying 101 BESS, PCS, and MV-skid OEMs — built for procurement teams preparing technical bids and RFQs. Deploys as a static site on Vercel with zero build step.

## Structure

```
bess-dashboard/
├── index.html                          # The dashboard (React app, pre-compiled, ~273 KB)
├── vendor/
│   ├── react.production.min.js         # React 18.3.1 UMD (~10 KB)
│   └── react-dom.production.min.js     # ReactDOM 18.3.1 UMD (~129 KB)
├── vercel.json                         # Static config + cache/security headers
├── package.json                        # Metadata
└── README.md                           # This file
```

No build step. No external CDN. No dependencies. All data is embedded in `index.html`.

## Deploy

### Option 1 — Vercel CLI (fastest)

```bash
npm i -g vercel
cd bess-dashboard
vercel
```

Vercel auto-detects the static site, no further configuration required. Follow the prompts to choose a project name and scope. Subsequent deploys: `vercel --prod`.

### Option 2 — Vercel dashboard drag-and-drop

1. Visit https://vercel.com/new
2. Drag the entire `bess-dashboard` folder onto the upload area
3. Click **Deploy**

### Option 3 — GitHub integration

1. Initialize a repo and push:
   ```bash
   cd bess-dashboard
   git init && git add -A && git commit -m "Initial dashboard"
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
2. Import the repo at https://vercel.com/new — Vercel detects the static site and deploys.
3. Future pushes to `main` redeploy automatically.

## Local preview

```bash
cd bess-dashboard
npx serve .
# Open http://localhost:3000
```

Or any other static server — `python3 -m http.server 8000`, `php -S localhost:8000`, etc.

> ⚠️ Don't open `index.html` directly with `file://` — browsers block local-script loading from disk. Use a local server.

## What `vercel.json` does

- **`cleanUrls: true`** — strips `.html` from URLs (`/index` instead of `/index.html`)
- **Vendor caching** — `Cache-Control: max-age=31536000, immutable` on `/vendor/*` so React is cached for a year (file names are version-tied)
- **HTML revalidation** — `index.html` is revalidated each request so updates appear immediately
- **Security headers** — `X-Content-Type-Options`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`

## Updating

To replace the dashboard with a new build:
1. Drop the new `index.html` in place
2. `vercel --prod` (or push to your linked branch)

To pin a different React version, replace files in `vendor/`. The `index.html` references them by relative path, not version.

## Costs

This is a pure static deployment — well within Vercel's Hobby (free) tier for any realistic procurement-team usage (under 100 GB bandwidth/month, no compute, no edge functions).

---

*Compiled 2026-05-24 · 101 OEMs · 157 PCS/MV records · Vol. 01*
