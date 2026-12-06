# SKILL: Edge Detection

> **Purpose:** Convert raw data into a calculated edge. This is the mathematical core of the system. If there is no edge, there is no bet.

---

## Core principle

The market (sportsbook) sets an implied probability for every outcome after taking their cut (the vig). Your job is to estimate the *true* probability better than the market does, then bet when your estimate beats the price you are actually paid by enough to overcome variance.

Three probabilities appear in every bet. Never mix them up:

```
Fair P       = the market's vig-free probability     → your STARTING POINT (Step 2)
Your P       = Fair P after your adjustments          → your estimate
Break-even P = 1 / decimal odds of the price you take → the bar you must clear
               (vig INCLUDED — you pay the vig on the bet you place)

Edge = Your P − Break-even P          (probability points)
EV%  = Your P × Decimal odds − 1      (= Edge × Decimal odds)

Bet only when: EV% ≥ [EDGE THRESHOLD from Project settings]
```

**Never measure edge against Fair P.** At -110/-110 the fair probability is 50.0% but you need 52.4% to break even. Measuring against 50% overstates every edge by ~2.4 points and turns passes into bets.

---

## Step 1 — Remove the vig

Sportsbooks build profit margin into every line. You must strip it out before comparing probabilities.

### Converting American odds to true implied probability

**For negative odds (favorites):**
```
Implied P = |odds| / (|odds| + 100)
Example: -150 → 150 / 250 = 0.600 = 60.0%
```

**For positive odds (underdogs):**
```
Implied P = 100 / (odds + 100)
Example: +130 → 100 / 230 = 0.435 = 43.5%
```

### Removing the vig (two-outcome markets)

```
Total implied = P(home) + P(away)   [will be > 1.0, that's the vig]
True P(home) = P(home) / Total implied
True P(away) = P(away) / Total implied

Example:
  Home: -110 → implied 52.38%
  Away: -110 → implied 52.38%
  Total: 104.76% (vig = 4.76%)
  True P(home) = 52.38 / 104.76 = 50.0%
  True P(away) = 52.38 / 104.76 = 50.0%
```

The vig-free number is **Fair P** — what the market believes. Use it as the base you adjust in Step 2. Do **not** compare your final estimate to it; compare to Break-even P.

### Break-even probability (the bar for the bet you place)

```
Break-even P = 1 / Decimal odds = the implied P of YOUR price, vig left in

  -110 → 1 / 1.909 = 52.4%
  -150 → 1 / 1.667 = 60.0%
  +130 → 1 / 2.300 = 43.5%
```

Line shopping lowers Break-even P directly: -105 instead of -110 drops it from 52.4% to 51.2%.

---

## Step 2 — Estimate your true probability

This is where skill separates from luck. Your model probability comes from combining:

### Factor weighting framework

```
Base probability (from historical matchup data):     30%
Recent form (last 10 games / 3 games for NFL):       20%
Injury adjustments:                                  25%
Situational factors (home/away, rest, travel):       15%
Market signal (sharp money, CLV trend):              10%
```

### Injury adjustments

Injury and situational adjustments are stated in the **sport's scoring unit** (points, runs, goals of expected margin), **never in percentage points of probability.** Work in two steps:

1. Move the market's fair line by the adjustment → your fair line.
2. Convert your fair line back to a probability (see "Converting a line change to probability" below).

**Only adjust for news the line has not already absorbed.** If the line moved when the injury broke, most or all of the value is already priced — check the opening-to-current move first (see the anti-bias checklist, "Recency market bias").

