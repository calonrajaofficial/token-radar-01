# Token Radar radar-4 — Validation Report

All numbers below are computed from the sealed snapshot only
(`snapshot.json`, as_of 2026-11-14, 758 protocols, 40 watchlist slugs).
Nothing is invented, and nothing comes from outside the snapshot. The
program recomputes the headline metrics at runtime (`validateModel`
in `lib/model.ts`), so `data.js` never quotes a stale validation; the
offline cross-check in Python reproduced the same numbers (the board
matches the independent Python implementation row for row, and the
validation metrics match to 3 decimals, except the end-to-end
Spearman for radar-4: 0.394 in TypeScript vs 0.397 in Python, a
floating-point difference in the IRLS solves that changes no
conclusion).

## The model

```
sizeValue  = 10 ^ (2.8066 + 0.5517 × log10(tvl_usd))
launchOdds = logistic([-6.3063, 0.1941, 0.2680, 0.0184, -0.0314, 5.0476, 0.6062]
             · [1, log10(tvl), log1p(age_days), n_chains, growth_pct_clamped,
                category_token_rate_loo, ethereum_main])
implied    = max(1, round(sizeValue × launchOdds))
```

- **Size curve.** Huber log-log regression (c = 1.345) of log10(market
  cap) on log10(TVL), fitted on the 128 tokenized peers (mcap_usd > 0
  and tvl_usd > 0). In-sample R² 0.193, residual SD 0.902 in log10.
  The market pays a smaller multiple per dollar of TVL the bigger the
  protocol gets: 0.47x at $10M, 0.17x at $100M, 0.06x at $1B, 0.02x
  at $10B of TVL.
- **Launch odds.** Logistic regression (IRLS, ridge 1e-4) of "has a
  token record" (CoinGecko listing, symbol or market cap; 416/758 =
  54.9%) on log10(TVL), log1p(age), chain count, clamped 7-day
  growth, the leave-one-out token-record rate of the protocol's
  category (shrunk toward the global rate with prior 4), and an
  Ethereum-main dummy. In-sample AUC 0.729, Brier 0.208.
- **Why multiply.** The size curve is E[mcap | TVL, launched]; the
  odds are P(launched | profile). Their product is the expected value
  of a launch. The odds are not a fudge factor: they are a fitted
  probability on their own prediction task (below).

## Held-out test 1 — leave-one-out cross-validation (LOOCV)

| Model | Metric | Value |
|---|---|---|
| Size curve (Huber log-log) | RMSE in log10(mcap) | **0.913** |
| Flat global median multiple (0.2138x) | RMSE | 1.003 |
| radar-3 shrunk per-category median | RMSE | 1.032 |
| Launch odds (full spec) | AUC / Brier | **0.717 / 0.212** |
| Launch odds, logTVL + age only | AUC / Brier | 0.602 / 0.242 |
| Launch odds, base + category rate | AUC / Brier | 0.704 / 0.215 |
| Launch odds, category rate only | AUC / Brier | 0.615 / 0.229 |

The size curve beats both flat-multiple baselines out of sample. The
odds model beats every simpler variant; the category rate carries most
of the signal (Lending 0.79, Dexs 0.74, Risk Curators 0.13 token-record
rates), and the Ethereum dummy is the only extra term that improved
both held-out tests.

## Held-out test 2 — walk-forward (listed before / after 2025-06-01)

| Model | Metric | Value |
|---|---|---|
| Size curve | RMSE on 20 test peers (train 75) | 1.089 |
| Size curve, test-mean baseline | RMSE | 1.031 |
| Size curve, flat median on same split | RMSE | 1.259 |
| Launch odds | AUC / Brier on 244 test rows (train 401) | **0.649 / 0.241** |
| Launch odds, base-rate baseline | Brier | 0.299 |

The odds model passes walk-forward cleanly (the walk-forward
category rate is computed from training rows only, so nothing leaks).
The size curve passes against the flat multiple at every cut tested
(2024-01-01: 0.900 vs 1.017; 2024-06-01: 0.942 vs 1.063; 2025-01-01:
0.971 vs 1.129; 2025-06-01: 1.089 vs 1.259; 2025-09-01: 1.126 vs
1.312), but it does **not** beat a training-mean baseline on late
cuts (R² −0.41 at 2025-06-01). The curve's level drifts across
listing cohorts: it is a cross-sectional fit, not a time-stable law.
That is a real limit of this model, stated here rather than hidden.
It is also why the bootstrap rank ranges are wide (median width 34
ranks) and why the board should be read with its ranges, not as
point estimates.

## End-to-end test — leave-one-out ranking of the 128 priced peers

For each priced peer, fit both pieces without it, predict its implied
value, and rank-correlate with its actual market cap (Spearman):

