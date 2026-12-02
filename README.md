# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/xszee/token-radar-01-r7-main/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/xszee/token-radar-01-r7-main/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

The badges above are live: rank links to this entry's place on the make.fun leaderboard, reward to the bounty page.

The radar estimates implied protocol value from snapshot data. Round seven rebuilds the ranking around expected value: the board now answers "worth farming next" as expected payoff, not conditional value.

## The model (round 7)

**Size curve (kept).** Implied value follows a power law in TVL, fitted on the 128 launched peers: `implied = 1058 × TVL^0.5223 × category × status`. The size slope is −0.4777 on the log market-cap/TVL ratio. Walk-forward MALE 1.6930 → 1.4615; leave-one-out MALE 1.6233 → 1.2234.

**Category adjustment (kept).** The winsorized median of the size residual per category, shrunk toward zero with weight n/(n+20). Range 0.67×–1.38×. Walk-forward 1.4615 → 1.5030 (slightly worse); leave-one-out 1.2234 → 1.2007 (better). Kept with strong shrinkage because the peer record shows real category gaps and it prevents a pure-TVL sort.

**Expected value (new in round 7).** The board ranks by `expected value = implied value × token odds`. A $98.7M conditional value at 17.5% odds is worth $17.3M of expected value; the same value at 6.0% odds is worth $5.9M. Age enters the value through the odds: under 180 days 6.0%, 180–365 days 11.2%, over a year 17.5%, age unknown 27.4% (the peers' record, shrunk toward the global 16.9%). Farming is a bet on a launch happening — the rank prices the bet, not the prize alone.

**Growth (dropped).** 7-day TVL change as a value term fails both tests: walk-forward 1.5030 → 1.5496, leave-one-out 1.2007 → 1.3231. It still gates the Farm verdict (growth must be ≥ 0) but never moves the value.

**Age (dropped).** Tracking age as a value term fails both tests: walk-forward 1.5030 → 2.1348, leave-one-out 1.2007 → 1.2348. It still sets the holding window, and it now enters the ranking through the token odds, but never moves the value directly.

**Breadth (dropped).** Chain count fails both tests and its slope flips sign between fits: walk-forward 1.5030 → 1.4306, leave-one-out 1.2007 → 1.2089. Negligible and unstable, so it is out.

**Six more terms tested and dropped (round 7).** Move size |growth| (1.5030 → 1.6616 walk-forward, 1.2007 → 1.3230 leave-one-out), growth × size (1.4496 / 1.2880), age bands (1.4964 / 1.2007), age-unknown flag (1.5030 / 1.2444), chains multi/single (1.5008 / 1.2338), growth sign/hot (1.5391 / 1.3316). None improves the smooth metrics on both tests.

**Final model.** Leave-one-out MALE 1.2007, so every expected value carries an honest range of ±3.3×. The dashboard shows that range next to every value and states what the model does not claim.

**Tested on fresh data.** The snapshot is sealed 2026-11-14. On 2026-12-02 the same model, fitted only on the sealed peers, was scored against 122 fresh peers from DefiLlama's live list: median error 1.24, mean |error| 1.48, RMSE 1.97 — better on mean/RMSE than its own sealed leave-one-out (1.59 / 2.11), far better than a prior-only guess (1.77 / 2.23). The model is not overfit to one date. The board itself is still built from the sealed snapshot only.

## Token odds

Token odds come from the peers' record, by age band, shrunk toward the global launch rate of 16.9% (128 of 758): under 180 days 6.0%, 180–365 days 11.2%, 365 days and over 17.5%, unknown age 27.4%. Odds now do two jobs: they rank the board (expected value) and they feed the $/hour farm verdict.

## Farm verdicts

Every board entry carries a seven-step farming plan with concrete costs (gas/fees in $) and time (minutes/hours/days), plus a $/hour verdict: expected capture = expected value × 0.05% capture share, minus high-end fees, divided by active hours. Step 3 (the routine) reacts to the protocol's own 7-day TVL change: falling more than 5% gets a check-the-decline routine, rising more than 20% gets a confirm-the-gain routine. **Farm** when the protocol is pre-token, conditional implied value ≥ $25M, and 7-day growth ≥ 0. **Watch** otherwise. **Use, don't farm** when the token likely already trades (status factor 0.25).

The token status screen flags likely-trading products using category and name signals for stablecoins, wrapped or staked assets, exchanges, and chains. Trading-signal rows are NOT ranked as opportunities: the board ranks pre-token protocols only. Five watchlist rows trip the screen (bittensor-dtao, hive-protocol, mezo-earn, noble, usdd); they stay in the board because the gate requires full watchlist coverage, marked "Use, don't farm" and shown as reference, not as picks.

## The board

173 rows: all 40 watchlist protocols plus the 133 strongest eligible pre-token records below its $50M TVL floor. The top 10 is 100% pre-token: Sentora, Steakhouse, Gauntlet, Veda, Defi Saver AM, Polymarket, Lightning Network, OnRe, Upshift, OpenTrade. All 758 snapshot protocols are accounted for in the reasoning (128 launched comparators, 614 pre-token with no market cap, 16 recorded-token zero-market-cap). The dashboard is sortable and filterable, with a detail view per protocol showing the value derivation, the honest range, and the seven-step plan.

The dashboard reads the generated data file for the ranked board, category calibration, watchlist coverage, and the largest live-token market caps. The board and dashboard assets are written to the selected output folder when the program runs.
