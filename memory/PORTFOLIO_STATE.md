# Portfolio State

**Last Updated:** 2026-11-30 Pre-Market Routine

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

## Open Positions (ESTIMATED — Alpaca REST API blocked by proxy on 11/30)
| Symbol | Side | Qty | Entry Price | Est. Current | Est. Unreal. P&L | P&L % | Cost Basis | Est. Market Value |
|--------|------|-----|-------------|-------------|-----------------|-------|------------|-------------------|
| XLV | LONG | 47.707 | $146.73 | ~$184.00 | ~+$1,815 | ~+25.9% | $7,000.00 | ~$8,778 |
| XLE | LONG | 124.076 | $56.42 | ~$64.00 | ~+$944 | ~+13.5% | $7,000.03 | ~$7,941 |
| GLD | LONG | 13.772 | $435.66 | ~$462.00 | ~+$363 | ~+6.1% | $6,000.00 | ~$6,363 |

**Est. total position value: ~$23,082. Cash: $80,000 (unchanged — no new trades since 4/23).**
**Est. net unrealized P&L: ~+$3,122 (+3.1%)**

**Data sources:** XLV from Fox Business/Schwab Nov 2026 quotes; XLE from State Street NAV Nov 12; GLD from Yahoo UK quote (~$462).
**CANNOT VERIFY until Alpaca API proxy unblock or MCP reconnection.**

### Stop-Loss Orders — ⚠️ ALL EXPIRED JULY 22, 2026
| Symbol | Side | Qty | Type | Stop Price | Order ID | Status |
|--------|------|-----|------|-----------|----------|--------|
| XLV | SELL | 47 | STOP | $136.46 | 71b7b3bf | **EXPIRED** |
| XLE | SELL | 124 | STOP | $52.47 | 63cbc6a9 | **EXPIRED** |
| GLD | SELL | 13 | STOP | $405.17 | f91b4932 | **EXPIRED** |

### NEW Stop-Loss Orders Needed (Manual Execution Required)
| Symbol | Side | Qty | Type | Recommended Stop | Distance from Est. | Rationale |
|--------|------|-----|------|-----------------|-------------------|-----------|
| XLV | SELL | 47 | STOP | $170.00 | -7.6% from $184 | Lock in ~$1,100 profit floor |
| XLE | SELL | 124 | STOP | $59.00 | -7.8% from $64 | Lock in ~$330 profit floor |
| GLD | SELL | 13 | STOP | $428.00 | -7.4% from $462 | Near breakeven protection |

## Allocation
- Cash: ~77.9% (est.)
- Equities: ~22.1% (est.)
- Options: 0%
- Crypto: 0%
- **Target in Late Cycle/Recovery: 30-40% equities — still underdeployed, but defensible**

## Performance Tracking (Updated 11/30/2026)

### Returns — Estimated (no live Alpaca data)
| Date | Est. Equity | Cum P&L | Cum P&L % | S&P Level | Alpha vs S&P |
|------|-------------|---------|-----------|-----------|-------------|
| 4/22 | $100,000 | -$6.90 | -0.007% | 7,064 | — |
| 4/23 | $99,988.99 | -$11.01 | -0.011% | 7,137 | negative |
| 11/30 (est) | ~$103,082 | ~+$3,082 | ~+3.1% | ~7,297 | see below |

### Benchmark Comparison (11/30/2026 vs 4/22/2026)
- S&P 500: 7,064 → ~7,297 = **+3.3%** since first trade
- Portfolio (est): $100,000 → ~$103,082 = **~+3.1%**
- **Alpha: ~-0.2%** — roughly tracking S&P but slight underperformance due to 80% cash drag
- Note: S&P had record highs in Oct (~7,500+) before Nov AI selloff; portfolio missed that upside but also avoided the drawdown

## Market Context (2026-11-30 Pre-Market)
- S&P 500: ~7,297 (est from futures data)
- Nasdaq futures: +0.95% (AI trade steadying)
- VIX: ~23.4–23.8 (Late Cycle, down from ~28 last Wed)
- Oil: Brent ~$90–96, WTI ~$84–86
- Regime: **LATE CYCLE → early Recovery transition**

### Key Context Since April 2026
- S&P hit record highs in Oct 2026
- Nov 5: AI crash — $2.5T wiped from Nasdaq 100 (-12.25% semis single session)
- VIX spiked to ~28 during AI selloff, now recovering to ~23.5
- Hormuz still disrupted but oil lower (demand concerns + partial supply recovery)
- Fed Warsh replaced Powell (May 2026), "wait and see" mode
- XLV hit all-time high in October 2026 → our position very profitable

## Infrastructure Status

### MCP Connectors
| Server | Status | Last Verified |
|--------|--------|---------------|
| Alpaca | DISCONNECTED (MCP) / BLOCKED (REST proxy) | 2026-11-30 |
| Gmail | CONNECTED | 2026-11-30 |

### CRON Jobs — ALL EXPIRED (session-only)
Previous CRONs died when April session ended. Need new CRON setup.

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