# The Economic Atlas · 金融经济研究图谱

A bilingual, responsive research atlas connecting financial history, monetary policy, public debt, industrial policy, AI finance and 2026–2035 scenarios.

## Live site (after GitHub Pages is enabled)

`https://jy1148.github.io/financial-economic-atlas/`

## What is included

- 9 accessible topic tabs: Overview, History, Monetary, Fiscal, AI Economy, Global, Simulation, Library, References.
- 13 curated links to the original Notion research pages, searchable and filterable.
- 18 external research links, including Federal Reserve History, FRED, academic papers and economic outlook portals.
- Bilingual Chinese/English interface and light/dark appearance.
- Interactive illustrative supply-and-demand scenario chart.
- Editable ten-year public-debt ratio stress test.
- Mobile-responsive, self-contained `index.html`, no build step and no backend.

## Deploy

1. Open [Repository Settings → Pages](https://github.com/JY1148/financial-economic-atlas/settings/pages).
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose **main** and **/(root)**; then **Save**.
4. Visit the site URL shown above after GitHub confirms deployment.

## Editorial policy

This repository is public. The website **summarizes** research and links to the primary Notion articles rather than copying sensitive private page content. Some referenced Notion pages may require the reader to sign in. Statements and causal interpretations from historical notes are presented as research arguments, not as settled consensus. The 2026–2035 scenario probabilities and indices are subjective educational illustrations; they are **not calibrated forecasts or investment advice**. The debt model is deliberately simplified and not country-specific.

## Research update workflow

Edit the `entries` list in `index.html` to add new article links (title, summary, tag, keywords, Notion page ID). Add primary-source references to `sources`. Inspect public visibility and remove private details before each push. The site does not auto-sync private Notion pages.

## Implementation

Vanilla HTML, CSS and JavaScript. No bundler required; open `index.html` directly to test locally.
