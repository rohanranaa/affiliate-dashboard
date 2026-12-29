# Affiliate Dashboard

Rohan Rana's affiliate earnings dashboard — Amazon Associates Japan, Klook Kreator,
Airalo (via Impact), Booking.com (via CJ) and Wise Influencer, all in one place.

Built with **React 18** (components + hooks). The whole app ships as a single
self-contained `index.html`: React 18.3.1 + ReactDOM production builds are
inlined and the JSX is precompiled, so there are **no external CDN
dependencies** and it deploys to GitHub Pages with no build step. The
component source is mirrored in `src/App.jsx`.

## Features

- Time-aware greeting, Total Balance card, dotted 6-month cash-flow chart
  (grey = paid, orange = pending)
- Programs list with real status (pending review / approval, action needed)
  and next steps; status can be updated in the Programs tab
- Add payments (program, amount, ¥ / $ / ₹, paid or pending, date, note),
  mark pending as paid, delete payments
- Reports: earnings by program, paid vs pending per currency
- Monthly goal with progress bar
- Sidebar navigation on desktop, bottom navigation + add button on mobile
- Data persists in the browser via `localStorage`

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a GitHub repository named `affiliate-dashboard`.
2. Upload `index.html`, `README.md` and `src/App.jsx` to the repo root
   (keep `index.html` at the root).
3. In the repo, go to **Settings → Pages**, choose branch `main` and folder
   `/ (root)`, and save.
4. The site goes live at `https://<username>.github.io/affiliate-dashboard/`.

## Data & sync note

Seeded with Rana's five real affiliate programs as of 29 Dec 2026; balance
starts at ¥0 because no program has paid yet. CJ (Booking.com) and Impact
(Airalo) are checked daily by Muse and new commissions are added to the
dashboard when they arrive. This GitHub version stores entries in the
browser (`localStorage`), so amounts added here stay on that device.
