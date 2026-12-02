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

## 2026-12-02 Pre-Market Trade Plan (Alpaca API Blocked — Manual Execution Required)

**Regime:** LATE CYCLE (VIX 19.6, Fed hiking Dec 9, core CPI 3.3%, Hormuz ongoing)
**Alpaca Status:** REST API blocked by proxy. Cannot execute directly.

### Priority 1: Risk Management (Execute as soon as Alpaca is accessible)

| # | Symbol | Action | Type | Qty | Stop Price | Rationale |
|---|--------|--------|------|-----|-----------|-----------|
| A | XLV | SELL STOP | GTC (1-yr expiry) | 47 | $171 est (-7% from ~$184) | Old stop expired 7/22. XLV est +25% — protect gains |
| B | XLE | SELL STOP | GTC (1-yr expiry) | 124 | $52 est (-7% from ~$56) | Old stop expired 7/22. XLE roughly flat |
| C | GLD | SELL STOP | GTC (1-yr expiry) | 13 | TBD | Old stop expired 7/22. Set at -7% from verified current price |

**Note:** Stop prices are ESTIMATES. Use actual current prices from Alpaca to set exact -7% stops.

### Priority 2: Hold — No New Positions Until Dec 9 Fed Decision

| Catalyst | Date | Action If... |
|---------|------|-------------|
| Nov Jobs Report | Dec 4 | Strong jobs → Fed more hawkish → stay defensive. Weak jobs → Fed may pause → consider QQQ |
| Fed Rate Decision | Dec 9 | Hike + pause signal → add QQQ/XLK. Hike + further hike signal → stay defensive |
| CRM/SNOW Earnings | Dec 2 AH | Strong tech earnings → sentiment shift → watchlist XLK |

### Priority 3: Watchlist (Post-Dec 9)
- **QQQ/XLK:** Add if Fed pauses after Dec 9 hike + VIX holds below 18
- **BRK.B:** Buffett succession transition — quality play, now Greg Abel CEO
- **XLP:** Consumer staples for further defensive diversification
- **XLE:** Maintain — oil thesis intact (Hormuz 28% capacity, WTI $87)

---

## Position Performance Summary (4/23 Close)

| Symbol | Entry | Current | Total P&L | Day P&L | Stop | Distance to Stop |
|--------|-------|---------|-----------|---------|------|-------------------|
| XLV | $146.73 | $146.38 | -$16.59 | ~flat | $136.46 | -6.78% |
| XLE | $56.42 | $56.72 | +$37.56 | +0.32% | $52.47 | -7.50% |
| GLD | $435.66 | $433.43 | -$30.77 | -0.42% | $405.17 | -6.52% |

**All positions well above stops. No exits triggered.**