# Cross-Exchange Spread Scanner — Showcase

> Public showcase of a production crypto spread-arbitrage scanner.
> The core engine and the trading bot are **private**; this repository contains the
> architecture write-up, screenshots, and sanitized API samples. No keys, no core code.
>
> Русская версия: [README.ru.md](README.ru.md)

## What it does

A 24/7 system that watches order books on **12+ venues** (Binance, Gate, OKX, Bitget,
BingX, Aster, Hyperliquid, LBank, spot + perpetuals + tokenized-stock wrappers),
computes cross-exchange spreads for **~30 000 exchange-pair links**, and feeds a
trading bot and a human operator with *verified* entry/exit opportunities:

- **Live order-book ingestion** — WebSocket + REST fallback per venue, ~**20 000
  book events/s** sustained, deduplicated by book (one book often serves many pairs),
  with per-venue reconnect and backfill strategies (e.g. LBank runs through tiered
  WS buckets over the Cloudflare IPv6 edge: tail lag p50 cut from 318 s to ~30 s).
- **Spread computation with honesty gates** — every row carries freshness of both
  legs (frame age *and* content age — they differ), freeze detection, price-consensus
  checks against neighbour venues, and an executability verdict. A spread the bot
  cannot actually take is flagged, not shown as profit.
- **1-second spread history** in ClickHouse for hot links + minute bars for all links,
  spliced so chart history survives stream gaps.
- **Round-based rating ("saws")** — instead of ranking pairs by percentile peaks,
  a pure state machine replays each link against a fixed economic threshold grid
  (entry θ ∈ {1, 1.5, 2, 3} pp; exit as the bot's lock rule `E_in + X ≥ m`),
  with **executability at t+10 s** (the bot's real latency), a 4-hour fail cap for
  entries that never converge, and append-only `rounds` storage. The UI ranks by
  **net harvest H (pp/hour)** with small-sample shrinkage `H·n/(n+3)`.
  Validated out-of-sample: top-decile spread 0.226 pp/h beats the legacy
  percentile score on 6/6 daily slices (Spearman IC 0.335).
- **Discovery tier** — a conservative minute-bar proxy of the same state machine runs
  over *all* links (close-only, entry and exit never inside one bar) to find new
  "saws" before they enter the hot 1-second set; calibrated against the 1s tier
  (median H₁ₛ/H₁ₘ ≈ 1.07).
- **Telegram alerting** — tiered alert bots by spread band, with per-band thresholds
  and dedup.
- **Self-monitoring** — the scanner watches itself (see below).

## Screenshots

Live rating — tokens ranked by net harvest (pp/hour), per-round entry/exit levels:

![Live rating](docs/img/live-rating.jpg)

Live spread chart — entry/exit series, candle mode, order books of both legs, and a
**funding band**: step lines of both legs' funding plus a green/red net fill
(short − long) so carry profit/loss is visible at a glance:

![Spread chart](docs/img/spread-chart.jpg)

Multitracker — one asset across all venues as a long×short matrix with funding deltas:

![Multitracker](docs/img/multitracker.jpg)

## Architecture

```mermaid
flowchart LR
  EX[12+ exchange feeds<br/>WebSocket + REST] --> CORE[Go core engine<br/>order books · spreads · gates<br/>freeze/consensus detectors]
  CORE --> CH[(ClickHouse<br/>1s history · minute bars · rounds)]
  CORE --> WEB[Go web server<br/>REST + WebSocket stream]
  CH --> WEB
  WEB --> UI[Web UI<br/>rating · charts · multitracker]
  WEB --> BOT[Trading bot<br/>private repo]
  WEB --> TG[Telegram alert bots]
  MON[Monitor suite<br/>reconciliation · prober · CUSUM · SLI] --> TG
  CORE -.-> MON
```

- **Core engine (Go)** — maintains all order books in memory (6 GiB budget),
  recomputes spreads in ~0.3 s per full pass, serves the bot over a WebSocket
  live-stream (1 snapshot + row upserts). Hot-path allocation is guarded by
  `testing.AllocsPerRun` watchdog tests.
- **Web server (Go, no frameworks)** — rating cycles stream TSV straight out of
  ClickHouse (tens of millions of rows per cycle, byte-level parsing, zero-alloc
  field split), REST handlers for charts, funding history (per-venue REST adapters
  with a 10-min cache), constructor, filters.
- **UI** — server-rendered pages + vanilla JS + `lightweight-charts` (vendored,
  no CDN dependency), Tailwind built offline. Kyiv-time axis everywhere.
- **Storage (ClickHouse)** — `spreads_1s` (hot links), `spreads_1m_core`
  (all links, OHLC with shadows), `rounds` / `rounds_disc`
  (ReplacingMergeTree, idempotent re-writes, `policy_version` so rule changes
  never mix histories).

## Self-monitoring (the scanner does not trust itself)

Five independent monitors run in production, each with a numeric threshold and a
Telegram escalation target:

| Monitor | What it checks | Example threshold |
|---|---|---|
| Reconciliation | our row price vs the venue's own REST book, time-aligned | alert if >10 % of in-band legs diverge >0.3 % over a 10-cycle window |
| Freeze prober | synthetic frozen leg injected into a shadow detector | must catch within 2× detection deadline; 82/82 caught |
| Staleness | stream gap distribution per leg | gap p99 per cycle |
| CUSUM drift | per-venue freeze-flag share vs its own baseline | drift accumulator per venue |
| Freshness SLI | share of tradable rows younger than the bot's ceiling | daily SLI with min/mean |

A hard-won lesson baked into the design: **timestamps lie**. A frame-receive
timestamp is not a price timestamp; a fresh frame can carry stale content; an old
row can still be truthful. The system therefore tracks frame age and content age
separately and judges rows by evidence, not by a single clock.

## Repository map (of the private project)

```
spreadcore/        Go core: books, spreads, gates, freeze shadow journal
spreadweb/         Go web: rating, rounds, charts, funding, filters, WS stream
  rounds.go        pure round state machine (policy grid, t+L executability)
  rounds_rank.go   harvest aggregation over ClickHouse rounds
  rounds_disc.go   minute-bar discovery tier + /api/pil-candidates
  fundinghist.go   per-venue funding-history adapters
web/               UI pages (vanilla JS + lightweight-charts, offline Tailwind)
monitors/          staleness + CUSUM + SLI daemon
reconciliation/    REST reconciliation monitor
```

## Sanitized API samples

See [`samples/`](samples/):

- [`funding-history.json`](samples/funding-history.json) — `/api/funding-history?ex=aster&symbol=ONE`
- [`pil-candidates.json`](samples/pil-candidates.json) — discovery-tier promotion candidates
- [`live-table-row.json`](samples/live-table-row.json) — one row of the bot feed, with
  the honesty fields (freshness verdicts, refresh reasons, phantom flags) visible

## Stack

Go · ClickHouse · vanilla JS + lightweight-charts · systemd · Telegram Bot API ·
exchange WebSocket/REST APIs (Binance, Gate, OKX, Bitget, BingX, Aster,
Hyperliquid, LBank, …)
