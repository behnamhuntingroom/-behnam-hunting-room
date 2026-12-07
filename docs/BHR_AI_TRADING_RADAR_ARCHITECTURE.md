# BHR AI Trading Radar — Architecture Baseline

**Status:** Phase 0 — architecture and integration boundary  
**Target product:** BEHNAM HUNTING ROOM (BHR)  
**Implementation branch:** `feature/bhr-ai-trading-radar-architecture`  
**Production status:** Not deployed. No existing production site code or Worker has been changed.

## 1. Product objective

Build a market-monitoring and decision-support service inside BHR. It continuously evaluates configured markets, identifies rule-based setups, explains them, sends alerts, and measures outcomes. It does not place trades.

Initial priority instruments:
- XAUUSD (spot gold)
- NQ futures (Nasdaq-100 E-mini)
- BTCUSDT

Additional instruments (EURUSD, oil, DXY) are later-stage scope.

## 2. Non-negotiable trading rules

The deterministic strategy engine, not the language model, owns signal validity.

- Detect and label P1, P2 and P3 swings.
- A setup is not confirmed until a candle **body** breaks P2 in the intended direction; a wick-only break is not confirmation.
- Preserve bullish/bearish and confirmed/unconfirmed states across the 1-hour context and lower execution timeframes.
- Every setup must include its scenario, invalidation, entry condition, stop logic, targets, timestamp, instrument, timeframe and source-data quality.
- If required data is stale, incomplete, delayed or unavailable, output **WAIT / DATA UNAVAILABLE**, never fabricate a live price or a signal.
- No automatic order execution in this project scope.

## 3. High-level architecture

```
Independent market-data providers
  ├─ trades / quotes / OHLCV / sessions
  └─ (where licensed and available) depth / order-book data
                 |
                 v
        BHR Market Data Ingestion
        Cloudflare Worker endpoints
                 |
          validation + normalization
                 |
       Durable Object / streaming layer
                 |
       deterministic market engine
       ├─ candles and multi-timeframe state
       ├─ P1 / P2 / P3 structure
       ├─ BOS / CHoCH / liquidity events
       ├─ VWAP / volume-derived metrics
       └─ setup + invalidation rules
                 |
       AI explanation / summarization
       (never overrides rule-engine state)
                 |
       D1 persistence + outcome evaluator
       ├─ signals and snapshots
       ├─ forward outcome labels
       ├─ strategy/version metadata
       └─ performance and calibration
                 |
       BHR website dashboard + Telegram alerts

NinjaTrader 8 (user PC, optional bridge)
  └─ authorized local add-on / adapter
       └─ outbound authenticated connection
            └─ BHR ingestion endpoint
                 └─ supplementary Order Flow / DOM data
```

## 4. Data-source strategy

### Independent feed — primary availability path

Select a provider only after confirming:
- XAUUSD coverage and whether the feed is spot/CFD-specific.
- NQ contract coverage, including correct front-month/continuous-contract handling.
- BTCUSDT exchange/source definition.
- Historical intraday data for backtesting.
- Streaming transport, latency, uptime and reconnect behavior.
- Permission to display, store, derive and redistribute data to website users.
- Cost, rate limits and production-use terms.

Do not assume that a TradingView chart embed grants an API feed or redistribution rights. The current embedded charts remain visual widgets, not the system's authoritative data source.

### NinjaTrader bridge — supplementary path

NinjaTrader supplies specialist data that the independent feed may not provide, such as configured Order Flow, footprint/delta and DOM observations. A small local adapter can publish only the required normalized events to BHR over an outbound TLS connection.

Constraints:
- Do not change the user's NinjaTrader workspace, indicators, chart templates or settings.
- Do not require inbound ports on the user's router.
- The local adapter must be read-only and independently disableable.
- Protect bridge credentials; support rotation and revocation.
- If the PC or NinjaTrader is offline, independent market monitoring continues. Only NinjaTrader-specific fields become unavailable.
- Confirm NinjaTrader API/add-on licensing and supported access to each required data series before implementation.

## 5. Cloudflare service boundaries

| Component | Responsibility |
|---|---|
| Existing website | Display only; integrate a new Radar view without rewriting existing sections |
| Existing Worker `tiny-unit-4ed4` | Inspect before any modification; preserve current chat routes and bindings |
| New Radar Worker/service | Separate API surface for market ingestion, health, signals and alerts |
| Durable Objects | Live stream coordination, provider sessions, per-symbol state and fan-out |
| D1 | Relational history: signals, strategy versions, evaluations, alert delivery and audit events |
| Queues / scheduled tasks | Retryable processing, historical evaluation and periodic health checks |
| Workers AI | Explain and summarize already-computed facts; not the source of prices or trade confirmation |
| Telegram | Alert delivery; website remains the canonical signal history |

