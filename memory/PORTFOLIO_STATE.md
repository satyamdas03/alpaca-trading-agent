# Portfolio State

**Last Updated:** 2026-12-02 Pre-Market Routine

> **⚠️ WARNING:** 7-month gap since last session (Apr 23 → Dec 2). Alpaca REST API blocked by proxy in this session. Account state below reflects LAST KNOWN values from Apr 23 + estimated changes. Verify actual state at next API-accessible session.

---

## ⚠️ CRITICAL: STOP ORDERS EXPIRED

GTC stop-loss orders on XLV/XLE/GLD had expiry 7/22/2026. These EXPIRED ~July 22. All positions have been UNPROTECTED since July 22. Set new stops immediately upon Alpaca access.

---

## Account Overview (Last Verified: 2026-04-23)
- Account Type: Paper Trading
- Account Number: PA3M6G5LMKMI
- Starting Balance: $100,000.00
- Last Known Cash: $80,000.00
- Last Known Portfolio Value: $99,988.99
- **Current Value: UNKNOWN — API blocked Dec 2**

## Open Positions (Last Known + Estimates)
| Symbol | Side | Qty | Entry Price | Last Known (4/23) | Est. Dec 2 | Est. P&L | Stop Status |
|--------|------|-----|-------------|-------------------|-----------|---------|-------------|
| XLV | LONG | 47.707 | $146.73 | $146.38 | ~$181-189 | +23-29% | EXPIRED 7/22 |
| XLE | LONG | 124.076 | $56.42 | $56.72 | ~$55-57 | -2% to 0% | EXPIRED 7/22 |
| GLD | LONG | 13.772 | $435.66 | $433.43 | Unknown | Unknown | EXPIRED 7/22 |

### XLV Price Evidence
- State Street NAV as of Nov 4, 2026: $189.65
- Schwab close Oct 22: $181.30
- Estimated Dec 2: ~$183-190

### XLE Price Evidence
- Google Finance: ~$55-57 (undated, estimated current)

### GLD Price Notes
- Gold elevated due to inflation (3.3% core) + geopolitical risk
- Entry $435.66 was near April peak; likely higher now (~$450-480 est)

## Allocation (Estimated)
- Cash: ~75-78% (est $75-78K)
- Equities: ~22-25% (est $22-25K market value)
- Options: 0%
- Crypto: 0%

## Performance Tracking

### Historical Daily Returns (Verified)
| Date | Equity | Day P&L | S&P Day | Alpha |
|------|--------|---------|---------|-------|
| 4/22 | $100,000 | -$6.90 | -0.63% | +0.62% |
| 4/23 | $99,988.99 | -$11.01 est | +1.05% | -0.43% |

### Estimated Performance Milestones
- Last verified value: $99,988.99 (Apr 23)
- S&P 500 Apr 23: 7,137.90
- S&P 500 Dec 1: 7,404.20 → S&P up +3.73% since last session
- **Portfolio performance since Apr 23: UNKNOWN** (positions not verified)
- Rough estimate if XLV +25%, XLE flat, GLD +10% on $20K: +~$5-6K → ~$105K
- S&P correction in November (worst since 2008): portfolio impact unknown

## Current Market Context (2026-12-02 Pre-Market)
- **S&P 500:** 7,404.20 (Dec 1 close, +0.81%, 3-day win streak)
- **S&P 500 Futures:** -0.17% to -0.3% (Nvidia scrutiny, yield pressure)
- **VIX:** ~19.61 (Dec 1 close, down from Nov peak of 35.89)
- **10Y Yield:** ~4.27-4.35% est
- **WTI:** ~$87
- **Brent:** ~$95
- **Regime: LATE CYCLE** (Fed hiking Dec 9, core inflation 3.3%, VIX near 20)

## Infrastructure Status

### MCP Connectors
| Server | Status | Last Verified |
|--------|--------|---------------|
| Alpaca | DISCONNECTED (MCP + REST blocked by proxy) | 2026-12-02 |
| Gmail | CONNECTED | 2026-04-23 |

### API Keys
- Alpaca API Key: stored in environment / docs/superpowers/plans (do not commit)
- Alpaca Secret: stored in docs/superpowers/plans (do not commit to git)
- Alpaca Paper: true

### CRON Jobs
- Previous CRONs from April 2026 ALL EXPIRED (7-day session-only)
- Need to recreate scheduled routines in new session
