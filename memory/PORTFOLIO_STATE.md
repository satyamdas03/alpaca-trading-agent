# Portfolio State

**Last Updated:** 2026-12-07 Pre-Market Routine (ESTIMATED — Alpaca MCP disconnected, verification required)

## Account Overview
- Account Type: Paper Trading
- Account Number: PA3M6G5LMKMI
- Starting Balance: $100,000.00
- Current Cash: $80,000.00
- Total Portfolio Value: $99,988.99
- Buying Power: $179,988.99 (2x margin)
- Equity: $99,988.99
- Pattern Day Trader: No
- Alpaca API Key: PK7CLPEOIIEKMEVPNWEF4GPL22
- Alpaca Paper: true

## Open Positions (ESTIMATED — verify via Alpaca before trading)

**WARNING: 7-month context gap (4/23 → 12/7). All GTC stops expired 7/22. GLD likely far below stop.**

| Symbol | Side | Qty | Entry Price | Est. 12/4 Price | Est. Unrealized P&L | Est. P&L % | Note |
|--------|------|-----|-------------|-----------------|---------------------|------------|------|
| XLV | LONG | 47.707 | $146.73 | UNKNOWN | UNKNOWN | UNKNOWN | Verify |
| XLE | LONG | 124.076 | $56.42 | ~$62.91 | **~+$805** | **+11.5%** | WINNER — update stop |
| GLD | LONG | 13.772 | $435.66 | ~$346.91 | **~-$1,221** | **-20.4%** | URGENT SELL if open |

**CRITICAL: GLD stop expired July 22, 2026. GLD fell to ~$346 vs stop $405. SELL IMMEDIATELY if open.**

### Stop-Loss Orders — ALL EXPIRED (GTC expiry was 7/22/2026)
| Symbol | Order ID | Stop Price | Status |
|--------|----------|------------|--------|
| XLV | 71b7b3bf | $136.46 | EXPIRED — verify/replace |
| XLE | 63cbc6a9 | $52.47 | EXPIRED — replace with higher stop |
| GLD | f91b4932 | $405.17 | EXPIRED — position may be open at -20% |

### New Stop Orders Needed (after verification)
- XLE: New stop at $58.50 (protects $2.08/share gain)
- GLD: SELL if open
- XLV: Set new stop at -7% from current price once verified

## Allocation
- Cash: 80.0%
- Equities: 20.0%
- Options: 0%
- Crypto: 0%
- **Target in Risk-On: 40-50% equities (currently underdeployed)**

## Performance Tracking

### Daily Returns
| Date | Equity | Day P&L | Day P&L % | Cum P&L | S&P Day | S&P Cum | Alpha |
|------|--------|---------|-----------|----------|---------|---------|-------|
| 4/22 | $100,000* | -$6.90 | -0.007% | -$6.90 | -0.63% | -0.63% | +0.62% |
| 4/23 | $99,988.99 | -$4.11 est | -0.004% | -$11.01 | +1.05% | +0.42% | -0.43% |

*Portfolio history API shows $100,000 for 4/15-4/21 (no positions), then $99,993.10 on 4/22 close.

### Position P&L Detail
| Symbol | Entry | Last Close | Entry→Close | Day Chg | Stop | Distance to Stop |
|--------|-------|------------|-------------|---------|------|-------------------|
| XLV | $146.73 | $146.38 | -$16.59 | 0.00% | $136.46 | -6.78% |
| XLE | $56.42 | $56.72 | +$37.56 | +0.32% | $52.47 | -7.50% |
| GLD | $435.66 | $433.43 | -$30.77 | -0.42% | $405.17 | -6.52% |

All positions well above stops. No exits triggered.

### Benchmark Comparison
- S&P 500 YTD: +4.27%
- Portfolio YTD: -0.011% (since first trade 4/22)
- **Alpha: -4.28%** (significantly underperforming)
- Primary cause: defensive positioning in Risk-On market + 80% cash drag