KV may remain suitable for small configuration/cache values, but it should not be the primary store for time-series signal history or evaluation records.

## 6. Core API contract (initial proposal)

All endpoints are versioned under `/api/radar/v1`.

- `GET /health` — service and provider health; includes last successful update and data age.
- `GET /instruments` — enabled instruments and feed capabilities.
- `GET /market/:symbol/snapshot` — latest normalized quote, candle state and timestamps.
- `GET /signals?symbol=&status=&limit=` — recent setups and their lifecycle.
- `GET /signals/:id` — complete setup, evidence, invalidation and evaluation state.
- `GET /performance/summary` — only statistically eligible, closed evaluation cohorts.
- `POST /bridge/v1/events` — authenticated, schema-validated NinjaTrader adapter ingestion.

The browser must never receive provider secrets or bridge credentials. Writes require authentication, authorization, rate limits and replay protection.

## 7. Signal lifecycle

`OBSERVING → CANDIDATE → CONFIRMED → ACTIVE → TARGET / STOP / INVALIDATED / EXPIRED`

A wick through P2 may create an observation, but cannot move a setup to CONFIRMED. Every transition is timestamped and stored with the engine version and source-data references.

## 8. Learning and performance controls

The first learning phase is measurement, not autonomous strategy mutation.

- Store every eligible signal, including WAIT and invalidated cases where useful for diagnostics.
- Evaluate outcomes using a documented horizon, execution assumptions, spread/commission and slippage model.
- Separate in-sample, validation and out-of-sample periods; use walk-forward testing.
- Track win rate, expectancy, profit factor, maximum adverse/favourable excursion, drawdown and sample size.
- Report probability only after calibration on a sufficiently large, relevant out-of-sample cohort. Otherwise show **insufficient evidence**.
- Compare strategy versions in shadow mode. No automatic parameter promotion; user approval is required.
- Prevent look-ahead bias, survivorship bias and duplicate signal counting.

## 9. Security, reliability and observability

- Secrets only in Cloudflare secret bindings; never commit tokens or API keys.
- Validate timestamps, symbol mapping, sequence numbers and payload schemas.
- Use idempotency keys and replay protection for bridge events.
- Track provider latency, stale-data duration, dropped messages, reconnects, queue failures and alert delivery.
- Display a visible data-status badge: LIVE, DELAYED, STALE or OFFLINE.
- Fail closed: stale or missing inputs suppress trade alerts.
- Keep an audit trail for signal creation, state changes and strategy versions.

## 10. Delivery phases

### Phase 0 — architecture baseline (this document)
- Isolated feature branch.
- No changes to `main`, production website or existing Worker.

### Phase 1 — repository and runtime audit
- Inventory current website routes/scripts and current Worker routes/bindings.
- Confirm custom-domain routing and deployment method.
- Confirm D1, Durable Objects, Queues and secret-binding availability.
- Produce a non-invasive integration plan.

### Phase 2 — market-data proof of concept
- Choose and license independent feeds.
- Implement one instrument first (XAUUSD), provider health and normalized candles.
- Validate timestamps, reconnects, latency and data gaps.

### Phase 3 — deterministic strategy engine
- Implement P1/P2/P3 and body-break confirmation with replayable historical tests.
- Add multi-timeframe state and WAIT behavior.

### Phase 4 — website Radar and alerts
- Add an isolated Radar page/panel; do not replace existing site sections.
- Add signal history, evidence and Telegram notifications.

### Phase 5 — NinjaTrader read-only bridge
- Confirm supported APIs and licensing.
- Build optional outbound adapter; test without changing the user's workspace.
- Merge independent and NinjaTrader evidence with explicit source labels.

### Phase 6 — outcome evaluation and calibrated statistics
- Store outcomes, backtest and walk-forward test.
- Add performance reports and shadow comparisons.

## 11. Decisions still required before live implementation

1. Market-data vendor and exact product/entitlements for XAUUSD, NQ and BTCUSDT.
2. Whether NQ feed is CME real-time licensed or delayed; user display/redistribution permissions.
3. Supported NinjaTrader 8 interface and exact Order Flow fields available through it.
4. Cloudflare account resources and current Worker configuration, inspected read-only.
5. Signal evaluation horizon and realistic spread/commission/slippage assumptions.

**Safety boundary:** Until these decisions and data validation are complete, the Radar must be labeled prototype and must not present simulated or delayed values as live trading signals.
