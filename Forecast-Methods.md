# Forecast Methods

> Product/release state: [Home](Home#release-status).

The default `research-product-v1` uses **two mathematical operators**,
not an LLM, fitted machine-learning system, or vote among many old methods.

| Operator | Question it answers | Output |
|---|---|---|
| `us-relative-momentum-v1` | Has the stock risen or fallen relative to SPY over a skipped-month momentum window? | Explainable six-month Buy / Hold / Avoid research suggestion |
| `us-price-fhs-v1` | What price-return distribution follows if recent drift and filtered return shocks continue under fixed assumptions? | Conditional Lower / Median / Upper projections at 6m, 12m, 3y and 5y |

Published research motivates these choices. It does not prove this adapted
single-stock policy is profitable or its projections accurate. There is no
overall score or calibrated confidence percentage. The probability-first
display uses a separate report of model outcome frequencies; it is not
validated real-world probability and does not populate the original
prediction's probability/confidence fields.

## The six-month momentum suggestion

Let `T` be the target market session. Stock and SPY use exactly the same
endpoints:

```text
stock_momentum = log(stock_close[T-21] / stock_close[T-252])
SPY_momentum   = log(SPY_close[T-21] / SPY_close[T-252])
relative_momentum = stock_momentum - SPY_momentum
```

This omits the most recent approximately one month. Positive direction
requires both stock and relative momentum to be positive. Negative
direction requires both to be negative; other combinations are mixed.
Relative momentum is a difference in log returns, not a probability.

Negative direction gives **Avoid**. Positive direction can give **Buy**
only when all of these hold:

- source identity, dates and required inputs are valid;
- annualized volatility is no more than twice SPY's;
- trailing 252-session drawdown is no worse than 50%;
- compatible 20-session average dollar turnover is at least $5 million;
- the immutable target-date close is at least $10.

Otherwise the suggestion is **Hold**, with the exact restrictions. If
momentum cannot be established, it is **unavailable**, not a made-up Hold.
Missing risk or liquidity blocks Buy without erasing a valid negative
signal. A failed advisory projection does not determine the suggestion.

The horizon is the following **126 observed market sessions**, approximately
six months. A research suggestion never places an order. Holdings may use
read-only "review for sale/trim" wording without changing the ledger.

### Separately versioned liquidity eligibility

`research-product-v2` and `us-relative-momentum-v2` introduce a narrower
liquidity-evidence contract, not a new price-forecast algorithm or an
investment approval. V1 remains the default and retains its exact historical
configuration, reasons and successful or withheld outputs.

The metric is the 20-session mean of **closing price times share volume**:
an activity proxy, not actual transaction-dollar turnover or the Amihud
illiquidity measure. The v2 gate requires exact close-and-volume agreement
between same-batch `none` and `splits` observations over the required sessions.
A separate NVDA known-split control checks that adjustment modes were actually
applied. This bounded control is not universal certification of provider
volume semantics. Missing, incompatible or unrepresentable evidence withholds
BUY; a measured zero remains zero, not missing liquidity.

The purpose-qualified liquidity assets never become forecast prices, current
market state or paper marks. Momentum, volatility, drawdown and FHS still use
split-adjusted stock/SPY histories. The frozen FHS input and seed policy are
explicitly v1; the forecast is calculated once before composing the v2
eligibility result. All other gates, including Under-$10 allocation limits,
remain in force. Correct source evidence can still produce no BUYs.

Selecting a new version does not rewrite old predictions, retarget old studies
or activate paper. See the [versioned source and method reference](https://github.com/vasilyevstan/stanstock/blob/main/docs/price-research.md).

## Probabilities of outcome ranges

The primary display counts the same 8,192 deterministic terminal paths in
three disjoint ranges: **Loss** (`R < 0`), **Flat to +20%**
(`0 <= R <= 0.20`), and **Above +20%** (`R > 0.20`). Zero and the +20%
boundary belong to the middle range. `R` is cumulative split-adjusted price
return over the selected horizon, excluding dividends.

These are **model-estimated probabilities: shares of model simulations, not
validated real-world odds**. They are not inferred from three quantiles.
Classification uses terminal log returns and fixed `log1p` thresholds.
All paths stay in the denominator; a nonfinite path withholds the affected
summary instead of silently dropping it.

Detail shows the nested event `R < -0.20`: finishing more than 20% down.
This is not an intra-period drawdown probability or another category to add
to the three exhaustive shares. Same-shock zero-drift counts expose
dependence on the estimated historical drift, particularly at 3y and 5y.
Fixed absolute return bands are not directly comparable across horizons as
annual returns.

Exact counts are immutable. Whole-percent labels use largest-remainder
rounding; very small nonzero/near-all outcomes can use `<1%` or `>99%`.
Plain integer labels total 100%, while symbolic bounds are not an exact
arithmetic total. Zero/all simulated outcomes are not real-world guarantees.

One separate report is derived internally from a verified immutable source
run, with input, seed, listing, horizon, and projection identity bound to that
run. It has its own actual publication time; a later reconstruction cannot
appear in an earlier as-of view or inherit the prediction's on-time status.
No forecast, suggestion, allocation rule, or historical prediction is
rewritten to add the report. Missing summary evidence leaves an independently
valid median and detailed range available.

## Reading the detailed price range

The three numbers are **quantiles of cumulative price returns**, not three
probabilities:

| Label | Quantile |
|---|---|
| Lower | 20th percentile |
| Median | 50th percentile |
| Upper | 80th percentile |

An illustrative **Lower -10% / Median +5% / Upper +25%** describes one
conditional distribution. The Lower-to-Upper interval has **60% model
mass**, not 80%, and not demonstrated 60% real-world coverage. The median
is not the mean. Neither bound is a worst-case loss, future maximum
drawdown, stop price or guarantee.

All four horizons use cumulative, split-adjusted **price returns excluding
dividends**. Corresponding prices use the target-date reference close.
Annualized displays, if present, must be labelled separately.

## Filtered historical simulation

Each stock and SPY require **757 consecutive common exchange-session
closes**, ending exactly at the target. This gives 756 daily log returns,
about three years. Missing sessions and invalid prices are not interpolated.
Volumes are optional for projections but required for Buy liquidity. The
v1 Twelve Data source proves split-adjusted prices but not
compatible split-adjusted volume. StanStock does not infer that compatibility:
the direction and projections can calculate while turnover remains
unavailable and a positive direction stays Hold.

The separate v2 eligibility lane above does not change this frozen v1 source
contract or make compatible volume a forecast input.

For daily log returns `r`, use their arithmetic mean `mu` and population
variance `v`. Start `q[1] = v`:

```text
z[t] = (r[t] - mu) / sqrt(q[t])
q[t+1] = 0.01*v + 0.94*q[t] + 0.05*(r[t] - mu)^2
```

Discard 252 standardized returns, then center and rescale the remaining
504 residuals to zero mean and unit second moment.

Generate **8,192 paths**, sampling those residuals independently and
uniformly with replacement:

```text
epsilon[h] = sqrt(q[h]) * sampled_residual[h]
future_log_return[h] = mu + epsilon[h]
q[h+1] = 0.01*v + 0.94*q[h] + 0.05*epsilon[h]^2
price_return[H] = exp(sum(future_log_return[1:H])) - 1
```

The initial forward variance is the last historical filtered variance.
Horizon lengths are 126, 252, 756 and 1,260 sessions. Quantiles use NumPy's
linear convention.

The coefficients and history window are fixed, versioned assumptions, not
parameters fitted to the final holdout. PCG64 is seeded from method version,
configuration hash, permanent listing UUID and target date. Repeated
calculations with the same inputs reproduce the same paths; adding paths
does not add independent financial evidence.

Invalid variance or residual scale is withheld with a reason, never
replaced by an artificial floor or random jitter. An invalid or
unrepresentable horizon triplet is withheld as a whole, not clipped.

## The important long-horizon assumption

The projection extrapolates the stock's **trailing three-year mean log
return**. Long horizons amplify estimation error, regime change, corporate
events and survivorship bias. Parameter uncertainty is not integrated into the
active forecast.
These are conditional projections, not fundamental fair values or reliable
expected-return estimates.

A **zero-log-drift sensitivity** subtracts `H * mu` from terminal log
returns while retaining the same shocks. It shows dependence on the drift
assumption; it is not another calibrated forecast or a guaranteed flat
median.

Momentum and projected median can disagree because they measure different
quantities. The application should explain that disagreement rather than
blend it into an artificial consensus.

## Research-only studies

Two released, unwired studies explore alternatives without changing the active
methods or the running application:

| Study | What it demonstrates | What it does not establish |
|---|---|---|
| Drift sensitivity | Historical and zero-log-drift controls versus plug-in half-drift and one persistent per-path drift-uncertainty draw | An optimal shrinkage weight, calibrated uncertainty or better forecasts |
| Candidate policy | Separate continuation, positive-trend pullback and deep-reversal assessments, plus independent deterioration review on six fixed synthetic histories | Profitable stock selection, a pooled ranking or live five-stock buy/sell lists |

The drift study uses fixed illustrative assumptions `m = mu / 2` and
`u2 = v / (2 * 756)`. Shrinkage moderates negative as well as positive drift;
it is not automatically a safer or more accurate prediction. No fading or
regime model is implemented. Historical-drift and zero-drift displays are
sensitivities, not uncertainty bounds.

The candidate study retains independent source, liquidity and risk gates.
Its frozen momentum recommendation is a labelled comparison, not an entry
veto that would exclude the negative-trend hypothesis. Missing liquidity or
failure to qualify for entry is not a sell signal. Separate hypothetical
cash-versus-hold payoff examples include foregone upside; they are not observed
outcomes of the pattern cases or a performance score.

Neither synthetic correctness nor agreement among reviewers supplies market
confirmation. Compatible live-volume provenance, adequate independent
confirmation and a complete outcome protocol remain unresolved prerequisites.
New tickers, overlapping observations or renamed holdouts do not make exposed
outcomes untouched. Any real-data study, publication, combined selector, UI or
activation remains separately gated; no experimental investment list is
enabled by these studies.

See the repository's [drift study](https://github.com/vasilyevstan/stanstock/blob/main/docs/price-research.md#synthetic-drift-and-parameter-uncertainty-research)
and [candidate-policy reference](https://github.com/vasilyevstan/stanstock/blob/main/docs/price-research.md#synthetic-candidate-policy-research)
for their exact scope.

## What establishes predictive evidence

The retrospective protocol is frozen before inspecting real candidate
outcomes:

- exchange-session anchor grid starts at 2019-09-03, spaced by horizon, with
  756 prior returns for every eligible anchor;
- development outcomes finish before 2024;
- validation anchors and complete outcomes both lie within 2024;
- final-holdout anchors begin in 2025 and outcomes finish by 2026-09-11;
- incomplete histories, immature outcomes and partition-crossing intervals
  are identified rather than borrowed from another partition.

Comparators are zero-log-drift and historical-log-drift Gaussian models
with constant variance `H * v` on the same paired scope and support. Reports
compare **mean absolute error of the median forecast**, quantile losses,
interval width/inclusion and central-60% interval score. MAE, pinball loss and
interval score are lower-is-better; width and inclusion are descriptive, not
standalone quality rankings.
Average within target cohorts before comparing across cohorts; many stocks
at one target do not become many independent time observations.

The report must show failed baseline comparisons and empty or insufficient
long-horizon partitions. Calculable projections remain visible, with
unestablished skill or worse-than-baseline results disclosed. Simulated
path count never establishes empirical gain odds or calibrated probability.

The performance page also shows historical-anchor **numerical sensitivity**:
available quantile comparisons, those exceeding the frozen tolerance when
paths increase from 8,192 to 16,384, and comparisons that could not be
assessed. The tolerance is the larger of one percentage point of return or
2% of the production interval width. Zero available comparisons is not a
pass. A reproducible numerical warning is retained, not tuned away, and does
not establish market accuracy or add independent market observations.

Forward momentum evaluation requires exact stock and SPY endpoints. Buy
succeeds only when the stock rises and exceeds SPY; Avoid only when it
falls and underperforms SPY. Hold and unavailable suggestions have no
success label. Advisory projections have no recommendation-success label.

Current-universe/current-vintage reconstruction is not historically
observed skill. A research-grade provider source may support that replay, but
source-run revision, replay execution revision, report generation, and actual
registration availability remain separate. Immutable observed predictions
accumulate separate forward evidence, with each issuance proving its own
deadline.

### October 2026 retained-data checkpoint

An unchanged, read-only diagnostic used the retained 105-listing source.
Its final-holdout support was only **three six-month target cohorts and one
twelve-month cohort**, not hundreds of independent market trials. No eligible
three- or five-year empirical anchors were available. FHS was worse than the
zero-log-drift Gaussian on both median-forecast MAE and interval score at the
two supported horizons.

This is current-universe/current-vintage reconstruction, not observed skill or
a pristine untouched holdout. Positive, negative and mixed direction groups
all occur in each six-month cohort; pooled direction totals do not establish
their cohort placement. Direction-correct negatives and successful AVOIDs
have different definitions. No tuning, method promotion, activation or report
registration followed; the private diagnostic was not silently published to
the performance page.

### November 2026 whole-history checkpoint

A separate exploratory `research_reconstruction` examined the retained
history through 2026-11-02. It used a survivorship-biased, 2026-selected
universe and current-vintage split-adjusted price returns excluding dividends.
The 42 six-month anchors provide seven outcome-disjoint windows per offset;
their independence is not established.

Neither primary six-month drift comparison established superiority.
Momentum evidence was inconclusive, and observed interval inclusion did not
establish calibration. Three-year support was one outcome-disjoint window;
five-year support was absent. No method, gate, study activation or live
forecast changed. See the [November checkpoint and candidate next steps](https://github.com/vasilyevstan/stanstock/blob/main/docs/price-research.md#november-2026-whole-history-walk-forward-checkpoint)
for the contrasts, conditional power estimates and limitations.

## Forward checkpoint and paper policy

The checkpoint does not retune momentum, historical drift, thresholds or
allocation from a short, immature observation period. Calculation correctness
is separate from accuracy, calibration and profitable investment performance.

### Declaration-gated forward scorecard

`forward-forecast-scorecard-v1` requires an explicit, immutable, owner-scoped
protocol declaration before any matured loss is read; releasing or installing
the code does not make that declaration. A declaration made after a
forecast's issuance but before its maturity is labelled as such; it is not
pre-issuance preregistration. Outcomes already mature when declared cannot
become forward evidence.

The scorecard verifies the complete authorized source history and selects the
earliest reportable observation before considering outcome status. Methods,
configurations, providers, source grades, decision/advisory roles and horizons
remain separate. BUY and AVOID success are reported separately; HOLD has no
success metric. All-null advisory forecasts are non-evaluable, not pending
forecasts or zero-return outcomes.

Losses are averaged within target cohorts and then equally across cohorts.
Native and paired zero-log-drift comparisons have their own support. One
non-overlapping selection governs effective cohort counts, listing floors and
calendar span; many overlapping daily rows do not create independent trials.
Metrics remain withheld below the declared support floors. With no mature
outcomes they are null and the conclusion is **unmatured; skill not established**.
No probability calibration, alpha or profitability is inferred.

The v2 eligibility path has a separate `forward-forecast-scorecard-v2`
declaration. It must precede new v2 acquisition and issuance; its first
eligible target close is strictly after the actual declaration. It neither
resets nor backdates v1, and its observations keep their own method,
configuration, provider and evidence-role identity.

The performance page still physically verifies every selected historical run,
but builds full cards and simulation-frequency disclosure only for the current run.
Proofs are not cached across requests. Corrupt historical evidence withholds
complete reporting rather than silently shrinking its scope.

### Versioned simulation accounting

New simulation workflows explicitly select `simulation-accounting-v2`.
An absent accounting marker preserves v1, including its exact historical
results; an unknown version rejects. Existing runs are never rewritten.

V2 pairs portfolio and benchmark returns only when both adjacent session
endpoints match. Benchmark gaps cannot turn a multi-session return into a
one-session comparison. Boundary gaps withhold full-period comparisons; an
interior gap can leave endpoint totals available while withholding benchmark
path drawdown. Portfolio drawdown includes pre-trade capital, so inception
costs count as a loss. Legacy detail pages disclose the two old limitations.

Both v2 loading and detail rendering recheck registered result/input checksums
and their bound definition/snapshot identities. Invalid evidence withholds
financial output. V2 detail-page execution labels come from the frozen
configuration, not a later mutable parent edit.

### Separate notional paper policy v1

`current-method-paper-6m-v1` uses a hypothetical USD 100,000: 70% SPY and a
30% stock sleeve equally divided among all qualifying current six-month BUYs.
The weights are fixed policy assumptions, not empirically optimal allocations.
Native risk, compatible-volume and Under-$10 restrictions remain mandatory.
A valid empty BUY set leaves the sleeve in cash; missing evidence withholds
the plan instead of masquerading as an empty set.

Activation is explicit and one-shot per owner/version, after protocol
declaration. The first hypothetical execution is the XNYS close strictly
after activation's New York calendar date. Quantities stay fixed for 126
sessions, with 10 bps transaction cost plus 5 bps slippage. There are no
contributions, rebalancing, invented terminal liquidation, dividends or cash
yield. The descriptive SPY-only comparison uses the same notional, calendar,
inception and cost/price-return basis.

Preview writes nothing. Activation, execution and measurements are append-only
research assets, not personal holdings, deposits, purchases or orders.
**Capture is manual, not scheduled by price refresh:** each session must be
captured after its close and before the next open. A missed window cannot be
backfilled into an observed complete path. Do not consume the one-shot
activation without an actual capture arrangement.

Run these tools from a clean reviewed Git checkout and the approved owner
environment; an image without `.git` cannot establish their required execution
revision. See [the command procedure](https://github.com/vasilyevstan/stanstock/blob/main/docs/operations.md#forward-scorecard-and-paper-research).
They neither change personal portfolios nor activate the separate drift study.

### Paper v2: terminal evidence and complete-path risk

`current-method-paper-6m-v2` is a separate paper policy, not the liquidity
product v2. It remains bound to the original source-v1 decision contract.
The USD 100,000 research notional, 70/30 weights, fixed quantities,
126-session holding period and stated costs remain assumptions, not optimized
allocations. Future adoption of current research v2 does not silently change
that source identity.

Timely entry and terminal captures, the exact calendar and adequate
share-basis/source evidence can support terminal returns even when an
intermediate capture was missed. Drawdown, volatility and Sharpe still require
the complete prospective path; no missing path is invented or backfilled as
observed. Corrupt present evidence is an integrity error, not an absent
capture. An interim mark is never labelled a matured terminal result.

Attribution separates the whole policy, the stock-and-cash sleeve and the
same-dollar SPY comparison, including entry costs and fixed execution
rounding. The account-minus-full-SPY result reconciles to the sleeve minus
its 30% share of full-SPY value. An empty sleeve measures cash exposure, not
stock-selection skill.

The optional native refresh capture is separately namespaced and **off by
default**. Neither releasing the code nor opting into capture activates a
policy. Paper activation, an actual capture arrangement, and the separate
prospective FHS study remain distinct operator decisions.

## Under-$10 research and old methods

A qualified monitored Under-$10 stock can receive momentum research and
all four price-only projections. It remains a **speculative watch with
0% new allocation**, not a Buy promotion or portfolio approval. Price-only
projections do not satisfy the separate dilution, solvency, corporate-action
or investment-activation requirements. Nominally low price is not alpha.

SEC facts are not required by these price-only operators. Old short scoring,
empirical ranges and SEC-backed long methods remain available as
[archived methods](Archived-Forecast-Methods), with their original immutable
records and limitations. They are not silently substituted into new cards.

## Research grounding

- Jegadeesh and Titman (1993), momentum portfolios:
  [DOI](https://doi.org/10.1111/j.1540-6261.1993.tb04702.x).
- Carhart (1997), momentum-factor context:
  [DOI](https://doi.org/10.1111/j.1540-6261.1997.tb03808.x).
- Bollerslev (1986), conditional-variance structure:
  [DOI](https://doi.org/10.1016/0304-4076(86)90063-1).
- Barone-Adesi, Giannopoulos and Vosper (1999), *VaR without correlations
  for portfolios of derivative securities*, Journal of Futures Markets
  19(5), 583-602: filtered-residual simulation motivation.
- J.P. Morgan/Reuters (1996), *RiskMetrics - Technical Document*, fourth
  edition: daily exponential-volatility reference.

StanStock adapts these ideas; it does not reproduce the papers' portfolio
construction, fitted parameters, total returns or trading costs. Exact
formulas, rounding and nonclaims are documented in the repository's
[price-research reference](https://github.com/vasilyevstan/stanstock/blob/f5f3a32f60c66a073bada9778d95c942e65865da/docs/price-research.md).