## Market Context (2026-12-07 Pre-Market)
- S&P 500: 7,297.07 (-1.47% on 12/4) — tech selloff Friday (Nvidia, Tesla down)
- Nasdaq: 24,186.78 (-2.37% on 12/4) — Nasdaq rolling over
- Overnight futures: ES -0.5%, Dow +0.1%, Nasdaq -0.23%
- VIX: 21.67 (12/4 close), pre-market ~22.13 — +17.39% spike Friday
- 10Y yield: rising (supporting Fed hike expectation)
- Regime: **LATE CYCLE** — VIX 20-25, Fed hiking, tech selling off, inflation 3.8%

### Key Macro
- Fed: 95-96% probability +25bps hike Dec 9 → target 4.00–4.25%
- PCE inflation: 3.8% YoY (3-year high as of October)
- November CPI due Dec 10 — forecast 3.8–4.1%
- Oil: WTI $83–84, Brent $91–93 (down from $96/$105 on 4/23)

### Iran / Strait of Hormuz — Day 281
- 8% of normal traffic (6.4 ships/day vs 84.8 pre-crisis)
- Islamabad Memorandum (June 17) briefly reopened, frayed within days
- Iran's 7 conditions still unmet; diplomacy stalled
- Five tankers recently hit/caught fire
- CIA: Iran oil revenue running out by year-end — strategic patience working

### After-Hours Earnings
- Boeing (BA): Q1 beat significantly. Rev $22.22B vs $21.78B est, loss ($0.20) vs ($0.83) est. +5.53%
- IBM: Q1 beat but -6-7% AH on decelerating growth, AI disruption fears
- GE Vernova: +13.75% (best S&P, raised revenue forecast)
- Micron: +8.48% (AI memory demand, record close)
- United Airlines: -5.58% (jet fuel costs from Hormuz)

## Key Assessment
**Portfolio lagging S&P significantly.** Defensive positioning in Risk-On = opportunity cost.
- XLV flat (+0.32%) vs tech +2.31% = wrong sector for this regime
- XLE working (+0.54%) = Hormuz/oil thesis correct
- GLD underwater (-0.51%) = entry was near peak, gold bid still present
- 80% cash drag = missing most of S&P rally

**Regime is Risk-On. Strategy says increase Momentum, reduce Low Vol.**
Consider: adding XLK/QQQ for momentum exposure, maintaining XLE (oil tailwind).

## Infrastructure Status

### MCP Connectors
| Server | Status | Last Verified |
|--------|--------|---------------|
| Alpaca | DISCONNECTED (MCP) / WORKING (REST) | 2026-04-23 |
| Gmail | CONNECTED | 2026-04-23 |
| Google Calendar | CONNECTED | 2026-04-23 |

### API Keys
- Alpaca API Key: PK7CLPEOIIEKMEVPNWEF4GPL22
- Alpaca Secret: stored in docs/superpowers/plans (REST fallback working)
- Alpaca Paper: true

### CRON Jobs (Session-Only, Expire 7 Days)
| Routine | Schedule | Job ID | Next Fire |
|---------|----------|--------|-----------|
| Pre-Market | Weekdays 8:55 AM ET | 93231087 | 4/24 8:55 AM |
| Midday | Weekdays 12:00 PM ET | b3f3cc68 | 4/24 12:00 PM |
| Market Close | Weekdays 3:50 PM ET | 5a80a0f4 | 4/24 3:50 PM |
| Weekly Review | Fridays 5:00 PM ET | edd3dac0 | 4/25 5:00 PM |

**WARNING:** These CRONs are session-only. They die when Claude session ends and auto-expire after 7 days. For persistent scheduling, implement Windows Task Scheduler or cloud-based trigger.

### Backtesting Engine
- Phase 1: COMPLETE (46/46 tests passing)
- Modules: data/cache, data/alpaca_fetcher, signals/quality, signals/momentum, signals/regime, strategy/bull_strategy, sizing/half-Kelly, backtest/walk-forward
- Status: Ready for live validation

### Self-Learning Roadmap
- Saved in memory/SELF_LEARNING_ROADMAP.md
- 5 phases: Feedback Loop → Strategy Evolution → ML Enhancement → Multi-Agent → Continuous Improvement
- MVP: SQLite trade database with automated post-mortem