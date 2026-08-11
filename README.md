# Search Console Dashboard

### &#9658; [**Open the live demo &rarr;**](https://debashishkumarbora.github.io/search-console-dashboard)

`https://debashishkumarbora.github.io/search-console-dashboard`

Organic Google Search performance for a portfolio of apartment communities in one view. Track clicks, impressions, click-through rate, and average position over time, with the top queries and pages driving traffic.

**[Live demo](https://debashishkumarbora.github.io)** . Part of a six-app property marketing intelligence suite.

> This is a portfolio demo. Every community, domain, and number is fictional sample data. No backend, no credentials, no real data.

## What it does

- Pick a community and a date window, then see clicks, impressions, CTR, and average position with period-over-period deltas.
- A daily trend line shows how organic visibility is moving.
- Top queries and top landing pages reveal what search demand each community is capturing.
- A device split shows how mobile, desktop, and tablet compare.

## Screenshots

A quick tour of the dashboard. It is best experienced live, so [open the interactive demo](https://debashishkumarbora.github.io/search-console-dashboard) and click through it yourself.

**Overview:** clicks, impressions, CTR, and average position with a daily trend.

![Overview](screenshots/overview.png)

**Clicks & impressions over time:** organic performance across the selected window.

![Clicks & impressions over time](screenshots/trend.png)

**Top Queries:** the searches driving the most organic traffic.

![Top Queries](screenshots/top-queries.png)

**Top Pages:** the pages earning the most clicks and impressions.

![Top Pages](screenshots/top-pages.png)

**By Device:** how organic performance splits across mobile, desktop, and tablet.

![By Device](screenshots/devices.png)


## How it works

The production version is a Google Apps Script web app: a client dashboard that calls server functions, which query live data sources. This demo keeps the entire client interface and all rendering logic intact and swaps only the data layer for realistic sample data, so what you see is the real interface running on safe data.

- Frontend: vanilla HTML, CSS, and JavaScript.
- Data source in production: Google Search Console API over a read-only service account.

## Files

- `index.html`: the full dashboard, self-contained.
- `architecture.svg`: how the app is structured.

## Built by Debashish Kumar Bora

Concept, design, and build by Debashish Kumar Bora, a marketing and data analyst who builds AI-powered dashboards and automation for property teams.

**[Want a walkthrough? Deb can show you this dashboard live →](https://debashishkumarbora.github.io)**
