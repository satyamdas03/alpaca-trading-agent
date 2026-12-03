# Lessons Learned

## Session: 2026-04-22 (Pre-Open Assessment)

1. **Ceasefire extensions can flip regime overnight.** Trump went from "bombing" to "indefinite extension" in hours. Oil jumped $4 on the news. Always check regime BEFORE trading, not from yesterday's notes.

2. **VIX >25 = Stress, not Late Cycle.** Previous sessions called this "Late Cycle leaning Stress." With Hormuz closed and VIX confirmed >25, this is full Stress. Call it what it is.

3. **Two days, zero trades = unacceptable.** Backtesting engine and MCP verification are done. No more excuses. Tomorrow we trade.

4. **Iran/Hormuz is the dominant macro driver.** Everything else (earnings, Fed) is secondary. Oil and VIX move in lockstep. Trade the regime, not individual stocks.

5. **TSLA earnings = binary event.** Don't pre-position. Wait for results, then decide.

5. **IRGC ship seizures change the Hormuz calculus.** Commercial vessels being actively attacked and seized is escalation beyond just "blockade." Oil risk is higher than VIX implies — VIX dropped on ceasefire headline but fundamentals unchanged.

6. **TSLA earnings = pure binary risk.** P/E of 235 means miss = big drop, beat = big pop. Don't size large either direction. If trading, keep to $3-5K max.

7. **Day orders + paper trading = no partial fill risk.** But always verify fills at open before planning next moves.

7. **Day orders + paper trading = no partial fill risk.** But always verify fills at open before planning next moves.

8. **TSLA EPS beat ≠ clean buy signal.** EPS beat $0.41 vs $0.37 but revenue miss + spending shock erased after-hours gains. Mixed signals = no trade. Wait for clean directional catalyst.

9. **Stop-losses can block trailing stops.** Alpaca holds shares for stop orders, so you can't place a trailing stop on the same shares. Solution: cancel stop-loss, place trailing stop when position appreciates enough to justify it.

10. **Defensive positions lag in relief rallies.** SPY +1.03% on 4/22, our portfolio -0.04%. That's the cost of Stress-regime positioning. Don't chase — regime hadn't shifted to Risk-On yet.

11. **VIX regime shifts can be deceptive.** VIX crashed to ~17.48 (Risk-On) but Hormuz still closed, oil >$100, IRGC seizing ships. VIX reflects ceasefire headline, not Hormuz reality. Don't blindly shift to momentum just because VIX < 20. Use HYBRID approach when macro and VIX disagree.

12. **Alpaca MCP can disconnect.** REST API with direct keys works as fallback. Always have API keys accessible for curl-based recovery.

## Session: 2026-04-23 (Market Close)

13. **Regime timing is everything.** Opened positions in Stress regime, but market shifted to Risk-On within 24 hours. Defensive positions now significantly lagging S&P (+1.05% day vs our -0.01%). Entry regime ≠ current regime — must adapt positions to current regime.

14. **80% cash in Risk-On = massive opportunity cost.** S&P up +1.05%, Nasdaq +1.64% while we have $80K sitting idle. In Risk-On, at minimum deploy 40-50% capital. 20% is too conservative.

15. **XLE is the one position working.** Oil tailwind from Hormuz is real and persistent. XLE +0.54% while XLV flat and GLD underwater. When regime and position thesis align, that's the winner.

16. **GLD entry was too high.** Bought at $435.66 (near peak). Gold pulled back to $433.43. Entry timing matters — even for safe havens, buy on dips not on spikes.

17. **Hormuz escalation is accelerating, not resolving.** IRGC seized 2 more ships. Oil jumped 4% in a day. The "ceasefire" is purely symbolic — actual military actions are escalating. Market ignoring this at its peril. Our XLE position benefits, but we need contingency plans for sudden resolution (oil crash scenario).

18. **Boeing beat earnings significantly** — loss of ($0.20) vs ($0.83) expected, record backlog. BA +5.53%. Missed opportunity — we should have had BA on watchlist given Hormuz/oil impact on airlines (contrarian: BA benefits from resolution, not escalation).

## Session: 2026-12-03 (Pre-Market, 7-Month Gap)

19. **GTC stop orders expire ~90 days (Alpaca).** Orders placed April 23 expired July 22. This left positions with ZERO downside protection for 4+ months. Critical lesson: Every routine must verify that stop orders are still active. After any session gap > 30 days, treat all stop orders as expired.

20. **Session gaps kill risk management.** A 7-month scheduling failure left positions unmonitored. If positions went against us during this period (GLD likely -15%), there was no protection. The backtesting engine and scheduled cron jobs must be maintained. Verify cron job health on every startup.

21. **Regime can change dramatically in a gap.** April 2026: Risk-On (VIX ~17). December 2026: Late Cycle (VIX ~20, Fed hiking, dollar at 20-month high, real yields 18-year high). Defensive positions (XLV, GLD) that were right for Stress may now be wrong for a tightening cycle where gold is under pressure from real rates.

22. **Gold and high real rates are incompatible.** When 10-year real yields are at 18-year highs, gold faces a structural headwind — gold pays no yield, so higher real rates increase the opportunity cost. Our GLD entry at ~$435 (gold ~$4,350/oz) may now be a significant loser at gold ~$3,700. Never hold GLD through a rate-hiking cycle without reassessing.

23. **Hormuz duration risk exceeded thesis.** Original thesis: short-term disruption → XLE benefits. The crisis persisted 9+ months. Brent rose from $100 to $115 (Oct) then fell back to $95 (Dec) — the initial spike already corrected. XLE may be flat or negative relative to April entry depending on market price. Long-duration geopolitical trade requires regular revalidation.

24. **Bitcoin bear market is a leading risk-off indicator.** Bitcoin -11% overnight while gold surges = defensive rotation happening in real time. When crypto is in a sustained bear market, it typically precedes broader risk-off in equities by weeks. Use crypto trend as secondary regime confirmation signal.

25. **Chip export controls are an existential sector risk.** Nvidia CEO confirming Chinese chip diversion in Senate testimony = potential for new, severe export restrictions. Any tech position in the semiconductor supply chain faces binary policy risk. Avoid concentrated semi bets without understanding current regulatory environment.

---

## Rules
- Document what worked and what didn't
- Note any patterns observed across sessions
- Track strategy adjustments and their outcomes