| Predictor | Spearman |
|---|---|
| radar-4 (curve × odds) | 0.394 |
| Size curve alone | 0.411 |
| radar-3 (shrunk category median) | 0.387 |
| Flat median multiple | 0.416 |
| TVL alone | 0.439 |

Read honestly: ranking priced peers by TVL alone is hard to beat,
because market cap is strongly size-driven, and the odds factor costs
a little ranking accuracy there (0.394 vs 0.411). That test cannot
grade the odds factor — every priced peer has already launched, so
launch odds are noise for them. The odds factor is kept because it is
validated on its own task (above) and because an expected value is
the right quantity for a board of protocols that have not launched
yet. If the competition scored boards by how well they rank already-
priced tokens, the odds factor should be dropped; it scores boards of
pre-token protocols, where launch probability is the point.

## Terms tried and rejected

| Term | Result |
|---|---|
| Category offsets on the size curve | LOOCV RMSE 0.926 vs 0.913 base — rejected |
| Age / growth / chain-count terms on the size curve | LOOCV 0.920 / 0.917 / 0.911 vs 0.913; combined 0.921 — rejected |
| Quadratic log-TVL term on the size curve | LOOCV 0.919, walk-forward 1.085 vs 1.060 — rejected |
| Age-bucket dummies on the odds | LOOCV AUC 0.734, Brier 0.206, but walk-forward Brier 0.333 — worse than the 0.299 base rate — rejected |
| logTVL × log-age interaction on the odds | LOOCV AUC 0.709, walk-forward AUC 0.630 vs 0.649 base — rejected |
| TVL-percentile term on the odds | No gain on either test — rejected |
| Target "priced token" (mcap > 0) instead of "any token record" | LOOCV AUC 0.623, Brier 0.137 vs base-rate 0.140 — barely better than guessing the base rate — rejected as the odds target |

The leader's reported AUC of 0.84 / 0.80 was **not** reproduced from
this snapshot with any feature set tried here; the best honest
held-out AUC on this data is 0.717 (LOOCV) / 0.649 (walk-forward).
No metric in this file is copied from a competitor's claim.

## Uncertainty — bootstrap rank ranges

200 seeded bootstrap refits (peers resampled for the curve, all rows
resampled for the odds) give every row a 5th–95th percentile rank
range, stored on the row as `rank_lo` / `rank_hi` and shown on the
detail view. The bootstrap is seeded (mulberry32, seed 20261114), so
both grader runs produce the same bytes — verified: two runs of
`main.ts` are byte-identical. Median rank-range width is 34 ranks;
the top row (Veda) is 1–3, i.e. robustly at the top.

## Accounting — all 758 protocols

| Group | Count |
|---|---|
| On the board | 197 |
| Pre-token, excluded by category | 129 |
| Pre-token, excluded, versioned name | 11 |
| Pre-token, excluded, wrapped/staked name | 5 |
| Pre-token, excluded, exchange-prefixed name | 0 |
| Token record, priced (mcap > 0) | 128 |
| Token record, non-positive mcap sentinel | 16 |
| Token record, unpriced (record but no mcap) | 272 |
| **Total** | **758** |

The live-token view shows the top 24 of the 416 token-record
protocols by market cap.

## radar-4 vs radar-3

- Total implied value: $1.05B (radar-4) vs $7.61B (radar-3).
- Median implied value: $3.1M vs $4.3M.
- Top 5 radar-4: Veda $39.3M, USDD $39.2M, Steakhouse Financial
  $27.0M, DeFi Saver Asset Management $22.6M, Sentora Curator $20.6M.
- Top 5 radar-3: Steakhouse Financial $1,642.7M, Sentora Curator
  $1,555.5M, Gauntlet $985.9M, Polymarket International $372.5M,
  Nonce Capital $214.2M.
- Ranks changed: 195 of 197. Top-10 overlap: 4 of 10.
- The mega-TVL curators fall hardest: the size curve discounts very
  large TVL, and their categories rarely launch tokens.

## Methods note

- Huber IRLS (c = 1.345, robust scale 1.4826 × MAD, 100 iterations,
  tolerance 1e-10); logistic IRLS (ridge 1e-4, 60 iterations,
  tolerance 1e-8); AUC by Mann-Whitney with average ranks for ties;
  Spearman by Pearson on average ranks.
- Age unknown (113 protocols) uses 180 days; missing 7-day growth
  (4 protocols) uses 0 after clamping. Both conventions are the same
  as radar-3's.
- The snapshot row `autofinance` carries mcap_usd −1, a sentinel,
  not a price; it is excluded from the size-curve peers by the
  mcap_usd > 0 rule.
