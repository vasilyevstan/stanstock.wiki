# Archived Forecast Methods

> Product/release state: [Home](Home#release-status). This page intentionally
> preserves historical definitions rather than rewriting them as the new
> product.

This is the historical reference for the score-led product documented at
source revision `0b98e9a`. "Default" and "scheduled" below describe that
release, not the replacement price-research product. Existing prediction
rows keep these original methods and meanings.

For the replacement's two operators, see [Forecast Methods](Forecast-Methods).

StanStock uses several deterministic methods because different horizons need
different evidence. It never asks an LLM or fitted machine-learning model to
produce a score, scenario, risk class, or recommendation.

Literature motivates broad concepts. The exact lookbacks, maps, weights,
buckets, caps, shifts, fade/reversion schedules, thresholds, support floors,
and recommendation/publication gates are versioned StanStock policy choices.

## Released method map

| Method/configuration | Role | Status |
|---|---|---|
| `default-v1` | Frozen legacy medium-weighted, multi-horizon decision policy | Generic/demo default; historical evidence is never relabeled as canonical advisory evidence |
| `us-price-baseline-v1` | Frozen earlier price-only short decision method | Frozen predecessor; historical identity remains readable; not scheduled/default |
| `us-price-baseline-v2` | Short decision score and recommendation | Scheduled/live default |
| `us-price-baseline-v3` | Stricter explicit short decision method | Explicit research-only; not scheduled/default |
| `us-price-medium-v1` | Separate 6m and 12m price-only advisory ranges | Scheduled/default medium method |
| `us-price-medium-v2` | Stricter empirical-CDF and prequential validation experiment | Released, explicit research-only |
| `us-sec-long-v1` | Frozen earlier SEC-backed 3y and 5y advisory method | Frozen predecessor; historical identity remains readable; not scheduled/default |
| `us-sec-long-v2` | Separate 3y and 5y SEC-backed advisory scenarios | Default long method when SEC is enabled |
| `us-sec-long-v3` | Prospective evidence-selection variant with frozen v2 arithmetic | Explicit research; not approved for activation |
| `us-sec-long-v4` | Entity-growth, dilution, and one coherent five-year path | Released, explicit research-only and unactivated |

The stock page exposes these identities rather than pretending that all
historical rows share one method.

Scheduled US runs select exactly `us-price-baseline-v2`,
`us-price-medium-v1`, and, when SEC is enabled, `us-sec-long-v2`. They do not
activate short v1/v3, medium v2, or long v1/v3/v4.

## Common scoring structure

Each available raw factor is transformed independently to a bounded 0-100
score. Available factor scores are averaged into components; versioned weights
combine available component scores, and missingness/freshness penalties are
applied. Missing inputs reduce coverage and confidence rather than becoming
zero.

For explicit short V3, the basic maps are:

```text
H(x; low, high) = 100 * min(1, max(0, (x - low) / (high - low)))
L(x; low, high) = 100 - H(x; low, high)
```

V3 has:

- eight momentum/technical factors;
- five risk/liquidity factors; and
- three market-relative factors.

Its RSI is Cutler/SMA RSI over the latest 14 close changes, not Wilder
smoothing:

```text
G = mean(max(change, 0))
D = mean(max(-change, 0))

RSI = 50                         when G = D = 0
RSI = 100                        when D = 0 < G
RSI = 0                          when G = 0 < D
RSI = 100 - 100 / (1 + G / D)   otherwise
```

The V3 RSI score is `H(RSI; 30, 70)`. MACD is normalized by the latest
positive close. Liquidity is the 20-session mean of `close * volume`, not raw
share count. A compatible split transformation (`price * k`,
`volume / k`) therefore leaves normalized signals and the recommendation
unchanged.

The current price-baseline short weights are 50% momentum/technical, 30%
risk/liquidity, and 20% market/sector. Current baseline BUY requires:

- score at least 72;
- complete risk no greater than 55;
- confidence at least 45;
- 20-session dollar turnover at least $5 million;
- a complete short scenario; and
- bear downside no worse than -8%.

AVOID remains independently available for sufficiently weak score, high risk,
or very low confidence. Missing risk blocks BUY but does not force HOLD.

V3 composite risk uses one exact common 252-close asset/SPY window:

```text
P_vol  = H(annualized volatility; 0.12, 0.65)
P_down = H(downside volatility; 0.08, 0.50)
P_draw = H(abs(min(max drawdown, 0)); 0.05, 0.60)
P_beta = H(abs(beta); 0, 2)
risk   = (P_vol + P_down + P_draw + P_beta) / 4
```

Beta is risk exposure, not quality or alpha, and is not a score factor.

## Short horizon: 1-10 trading days

The short method emphasizes price trend, momentum, volume, volatility,
liquidity, and market-relative behavior. It produces empirical/rule-based
bear, base, and bull cases plus deterministic recommendation gates.

`us-price-baseline-v2` is the scheduled/default short method.
`us-price-baseline-v3` is an explicit research method with stricter source
selection and common-window risk rules. Neither nominal share price nor a
price band raises conviction.

`manage.py analyze` remains research-only for both versions. V3 has a narrowly
gated exceptional observed service path, but it must independently satisfy
the production identity, clean-revision, source-cutoff, and next-session
deadline checks; it is not default activation.

Short evidence is the only recommendation source for current price-baseline
configurations. Canonical medium and long scenarios are advisory and cannot
change BUY/HOLD/AVOID, opportunity ranking or highlighting, allocation,
simulation signals, or decision hit rates.

## Medium horizon: 6 months and 12 months

The medium engine builds one immutable panel for the run. It uses fixed-epoch,
non-overlapping 126- and 252-session cohorts and permits a forward label only
when the complete outcome ends on or before the forecast cutoff.

Matching dimensions are intentionally bounded:

- SPY-relative 12-month momentum;
- drawdown from the 52-week high;
- trailing volatility; and
- SPY trend/volatility regime.

The fallback order drops dimensions deterministically until an eligible
matched set exists, ending at the unconditional distribution. Each origin
cohort has equal total weight so a period with many current-universe stocks
cannot dominate solely by row count.

For default medium V1, with `K` effective matched cohorts and prior strength
4, each matched quantile is blended with its corresponding unconditional
quantile:

```text
w = K / (K + 4)
q_v1 = w * q_matched + (1 - w) * q_unconditional
```

Medium V2 instead forms one mixture distribution. With `K` matched origin
cohorts:

```text
w = K / (K + 4)
F(x) = w * F_matched(x) + (1 - w) * F_unconditional(x)
```

Bear/base/bull are the first-support p20/p50/p80 values from this one mixture.
Strict positive-return probability is:

```text
P(return > 0) = 1 - F(0)
```

Zero is non-positive. The bear-to-bull band is a nominal central 60% analog
range, not a calibrated prediction, credible, or confidence interval.

V1 publishes probability only after its configured support/diversity,
base-case MAE, and absolute Brier gates pass. V2 uses matured-only, prior-only
prequential evidence and requires strictly positive raw Brier skill versus the
prior-only unconditional reference:

```text
Brier skill = 1 - BS_model / BS_reference
```

V2 also reports descriptive p20-p80 inclusion, strict miss rates, mean width,
and the alpha-0.40 interval score:

```text
(upper - lower)
+ 5 * (lower - actual)   when actual < lower
+ 5 * (actual - upper)   when actual > upper
```

These panels use the current configured universe and are survivorship-biased
research reconstructions. Positive Brier skill is not calibrated probability,
statistical significance, profitability, alpha, or observed live skill.

## Default long horizon: 3 years and 5 years

The default `us-sec-long-v2` method combines point-in-time SEC facts, compatible
per-share history, sustainable-growth inputs, same-family SIC peers, and
bounded multiple reversion. FCF/share has priority. EPS/share is eligible only
when FCF evidence is genuinely unavailable; negative or incomplete FCF cannot
select a more favorable fallback.

For scenario `s`, its released arithmetic is:

```text
h_s = clamp(historical per-share growth + growth delta_s, -20%, 25%)
r_s = clamp(reinvestment rate * reinvestment multiplier_s, 0%, 125%)
p_s = clamp(peer per-share growth + growth delta_s, -15%, 25%)

g_s = clamp(
    0.45 * h_s
  + 0.30 * clamp(ROIC * r_s, -10%, 25%)
  + 0.25 * p_s,
  -15%, 25%
)

growth_s[t] = fade[t] * g_s + (1 - fade[t]) * 2.5%

destination multiple_s =
    clamp(peer multiple * peer-multiple multiplier_s, family min, family max)

terminal multiple_s = clamp(
    exp(
        (1 - reversion) * ln(bounded current multiple)
        + reversion * ln(destination multiple_s)
    ),
    family min,
    family max
)

cumulative price return_s =
    product(1 + growth_s[t])
    * terminal multiple_s / actual current multiple
    - 1
```

Bear/base/bull use growth deltas `-4%/0/+3%`, reinvestment multipliers
`0.75/1/1.15`, and peer-multiple multipliers `0.80/1/1.15`. The 3y path uses
fades `[0.70, 0.40, 0.15]` and 45% multiple reversion. The 5y path uses fades
`[0.80, 0.60, 0.40, 0.20, 0]` and 70% multiple reversion. These are separate
frozen paths: their cumulative results are distinct forecasts, not slices of
one shared path. FCF multiples use family bounds `3x-60x`; EPS multiples use
`5x-50x`. A raw current multiple below its family floor is withheld rather
than raised, and the actual current multiple remains the return denominator.
Annualized figures are derived only for display.

Required inputs include compatible annual and TTM metric/share evidence,
diluted-EPS reconciliation, a bounded GAAP accrual tax proxy, compatible
invested-capital observations, and a peer floor. Unsupported financial
industries, inconsistent share bases, stale facts, weak peer sets, or
incompatible price evidence produce `Insufficient evidence`. Positive-return
probability is unavailable.

## Experimental long V4: one coherent path

`us-sec-long-v4` is a separate, unactivated research method. It estimates
reported-GAAP entity growth, estimates dilution separately, and translates
entity growth to per-share growth exactly once.

V4 keeps two roles from the same checksummed, exact target-date Parquet row:

```text
valuation_value = Decimal(str(close))
ledger_value = canonical_long_v4_price(valuation_value)
```

`valuation_value` is the unrounded physical close used for current-multiple
eligibility, scenario arithmetic, evidence replay, and the realized-return
denominator. `ledger_value` is the six-decimal value stored in
`StockAnalysis.current_price` and `Prediction.price_at_prediction`; it must
not replace the physical value in V4 arithmetic. Outcome evaluation
authenticates an exact target-date close equal to `valuation_value`, computes
`terminal_close / valuation_value - 1`, and quantizes once to four decimals
with `ROUND_HALF_EVEN`. These are daily-close roles and do not imply intraday
precision.

For annual entity metrics `M_i` and matching diluted shares `S_i`:

```text
G_target = median(clamp(M_i / M_(i-1) - 1, -0.20, 0.25))
D_base   = clamp(max(0, median(S_i / S_(i-1) - 1)), 0, 0.15)
G_peer   = clamp(median(admitted peer G_target), -0.15, 0.25)
```

For scenario `s`:

```text
T_s = clamp(G_target + growth_delta_s, -0.20, 0.25)
P_s = clamp(G_peer   + growth_delta_s, -0.15, 0.25)
E_s = clamp(0.5 * T_s + 0.5 * P_s, -0.15, 0.25)
D_s = clamp(D_base * dilution_multiplier_s, 0, 0.15)

entity growth_s[t] = fade[t] * E_s + (1 - fade[t]) * 2.5%
per-share growth_s[t] = (1 + entity growth_s[t]) / (1 + D_s) - 1

destination multiple_s =
    clamp(peer multiple * peer-multiple multiplier_s, family min, family max)

terminal multiple_s[t] =
    exp(
        (1 - reversion[t]) * ln(bounded current multiple)
        + reversion[t] * ln(destination multiple_s)
    )

cumulative price return_s[T] =
    product(t=1..T, 1 + per-share growth_s[t])
    * terminal multiple_s[T] / actual current multiple
    - 1
```

Bear/base/bull use growth deltas `-4%/0/+3%`, dilution multipliers
`1.25/1/0.75`, and peer-multiple multipliers `0.80/1/1.15`. One five-year
entity path fades by `[0.80, 0.60, 0.40, 0.20, 0]` toward 2.5%; multiple
reversion progresses by `[0.14, 0.28, 0.42, 0.56, 0.70]`. The 3y and 5y
views are exact years 3 and 5 of that same path. Among the released long
methods, V4 alone uses this one coherent five-year path.

V4 free cash flow is `operating cash flow - abs(capex)`. Net income can be used
only when admitted raw FCF evidence is genuinely absent. The method makes no
NOPAT, ROIC, reinvestment, R&D-capitalization, causal growth, or project-IRR
claim. Confidence and positive-return probability remain unavailable.

## Evaluation

Canonical maturities are 10, 126, 252, 756, and 1260 observed sessions.
Decision and advisory outcomes stay separate:

- decision: BUY/AVOID/HOLD success under the frozen decision contract;
- advisory: sign match, range/envelope inclusion, signed base error, and
  benchmark return with `success=NULL`.

Reportable advisory metrics require observed, on-time, provider-backed
evidence, exact method/config/provider/horizon/revision cohorts, non-overlapping
target dates, listing breadth, and calendar span. Research reconstructions
remain visible but excluded from observed headline claims.

See the repository
[methodology](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/methodology.md)
and
[forecast roadmap](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/forecast-roadmap.md)
for frozen configuration details and additional nonclaims.
