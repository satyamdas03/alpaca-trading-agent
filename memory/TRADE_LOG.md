# Trade Log

| Timestamp | Symbol | Side | Qty | Price | Rationale | Signal | Status |
|-----------|--------|------|-----|-------|-----------|--------|--------|
| 2026-04-22 09:31 ET | XLV | BUY | 47.707 | $146.73 | Defensive sector in Stress, UNH beat earnings | Low Vol ↑ in Stress regime | OPEN |
| 2026-04-22 09:31 ET | XLE | BUY | 124.076 | $56.42 | Oil at $99, Hormuz closed, direct beneficiary | Hormuz supply disruption | OPEN |
| 2026-04-22 09:33 ET | GLD | BUY | 13.772 | $435.66 | Safe haven in geopolitical Stress | Safe haven in Stress regime | OPEN |

---

## Orders Placed: 4/22 Pre-Market (Stress Regime) — ALL FILLED

| # | Order ID | Symbol | Side | Notional | Type | Status | Fill Price | Fill Time |
|---|----------|--------|------|----------|------|--------|------------|-----------|
| 1 | 69ed3794 | XLV | BUY | $7,000 | MARKET | FILLED | $146.73 | 9:31 AM ET |
| 2 | fa0dd584 | XLE | BUY | $7,000 | MARKET | FILLED | $56.42 | 9:31 AM ET |
| 3 | b2bb3e3b | GLD | BUY | $6,000 | MARKET | FILLED | $435.66 | 9:33 AM ET |

**Regime: STRESS → Late Cycle borderline**
**Total deployed: $20K (20%). Cash: $80K.**

---

## Risk Management Orders (4/23 Pre-Market)

| # | Order ID | Symbol | Side | Qty | Type | Stop Price | Status | Time |
|---|----------|--------|------|-----|------|------------|--------|------|
| 4 | 71b7b3bf | XLV | SELL | 47 | STOP | $136.46 | accepted | 2026-04-23 00:05 ET |
| 5 | 63cbc6a9 | XLE | SELL | 124 | STOP | $52.47 | accepted | 2026-04-23 00:05 ET |
| 6 | f91b4932 | GLD | SELL | 13 | STOP | $405.17 | accepted | 2026-04-23 00:05 ET |

**All GTC. Stop-loss at -7% from entry. Trailing stop on XLE blocked (shares held by stop order).**

---

## Daily P&L Tracking

| Date | Portfolio Value | Day P&L | Day P&L % | Cumulative P&L | S&P Day | S&P Cum |
|------|----------------|---------|-----------|-----------------|---------|---------|
| 4/22 | $100,000 | -$6.90 | -0.007% | -$6.90 | -0.63% | -0.63% |
| 4/23 | $99,988.99 | -$11.01 est | -0.011% | -$11.01 | +1.05% | +0.42% |

**Notes:** Day 1 P&L is unrealized. Actual close prices from Alpaca show portfolio at $99,988.99. S&P significantly outperforming — defensive positioning is the drag.

---

## TSLA Earnings Decision (4/22 After Close)

**TSLA Q1 2026 Results:**
- EPS: $0.41 (beat $0.37 est) ✅
- Revenue: $22.39B (miss vs $22.7B) ❌
- Gross margin: 21.1% (up 478 bps YoY)
- Capex guidance: $5B ABOVE prior → spending >$25B in 2026
- Robotaxi: expanded to Dallas/Houston, unsupervised, no fleet size disclosed
- After-hours: +4.3% initially, then gave back gains on spending news

**DECISION: NO TSLA TRADE.** EPS beat but revenue miss + massive spending increase = negative FCF. Stock gave back gains. Not a clean momentum signal.

---

## Position Performance Summary (4/23 Close)

| Symbol | Entry | Current | Total P&L | Day P&L | Stop | Distance to Stop |
|--------|-------|---------|-----------|---------|------|-------------------|
| XLV | $146.73 | $146.38 | -$16.59 | ~flat | $136.46 | -6.78% |
| XLE | $56.42 | $56.72 | +$37.56 | +0.32% | $52.47 | -7.50% |
| GLD | $435.66 | $433.43 | -$30.77 | -0.42% | $405.17 | -6.52% |

**All positions well above stops. No exits triggered.**

---

## ⚠️ CRITICAL: GTC Orders Expired July 22, 2026

All 3 stop-loss orders (71b7b3bf, 63cbc6a9, f91b4932) expired on July 22, 2026 as set.
Positions are OPEN but UNPROTECTED since July 22. 7.5-month gap in sessions.

---

## Orders Planned: 2026-12-08 Pre-Market (Late Cycle Regime)
**ALPACA MCP DISCONNECTED — Manual execution required.**

### PRIORITY 1: Reset Stop-Losses (URGENT — verify current prices first)
| # | Symbol | Side | Qty | Type | Target Stop | Rationale |
|---|--------|------|-----|------|-------------|-----------|
| 7 | XLV | SELL | 47 | GTC STOP | ~$170 (7% below est $183) | Protect gains, XLV up ~27% |
| 8 | XLE | SELL | 124 | GTC STOP | ~$52 (7% below est $56) | Near original; oil declining |
| 9 | GLD | SELL | 13 | GTC STOP | 7% below actual current price | Verify price via Alpaca first |

### PRIORITY 2: Consider Partial XLV Trim
| # | Symbol | Side | Qty | Type | Price | Rationale |
|---|--------|------|-----|------|-------|-----------|
| 10 | XLV | SELL | 23 | MARKET | ~$183 est | Take 50% profits in Late Cycle; keep 24 shares running |

**Decision on Order 10**: Execute if XLV opens above $178. Skip if already fell to stops.
**Signal**: XLV +27% in Late Cycle = prudent to bank partial gains before Fed hike volatility.
**Risk**: XLV could continue higher if healthcare outperforms; losing upside on 23 shares.
**Source**: Web research XLV est $183; Schwab Oct 22 $181.30, State Street Nov 4 $189.65.

### PRIORITY 3: Hold XLE, GLD — No New Positions
- **NO new momentum/tech trades** — NVDA scandal, Fed hiking, S&P declining
- **NO Broadcom trade** until earnings Wednesday — binary event risk
- Wait for Fed signal Wednesday → then reassess full regime + position sizing

### Position Performance Summary (12/8 Estimated)
| Symbol | Entry | Est. Current | Est. P&L | Est. P&L % | Stop Status |
|--------|-------|-------------|---------|-----------|-------------|
| XLV | $146.73 | ~$183 | +$1,732 | +24.7% | EXPIRED |
| XLE | $56.42 | ~$56 | -$52 | -0.7% | EXPIRED |
| GLD | $435.66 | unknown (~$510 est) | +$1,033 est | +17% est | EXPIRED |