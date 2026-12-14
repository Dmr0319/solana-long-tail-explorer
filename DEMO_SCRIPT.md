# Demo Video Script — Solana Long Tail Explorer (2–3 minutes)

English voice-over script with shot list. Target runtime: **2:30**.
Record the screen at 1080p, browser zoom ~110%, dark room / clean desktop.
Read the "Say" lines; do the "Show" actions. Total spoken words ≈ 330
(≈2.5 min at a calm pace).

---

## 录制前准备（中文说明）

1. **先测网络**：录制前打开 `index.html`（或本地服务器 `python3 -m http.server 8000`
   后访问 `http://localhost:8000`），确认能拉到 LIVE DATA（绿色徽标）。
   公开 CoinGecko API 有限流，录制前 5 分钟内不要反复刷新。
2. **兜底方案**：如果录制时 API 限流，页面会自动切到黄色 DEMO DATA——
   这正好可以按脚本第 6 段演示兜底逻辑，不要慌，也不要把 demo 数据说成实时数据。
3. **录制工具**：macOS 用 QuickTime / `Cmd+Shift+5`，Windows 用 `Win+G`，
   或用 OBS。只录浏览器窗口，关掉通知和无关标签页，隐藏书签栏个人信息。
4. **声音**：英文旁白照着 "Say" 念即可；怕口音可先录屏、后配音，或用字幕
   把 Say 文案烧进视频。语速放慢，段与段之间停 1 秒方便剪辑。
5. **剪辑**：剪掉加载等待（保留 1 秒以内），结尾定格在 Daily brief 区域 2 秒。
   导出 1080p MP4，上传 YouTube（Unlisted 也可以）或 Loom，再把链接填到提交表单。

---

## Shot list & script

### 0:00–0:20 — Hook + what it is
- **Show:** Page top: title, LIVE DATA badge, KPI cards. Slow scroll-free hold.
- **Say:** "Most crypto dashboards stop at Solana and a few large caps. The
  real stories — and the real risk — are in the long tail. This is Solana
  Long Tail Explorer: live CoinGecko market data, cross-checked against
  Solana on-chain state, in one zero-dependency HTML file."

### 0:20–0:45 — Ecosystem overview + on-chain panel
- **Show:** Point cursor at KPI cards (tokens tracked, market cap, breadth),
  then the Solana network panel (epoch, slot, TPS ticking values), then
  CoinGecko Trending.
- **Say:** "At the top: the tracked ecosystem at a glance — combined market
  cap, 24-hour volume and market breadth. Below that, live Solana mainnet
  state from public RPC: current epoch, slot, block height and estimated
  TPS. And CoinGecko's trending searches, so you can see what the crowd is
  watching."

### 0:45–1:20 — Long-tail discovery (the core)
- **Show:** Click **🌱 Long tail (<$500M)**, then **💧 Liquid**, sort by
  **Momentum score**, type `bonk` in search, clear it. Hover the movers chart.
- **Say:** "Here's the core workflow. One click filters to long-tail tokens
  under five hundred million market cap. Add the liquidity filter to keep
  only tokens with real turnover. Then sort by our Momentum Score — a
  transparent formula, shown right on the page, combining 24-hour and 7-day
  change with volume relative to market cap. Search works instantly, and
  every row carries its 7-day sparkline."

### 1:20–1:50 — Token detail + on-chain mint supply
- **Show:** Click a well-known token row (e.g. Jupiter or Bonk). Show the
  detail card: big sparkline, stats, mint address, live on-chain supply line.
- **Say:** "Clicking a token opens its detail: 7-day trend, range, distance
  from all-time high — and, crucially for the long tail, its verified mint
  address with live on-chain supply fetched from Solana RPC via
  getTokenSupply. Market data from CoinGecko, supply from the chain itself.
  If a mint isn't in our verified map, the app says so instead of guessing."

### 1:50–2:10 — Media output: daily brief + CSV
- **Show:** Scroll to Daily brief, click **Copy brief**, then **Export CSV**.
- **Say:** "For media and research workflows, the app writes a source-attributed
  daily brief you can copy and post, and exports the current filtered view
  to CSV for deeper analysis."

### 2:10–2:30 — Honest fallback + close
- **Show:** Click **View demo data**; show the yellow DEMO DATA badge and
  banner. Then click **Refresh live data** to return to LIVE.
- **Say:** "And because public APIs rate-limit, there's an honest fallback:
  clearly labelled demo data — never disguised as live — so the tool stays
  explorable offline. One file, no build step, no API key. Solana Long Tail
  Explorer: find the tokens beyond the majors. Thanks for watching."

---

## 录制检查清单（中文）

- [ ] 开头 3 秒能看到标题 + LIVE/DEMO 徽标
- [ ] 演示了：筛选（Long tail / Liquid）、排序（Momentum）、搜索
- [ ] 演示了：点击代币详情 + 链上 mint supply
- [ ] 演示了：Daily brief 复制 / CSV 导出
- [ ] 演示了：Demo 兜底徽标，并说明不是实时数据
- [ ] 全程没有出现 API key、钱包、私人信息、通知弹窗
- [ ] 时长 2–3 分钟，1080p，声音清晰或带英文字幕
