# Superteam Earn submission — copy-paste text

Track: **Long Tail: Analytics, Data & Media with CoinGecko Data**
Deadline: 2026-12-16 07:59 (Asia/Shanghai)

Replace the three `<...>` links after uploading. Everything else can be
pasted as-is.

---

## Project name

Solana Long Tail Explorer

## One-line description

Live CoinGecko analytics for Solana's long-tail tokens, cross-checked
against Solana on-chain state — in one zero-dependency HTML file.

## Links

- Live app / demo: <GitHub Pages URL, e.g. https://dmr0319.github.io/solana-long-tail-explorer/>
- Public GitHub repo: <https://github.com/Dmr0319/solana-long-tail-explorer>
- Demo video (2–3 min): <YouTube / Loom / X link>

## Project description (paste into the description field)

Most crypto dashboards stop at SOL and a handful of large caps. The
interesting stories — and the risk — live in the long tail: micro-cap
Solana tokens where turnover, momentum and liquidity change fast.

**Solana Long Tail Explorer** pulls the top 100 tokens of CoinGecko's
`solana-ecosystem` category and turns them into insight:

- **Ecosystem at a glance** — combined market cap, 24h volume, market
  breadth (gainers vs losers), SOL price, top-24h-movers chart and
  CoinGecko trending searches.
- **Long-tail discovery** — one-click segments (Long tail <$500M,
  Micro cap <$100M, Gainers, Losers, Liquid with volume/market-cap >5%),
  instant search, sortable columns and 7-day sparklines. Stablecoins and
  wrapped majors are excluded by default so they don't drown the signal.
- **Transparent Momentum Score (0–100)** — computed in the browser from
  CoinGecko fields with the formula shown in the UI:
  `50 + 1.2×(24h %, capped ±20) + 0.5×(7d %, capped ±30) + 40×min(volume÷mcap, 0.5)`.
  Descriptive only — not a prediction, not financial advice.
- **Media-ready output** — an auto-generated, source-attributed daily
  brief you can copy and post, plus CSV export of the current filtered
  view for deeper analysis.
- **Honest demo fallback** — if the public CoinGecko API is unreachable
  or rate-limited, the app switches to a built-in snapshot that is
  clearly labelled "DEMO DATA" everywhere. Demo figures are never
  presented as live.

Built during the hackathon as a single `index.html` file: no build step,
no install, no API key, zero external dependencies. Open the file or
serve it statically and it runs.

## How CoinGecko API is used

Base URL (public, keyless): `https://api.coingecko.com/api/v3`

- `GET /coins/markets?vs_currency=usd&category=solana-ecosystem&order=market_cap_desc&per_page=100&page=1&sparkline=true&price_change_percentage=24h,7d`
  — the token universe: price, market cap, volume, 24h/7d change,
  supplies, ATH change, 24h high/low and 7-day sparklines. Every KPI,
  filter, score, chart and the daily brief is derived from this response.
- `GET /search/trending` — the trending-searches panel.

Only two CoinGecko calls per load, 5-minute in-memory cache, 9-second
timeout, labelled demo fallback on any failure (including HTTP 429).
No API key is embedded or committed. Market data is attributed
("Powered by CoinGecko API") in the header, footer, daily brief and
README.

## How Solana is used

Public mainnet RPC (`https://api.mainnet-beta.solana.com`), read-only
JSON-RPC — no wallet, no signing, no transactions:

- `getEpochInfo`, `getSlot`, `getRecentPerformanceSamples` — live network
  panel: epoch, absolute slot, block height, epoch progress, estimated
  TPS.
- `getTokenSupply` — when you select a token, its verified mint address
  (built-in map of well-known mints) is cross-checked against live
  on-chain mint supply, with Solscan links. Tokens outside the verified
  map say so explicitly instead of guessing an address.

So market data comes from CoinGecko and supply/network truth comes from
the chain itself — exactly the cross-check long-tail research needs.

## Tech / setup

One `index.html` (HTML + CSS + vanilla JS), zero dependencies, charts are
inline SVG/CSS. Run it by opening the file, `python3 -m http.server 8000`,
or any static host (GitHub Pages). No `.env` values are required —
`.env.example` in the repo documents that. Full setup, endpoint table and
honesty notes are in the README; 2–4 screenshots are in `screenshots/`
and embedded in the README.

## Team

- Dmr0319 — solo builder (design, code, demo). Contact via Superteam
  Earn / X: @fengqinghed. Solana payout wallet is set on the Superteam
  profile.

## Built during the hackathon

New project built from scratch for this track in December 2026. Not a
reskin of the Builder Kit or any starter template.
