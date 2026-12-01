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

---

## Session: 2026-12-01 (Pre-Market Resume After Gap)

19. **GTC stop-losses expire.** Orders were set GTC with an apparent July 22 expiry noted. Without active session management, risk controls lapse. ALWAYS set calendar reminders to refresh stop-losses, or use longer-dated GTC orders. 5-month gap = 5 months of unprotected positions.

20. **Oil thesis can reverse fast despite thesis-confirming news.** Hormuz still closed on Dec 1 (Day 275) yet WTI fell 21% in November. Market pricing in hopeful political resolution after midterms even when physical reality unchanged. Geopolitical supply shocks can be overwhelmed by demand signals and sentiment. Never conflate the thesis with the trade outcome.

21. **GLD was a regime trade, not a long-term hold.** Gold peaked Jan 29 at $495.90 (up 14% from entry), then crashed to $333 by Nov 23 (down 32.8% from peak). We should have taken profit at peak or switched to trailing stop once up 14%. Safe-haven thesis held in Stress, but regime shifted and we didn't exit.

22. **A multi-month gap without monitoring is unacceptable.** CRON jobs are session-only and died. Without active routine firing, the agent went dark for 5 months. Persistent external scheduling is essential — Windows Task Scheduler, cloud triggers, or at minimum a watchdog that emails if no routine fires within 48 hours.

23. **Fed hiking cycle changes sector rotation.** April 2026: Risk-On, momentum/tech leading. December 2026: Late Cycle, Fed at 3.75-4%, hiking. Healthcare (XLV) is now the right play — was wrong in April (Risk-On), right in December (Late Cycle). Financial sector (XLF) benefits directly from rate hikes.

24. **Late Cycle requires higher cash buffer and shorter holding periods.** In Risk-On, deploy 40-50%. In Late Cycle, 30-40% max, with wider diversification. Concentration in 3 positions across 20% cash deployment was reasonable but position management lapsed.

25. **Nvidia is a bellwether for AI regime.** Nvidia -25% in November then +20% in one week. When the AI trade breaks, everything breaks together. Jensen Huang's congressional testimony is the kind of binary event that can reset the AI narrative for months.

## Rules
- Document what worked and what didn't
- Note any patterns observed across sessions
- Track strategy adjustments and their outcomes