**NFL** (points of spread, for the injured player's team):
```
Starting QB out:          −(gap between starter and replacement), usually 1 to 7 points
  Elite starter → backup:          −5 to −7
  Average starter → backup:        −2.5 to −4
  Below-average starter → backup:  −0.5 to −2
  (Only true superstars are worth more than ~7. If your number exceeds that, recheck.)
Starting QB limited:      −0.5 to −2 points
Key OL starter out:       −0.5 to −1 point each (up to −1.5 vs an elite pass rush)
WR1 out:                  −0.5 to −1.5 points
CB1 out:                  +0.5 to +1 point for the opposing offense
```

**NBA** (points of spread):
```
Star player out (30+ min): −6 to −10 points (MVP-level at the top of the range; most stars less)
Two starters out:          −10 to −15 points
Key bench wing out:        −1 to −2 points
```

**MLB** (runs of expected margin — the run line itself stays at ±1.5):
```
Ace → replacement starter: −1.5 to −2.5 runs (scale down if the ace was on a pitch limit)
Closer out:                −0.2 to −0.4 runs
Key lineup spot out:       context-dependent (vs LHP/RHP matters)
```

**NHL** (goals of expected margin — the puck line itself stays at ±1.5):
```
Starting goalie scratched: −0.3 to −0.6 goals
Top center out:            −0.2 to −0.3 goals
```

### Converting a line change to probability

Rough rules of thumb — use them only to turn a point/run/goal adjustment into Your P:

```
NFL spread (cover probability):
  Each whole number the line crosses is worth about how often games land on it:
  ~2 to 3 percentage points per number between key numbers,
  ~8 to 9 for crossing 3 (−2.5 → −3.5), ~5 to 6 for crossing 7
NFL moneyline (win probability):
  Near a pick'em, ~3 percentage points per point of spread
  (a 3-point favorite wins ~59%, a 7-point favorite ~75%)
NBA spread:   ~3 percentage points per point near the number
College:      key numbers matter less; treat each point as ~2 to 3 percentage points
MLB / NHL:    convert runs/goals through the moneyline — re-derive the fair ML from the
              adjusted expected margin rather than adding percentage points directly
```

Example: market fair line Team A −2.5 (cover ≈ 50%). Team B's average starting QB is ruled out and the line has not moved → your fair line is about Team A −5.5 (3 points). That crosses 3 (~8 to 9), 4 and 5 (~2 to 3 each), so Your P(A −2.5 covers) ≈ 62 to 65%. Then run the Break-even and EV check in Step 3. If the line had already moved to −5, almost none of that is left.

### Situational adjustments

```
Home field advantage:
  NFL: +2.5 to +3 points (3 PPG historically)
  NBA: +3 to +4 points
  MLB: +0.2 to +0.3 runs
  NHL: +0.15 puck line

Rest advantage (days of rest difference):
  0 days vs 2+ days: +1.5 to +2 points
  Back-to-back (NBA): -3 to -5 points for B2B team

Travel fatigue:
  Cross-country west-to-east for 1pm ET game: -1 to -2 points
  3+ time zone shift: -1.5 to -2.5 points

Divisional games:
  NFL: no adjustment. Tested against the close (1999-2026), divisional dogs
  cover 52.0%, below the 52.4% break-even. Other sports: untested, no adjustment.

Weather (totals, outdoor only):
  NFL wind 15+ mph: lean under. The close under-adjusts by ~1.3 pts on average
    (56.2% unders, 642 games). Compare to the current total; don't cut it again.
  Baseball wind blowing in > 20mph: -1.5 to -2.5 on total (untested)
  Precipitation: -0.5 to -1 on total
```

---

## Step 3 — Calculate EV

```
EV% = (Your P_win × Profit per unit) − (Your P_loss × Stake per unit)
    = Your P × Decimal odds − 1
    = Edge × Decimal odds

Example:
  Bet: Team A -3.5 at -110
  Fair P (vig-free): 50.0%  |  Your P: 57.0%
  Break-even P: 52.4%  |  Edge: 57.0 − 52.4 = 4.6 points
  
  Decimal odds: 100/110 + 1 = 1.909
  Profit if win: $90.91 on $100 stake
  
  EV = (0.57 × $90.91) − (0.43 × $100)
     = $51.82 − $43.00
     = +$8.82 per $100 staked
     = +8.8% EV  ✅ exceeds 2% threshold
  Check: 0.0462 × 1.909 = 0.088 ✓
```

**All thresholds and tiers below are in EV%**, the same unit as `EDGE THRESHOLD` in the Project settings.

---

## Step 4 — Closing line value (CLV) as the real signal

CLV is the most important long-term metric in sports betting. If you consistently beat the closing line, you are finding real edge.

```
CLV = Closing odds − Your odds taken

Example:
  You bet -3.5 (-110)
  Game closes at -4.5 (-110)
  CLV = +1 point (you got the better number)
  
  You bet +130 on an underdog
  Game closes at +115
  CLV = negative (you got a worse number than the market settled at)
```

**Target:** Positive CLV on 55%+ of your bets over 200+ sample size = model is working.

Log CLV for every bet in your performance tracker.

---

## Step 5 — Market confidence tiers

Rate every candidate bet before sizing:

```
TIER A — HIGH CONFIDENCE
  Required: EV ≥ 4% + sharp money aligned + sport context clean + CLV positive recent trend
  Units: 4–5

TIER B — MEDIUM CONFIDENCE
  Required: EV ≥ 2.5% + no sharp-against signal + context clean
  Units: 2–3

TIER C — LOW CONFIDENCE / SPECULATIVE
  Required: EV ≥ 2% + one of: sharp aligned or strong context signal
  Units: 1

PASS
  EV < 2% OR anti-bias check flags a red flag OR data is incomplete/stale
```

---

## Step 6 — Market types and their edge characteristics

### Spreads
- Most efficient market (hardest to beat)
- Best edge source: line movement + injury adjustments the public hasn't priced yet
- Avoid: Betting on stale lines when news broke in the last few hours

### Totals
- More inefficient than spreads (easier to find edge)
- Best edge source: weather, pace mismatches, key pitching/goalie props
- Watch for: Public love for overs (public bias inflates over odds)

### Moneylines
- High variance, but can find value on dogs
- Best edge source: injury to opposing star not yet priced
- Avoid: Heavy favorites at -200+ (very little value even when right)

### Player props
- Highest inefficiency (books offer hundreds, can't set them all perfectly)
- Best edge source: minutes projections vs injury news, opponent defensive matchup
- Caution: Sharp books limit winners quickly — protect access

---

## Quick reference: when to pass, always

| Situation | Action |
|-----------|--------|
| EV < 2% | Pass |
| EV computed against Fair P instead of Break-even P | Recompute — it is overstated |
| Data is from yesterday or older | Refresh, then decide |
| Starter not confirmed | Wait until confirmed or pass |
| Anti-bias check flagged | Rerun analysis cold — if same result, proceed |
| Already at MAX UNITS for the day | Pass even on good edges |
| Bankroll at stop-loss level | Pass — pause and reassess first |
| Sharp money against your model | Reduce confidence tier by one; re-examine |
