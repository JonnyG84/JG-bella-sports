# SKILL: NFL Context

> **Purpose:** Sport-specific knowledge that adjusts edge calculations for NFL-specific factors the base model doesn't capture.

---

## Key edge sources in NFL betting

### 1. Quarterback injuries (highest impact in sports)
All adjustments in this file are **points of spread**, not percentage points of probability. Convert to probability with the edge-detection skill ("Converting a line change to probability").

- Starting QB out → adjust by the **gap between the starter and his replacement**, usually 1 to 7 points:
  - Elite starter → backup: -5 to -7 points
  - Average starter → backup: -2.5 to -4 points
  - Below-average starter → backup: -0.5 to -2 points
  - Backup is a proven starter: subtract about 1 to 2 points from the gap above
  - Practice-squad / rookie call-up with no starts: add about 1 to 2 points to the gap
  - Only true superstars are worth more than ~7. If your number is bigger, recheck it.
- **Always confirm QB status** before betting any NFL game
- **Check whether the line already moved** on the news; only the unpriced part is edge

### 2. Offensive line integrity
- OL is underweighted by public; sharps attack it heavily
- Each OL starter out → -0.5 to -1 point; up to -1.5 each against an elite pass rush
  (2+ starters out vs a top pass rush → roughly -2 to -3 points total)
- Check: starting RT/LT/LG matchup vs opponent's top pass rusher

### 3. Situational spots: tested, and the closing line already prices them

Every spot below was backtested against the closing spread on all 7,147 NFL regular-season games from 1999 through Week 13 of 2026 (`bella-sports-betting`, `reports/20261206_nfl_situational_rules.md`). You need 52.4% to break even at -110. **None of these clears it. Don't move a number for any of them, and never let one be the reason for a bet.**

| Spot | Old rule | Cover % vs close | Read |
|---|---|---|---|
| Off a bye | +1.5 to +2.5 pts | 50.7% (742 games); 48.6% since 2013 | No edge |
| Divisional game | Cut spread 20-25% | Dog 52.0% (2,669); 49.3% on 6+ lines since 2013 | Below the vig. Don't cut |
| Divisional rematch | Cut further | Dog 51.1% (1,323) | No edge |
| Div dog won last 3 meetings | Red flag, don't fade | 47.5% then 61.3% across eras (191) | Unstable. Ignore |
| Revenge (lost last meeting by 14+) | Slight edge | 51.0% (1,208) | No edge |
| Trap / look-ahead | Fade the trap favorite | Fading went **43.8%** (137); looser version 52.6% | Wrong way. Don't fade |
| Team's primetime ATS record | Fade poor primetime teams | 51.4% fading, 50.0% backing | Past primetime record doesn't predict |
| Primetime underdog | Public loves primetime favs | 49.5% (1,067) | No edge |

It's fine to *mention* a spot as context. It doesn't count toward edge, confidence or units.

Still worth checking because it's market-aware rather than a trend: **Thursday short week plus a key injury.** Treat it as an injury question (sections 1-2) and only count what the line hasn't already moved.

### 4. Rest and travel
Bye-week rest is priced (see the table above). Don't add points for it.

### 5. Weather (totals only)
Tested the same way, against the closing total:

- **Wind 15+ mph (outdoors): lean under. This is the one tested edge.** 56.2% unders over 642 games, +7.3% ROI at -110. It's positive in every five-year block since 1999 and gets stronger with more wind (53.9% at 10-14 mph, 58.8% at 18+).
  - The close already drops in wind. It just under-adjusts, by about **1.3 points** on average. Compare to the *current* total, and don't cut the total again by 1.5-2.5 on top of a line that already moved for the forecast.
  - The backtest used measured game-time wind. You're betting a forecast, so the real edge is a bit smaller. Bet it late when you can, and recheck the forecast within a few hours of kickoff.
  - Only 58 games since 2022, so log every wind under and keep grading it.
- **Cold (25°F or colder): no edge.** 47.6% unders (126 games). Don't cut the total for cold alone.
- **Dome team outdoors in wind or cold: not significant.** 53.6% (211 games). At most it's a tiebreaker on a wind under, never a reason by itself.
- **Precipitation:** not tested (no data). Untested, so it doesn't count as edge.

### 6. DVOA context
- Reference Football Outsiders DVOA (Defense-adjusted Value Over Average)
- Search: `Football Outsiders DVOA current week`
- High-DVOA offense vs low-DVOA defense: edge exists even if line looks right
- Specifically: passing DVOA differential is strongest predictor

### 7. Pace and totals
- Calculate: (Team A plays/game + Team B plays/game) / 2 vs league average
- Fast pace teams: lean over on totals
- Search: `[team] pace of play [current season]`

### 8. Public bias patterns
Tested against the close. Fading the public's favorite spots doesn't pay:

- Home teams cover 48.8%, so they're slightly overpriced, but fading them (51.2%) still loses to the vig
- Dogs of 7+ ("fade the public darling"): 51.7%, -1.4% ROI
- Primetime unders ("public loves overs"): 52.1%, -0.6% ROI
- Contrarian at 70%+ public: **untested.** There's no historical splits data, and live splits sources contradict each other. Use a sharp book's price (Pinnacle or Circa) as the read on sharp money instead of ticket %. Never bet a fade on public % alone (see the anti-bias checklist).

---

## NFL-specific red flags (lean to pass)

```
❌ QB status not confirmed by Thursday (for Sunday games) — wait or pass
❌ The line already moved toward your side on the news — your "edge" may be
   the move counted twice (Week 11 2026: 0-4 siding with big completed moves)
❌ Total hasn't moved despite major injury news — sharp books disagree
❌ Your only reason is a situational spot (trap, revenge, bye, primetime,
   divisional) — all tested at no edge vs the closing line
```

---

## Bet type preferences by situation

| Situation | Preferred bet type |
|---|---|
| Key injury news dropped today | Spread or ML (adjusts fastest) |
| Wind 15+ mph forecast (outdoors) | Total, lean under (the one tested edge) |
| Blowout candidate (elite vs cellar) | First half spread (reduces garbage time noise) |
| High-total game | First half over (prevents late game script affects) |

---

## Sources to search for NFL context

```
Search queries to use:
"[team] depth chart this week [date]"
"[team] practice report [Wednesday/Thursday/Friday]"
"Football Outsiders DVOA week [N]"
"[team] snap counts week [N]"
"[team] pace of play [season]"
"[QB name] injury update [date]"
"NFL line movement [date]"
```
