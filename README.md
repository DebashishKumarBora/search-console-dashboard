# Search Console Dashboard

Organic Google Search performance for a portfolio of apartment communities in one view. Track clicks, impressions, click-through rate, and average position over time, with the top queries and pages driving traffic.

**[Live demo](https://debashishkumarbora.github.io)** . Part of a six-app property marketing intelligence suite.

> This is a portfolio demo. Every community, domain, and number is fictional sample data. No backend, no credentials, no real data.

## What it does

- Pick a community and a date window, then see clicks, impressions, CTR, and average position with period-over-period deltas.
- A daily trend line shows how organic visibility is moving.
- Top queries and top landing pages reveal what search demand each community is capturing.
- A device split shows how mobile, desktop, and tablet compare.

## How it works

The production version is a Google Apps Script web app: a client dashboard that calls server functions, which query live data sources. This demo keeps the entire client interface and all rendering logic intact and swaps only the data layer for realistic sample data, so what you see is the real interface running on safe data.

- Frontend: vanilla HTML, CSS, and JavaScript.
- Data source in production: Google Search Console API over a read-only service account.

## Files

- `index.html`: the full dashboard, self-contained.
- `architecture.svg`: how the app is structured.

## Credit

Concept and design by Debashish Kumar Bora.
[debashishkumarbora.github.io](https://debashishkumarbora.github.io)
