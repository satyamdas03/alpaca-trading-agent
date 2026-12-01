# Portfolio State

**Last Updated:** 2026-12-01 Pre-Market Routine — RESUMED AFTER GAP (last session was 2026-04-23)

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

## Open Positions (ESTIMATED — Alpaca MCP unavailable, must verify)

⚠️ CRITICAL: These are ESTIMATES. Stop-loss orders placed April 23 were noted as "expire 7/22." If expired, positions ran unmanaged since July 22. Verify in Alpaca immediately.

| Symbol | Side | Qty | Entry Price | Est. Current | Est. P&L | Est. P&L% | Status |
|--------|------|-----|-------------|-------------|---------|---------|--------|
| XLV | LONG | 47.707 | $146.73 | ~$172 | ~+$1,205 | ~+17.2% | LIKELY OPEN |
| XLE | LONG | 124.076 | $56.42 | $62.22 (Nov 30 confirmed) | +$719.64 | +10.3% | LIKELY OPEN |
| GLD | LONG | 13.772 | $435.66 | ~$333 (Nov 23) | ~-$1,413 | ~-23.5% | ⚠️ STATUS UNKNOWN |

**Est. total position value: ~$33,000-35,000 (if all 3 open)**
**Net estimated unrealized P&L: ~+$500 to +$1,500 (excluding if GLD stop hit)**

### Stop-Loss Orders — STATUS UNKNOWN (were set GTC, noted as expiring 7/22/2026)
| Symbol | Side | Qty | Type | Stop Price | Order ID | Last Known Status |
|--------|------|-----|------|-----------|----------|-------------------|
| XLV | SELL | 47 | STOP | $136.46 | 71b7b3bf | May be expired |
| XLE | SELL | 124 | STOP | $52.47 | 63cbc6a9 | May be expired |
| GLD | SELL | 13 | STOP | $405.17 | f91b4932 | May have triggered before expiry |

**GLD ALERT:** Gold fell from $435.66 (Apr entry) to $333 (Nov 23). Stop at $405.17 likely triggered, potentially before 7/22 expiry. If not triggered, position in deep loss.

### New Stop Orders to Place (PENDING ALPACA VERIFICATION)
| Symbol | Type | Qty | Stop Level | Rationale |
|--------|------|-----|-----------|-----------|
| XLV | STOP GTC | 47 | $157.80 | -7% from est. $170 |
| XLE | STOP GTC | 124 | $57.86 | -7% from $62.22 close |
| GLD | SELL MARKET | ALL | MARKET | Close if still open — thesis broken |

## Allocation (Estimated, as of Dec 1)
- Cash: ~65-70% (est. ~$66,000)
- Equities: ~30-35% (est. ~$33,000)
- Options: 0%
- Crypto: 0%
- **Target in Late Cycle: 30-40% equities (currently approximately appropriate)**

## Performance Tracking

### Historical Returns
| Date | Equity | Day P&L | Day P&L % | Cum P&L | S&P Day | S&P Cum | Alpha |
|------|--------|---------|-----------|----------|---------|---------|-------|
| 4/22 | $100,000* | -$6.90 | -0.007% | -$6.90 | -0.63% | -0.63% | +0.62% |
| 4/23 | $99,988.99 | -$4.11 est | -0.004% | -$11.01 | +1.05% | +0.42% | -0.43% |
| 12/01 | UNKNOWN — need Alpaca verification | | | | | | |

### Dec 1 Benchmark
- S&P 500 Nov 30 close: 7,344.73 (+0.65% on day)
- S&P 500 November: -3.1% (worst November since 2008)
- S&P 500 YTD: ~+7.3%
- Portfolio YTD: UNKNOWN (need Alpaca)
- **Alpha: UNKNOWN** — cannot calculate until actual account value confirmed

## Market Context (2026-12-01 Pre-Market)
- S&P 500: 7,344.73 (Nov 30 close)
- VIX: ~22 (Late Cycle, 20-25 band)
- Regime: **LATE CYCLE** — Fed hiking, inflation sticky, tech in correction
- 10Y yield: elevated (rising with Fed hike expectations)

### Key Macro
- Fed FOMC Dec 9: 95%+ probability +25bps hike (3.75%-4% → 4.00%-4.25%)
- CPI Oct: 3.8%, Core PCE: 3.3%
- S&P 500 November: -3.1%
- Nvidia: -25% in November, then +20% last week (Jensen Huang testimony today)
- Oil WTI: $83.06 (-21% in November)
- Hormuz: Still closed, Day 275, now mines in strait

### Key Events This Week
- Dec 1: Nvidia CEO Jensen Huang before Congress (AI chips, export controls)
- Dec 4: November NFP jobs report
- Dec 9: FOMC rate decision + dot plot
- Dec 10: November CPI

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