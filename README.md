# Solana Long Tail Explorer

**CoinGecko + Solana on-chain analytics for the tokens beyond the majors.**

A single-file, zero-dependency web app built for the Superteam Earn bounty "Long Tail: Analytics, Data & Media with CoinGecko Data" (CoinGecko).

Most dashboards stop at SOL and a handful of large caps. The interesting stories — and the risk — live in the long tail: micro-cap Solana tokens where turnover, momentum and liquidity change fast. Solana Long Tail Explorer pulls the top 100 tokens of CoinGecko's `solana-ecosystem` category, scores them with a transparent momentum formula, cross-checks the network and individual token mints against live Solana mainnet RPC, and turns the result into a shareable daily brief.

## Features

- **Live market table** — price, 24h / 7d change, market cap, 24h volume, volume-to-market-cap ratio and a 7-day sparkline for up to 100 Solana-ecosystem tokens.
- **Long-tail segments** — one-click filters: Long tail (<$500M), Micro cap (<$100M), Gainers, Losers, and Liquid (volume/market-cap > 5%), plus free-text search and sorting by any column. Stablecoins and wrapped majors are excluded by default, with a toggle to include them.
- **Transparent Momentum Score (0–100)** — computed in the browser from CoinGecko fields with the formula shown in the UI. Descriptive only — not a prediction, not financial advice.
- **Ecosystem summary** — combined market cap, 24h volume, market breadth, SOL price, and a top-movers bar chart.
- **CoinGecko Trending** — global trending searches, with an honest fallback to highest-momentum tracked tokens if the endpoint is unavailable.
- **Live Solana on-chain panel** — epoch, absolute slot, block height, epoch progress and estimated TPS from public mainnet RPC.
- **Token detail + mint supply** — click any token for its 7-day trend, 24h range, distance from ATH, circulating supply, verified mint address (built-in map) and live on-chain mint supply via `getTokenSupply`, with links to CoinGecko and Solscan.
- **Media-ready output** — an auto-generated, source-attributed daily brief you can copy and post, plus CSV export of the current filtered view.
- **Honest demo fallback** — if the public CoinGecko API is unreachable or rate-limited, the app switches to a built-in illustrative snapshot clearly labelled "DEMO DATA". Demo figures are never presented as live.

## How to run

No build step, no install, no API key. Open `index.html` directly, or serve it: `python3 -m http.server 8000` then visit http://localhost:8000. Any static host works (GitHub Pages, Netlify, Vercel).

## How the CoinGecko API is used

Base URL (public, keyless): `https://api.coingecko.com/api/v3`

- `GET /coins/markets?vs_currency=usd&category=solana-ecosystem&order=market_cap_desc&per_page=100&page=1&sparkline=true&price_change_percentage=24h,7d` — the token universe: price, market cap, volume, 24h/7d change, supplies, ATH change, 24h high/low, 7-day sparkline.
- `GET /search/trending` — trending searches panel.

The public keyless API is rate-limited, so the app makes only two CoinGecko calls per load, caches results in memory for 5 minutes, uses a 9-second timeout, and falls back to labelled demo data on any failure (including 429). No API key is embedded in the code; never commit a real key to a public repo. Market data attribution ("Powered by CoinGecko API") is shown in the header, footer, daily brief and this README.

## How Solana on-chain data is used

Public mainnet RPC `https://api.mainnet-beta.solana.com` (read-only JSON-RPC, no wallet, no signing): `getEpochInfo` (epoch, block height, progress), `getSlot` (absolute slot), `getRecentPerformanceSamples` (estimated TPS), `getTokenSupply` (live mint supply + decimals).

## Tech

One `index.html` file: HTML + CSS + vanilla JavaScript. Zero external dependencies — no CDN, web fonts, images, trackers or frameworks. Charts are inline SVG/CSS generated from the data.

## Limitations & honesty notes

CoinGecko's `solana-ecosystem` category can include multi-chain assets and its composition changes over time; figures are "tracked set" sums, not an official ecosystem total. Public endpoints are rate-limited and may be delayed; the UI always shows the data source and update time. Momentum Score does not predict prices. Nothing here is financial advice.

## License

MIT — do what you like, keep the attribution. Market data © CoinGecko; on-chain data via Solana mainnet RPC.
