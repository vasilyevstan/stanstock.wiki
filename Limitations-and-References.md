# Limitations and References

> Product/release state: [Home](Home#release-status).

## Non-negotiable limitations

### Not advice, validated odds, or demonstrated skill

StanStock is a transparent research and recordkeeping tool. BUY/HOLD/AVOID,
quantiles, outcomes, retrospective reports, portfolios, backtests, and
simulations are not broker instructions, guarantees, or proof of
profitability.

The active methods provide no calibrated confidence or validated real-world
odds. Model-estimated probabilities are shares of fixed-model simulations,
not a calibration result. Their original prediction probability/confidence
fields remain null; unavailable never means zero.

The three outcome buckets describe terminal cumulative price returns, not
interim drawdowns or annual gains. A zero/all-path result is not evidence
that a real-world event is impossible/certain. Simulated paths do not add
independent market observations. A later-derived summary does not become an
on-time historical probability forecast merely because its source prediction
was issued on time.

Lower/Median/Upper are model p20/p50/p80. Their span is central 60% simulated
model mass, not demonstrated market coverage, a worst-case bound, or a fair
value.

### Conditional historical extrapolation

The FHS projection continues the trailing three-year mean log return and
resamples filtered historical shocks under fixed variance parameters. It does
not fit regime change, parameter uncertainty, corporate events, trading
costs, dividends, or fundamental value.

Long horizons amplify drift-estimation error and survivorship effects. The
same-shock zero-drift sensitivity reveals one assumption dependency but does
not solve those limitations.

Momentum and projected median may disagree. They answer different questions;
neither votes the other away.

### Data requirements

- Exactly 757 consecutive common stock/SPY closes must end at target `T`.
- Returns are split-adjusted price returns excluding dividends.
- Missing, duplicate, invalid, future, ambiguous, or incompatible evidence is
  withheld—not interpolated or coerced.
- Current provider documentation for split-adjusted prices does not prove
  compatible volume adjustment.
- Without compatible volume, turnover is unavailable and BUY is blocked even
  when direction and projections calculate.
- SPY is one separate benchmark, not a recommendation candidate.

### Provider and coverage

- The default remains offline `synthetic_demo`.
- Live equity prices are a conditional private US-only Twelve Data workflow
  over the 100-name core plus at most 20 owner-saved candidates.
- Provider rights and behavior can change; capability is not entitlement.
- European live equity prices remain unsupported.
- Stooq remains `NO_GO`; access controls are never bypassed.
- SEC, filings.xbrl.org, and ECB have separate capability boundaries. SEC is
  not a prerequisite for active price research.
- StanStock cannot observe quota consumed by another application.

### Under $10

A qualified Under-$10 listing may receive the full price-research output, but
it always remains a speculative watch with 0% new allocation. It cannot
receive BUY promotion, an opportunity highlight, or a new basket allocation.

Nominal price is not alpha or cheapness. Price-only output does not prove
solvency, dilution safety, corporate-action status, or investment suitability.

### Retrospective evidence

The frozen replay is a current-universe/current-vintage retrospective, not
historically observed forecasting:

- fixed epoch 2019-09-03;
- 756 prior returns;
- horizon-spaced anchors;
- development outcomes before 2024;
- anchor and outcome within 2024 for validation;
- holdout anchors from 2025 with complete outcomes through 2026-09-11;
- crossing intervals purged; and
- no holdout tuning.

FHS is compared with zero-drift and historical-drift Gaussian baselines on the
same paired support. Empty long partitions and worse-than-baseline results
stay visible.

MAE is the **mean absolute error of the median forecast**. MAE, pinball loss,
and interval score are lower-is-better. Width and inclusion are descriptive;
neither alone ranks forecast quality.

Realized recorded returns supply losses. A larger simulation count does not
create market evidence. The 16,384-path pass is only a numerical diagnostic.

A research-grade provider source may support this replay while source
revision, execution revision, report generation, and registration availability
remain separate facts.

### Observed outcomes

Retrospective replay cannot create observed predictions. A reportable observed
issuance separately needs provider-backed cutoff-safe evidence, a clean exact
revision, and proof before its next-market-session-open deadline.

Every immutable reissue proves its own deadline. Later reissues remain ledger
rows but do not multiply one market observation in aggregate performance.

Decision outcomes and advisory errors remain separate. A six-month advisory
has no recommendation success label. An all-null advisory is non-evaluable
before any outcome price lookup.

### Operations and privacy

- Authenticated GET never fetches a provider or calculates/registers a study.
- Manual daily and generic analyze are research-only.
- Retrospective CLI replay is read-only; output is a new mode-0600 file
  outside the data directory.
- Registration calculates the selected cohort itself; callers cannot inject
  metrics.
- Database and immutable assets must be backed up/restored together.
- Safe software rollback preserves immutable rows and archived meanings.
- Secrets, private symbols/portfolios, local paths, runtime IDs, and provider
  response data do not belong in public text or logs.

### Portfolio and simulation

Portfolios are local research ledgers, not brokerage accounts. Persisted
closes are not executions. Commissions, spreads, tax lots, taxes, withdrawals,
hedging, and broker behavior may be absent.

Never combine native-currency prices in one cash balance. Every valued date
needs its own eligible point-in-time FX path. Missing, stale, late-published,
or ambiguous rates fail. A basket needs one common inception date; unavailable
holdings are not silently redistributed.

### Cloud readiness

There is no promise of free always-on hosting. GitHub workflow runners are
temporary, and GitHub secrets are not a remotely readable application vault.
The current Git-free image alone does not satisfy fresh observed issuance's
clean-checkout requirement. Linux scheduling and cloud secret delivery remain
unimplemented; see [cloud hosting and secret storage](Providers-and-Operations#cloud-hosting-and-secret-storage).

## Archived methods

Old score, empirical-range, and SEC-backed methods retain their original
immutable definitions and evidence. Their historical confidence, scenarios,
probabilities, or outcomes must not be pooled with the active product.

See [Archived Forecast Methods](Archived-Forecast-Methods).

## Research grounding

These sources motivate concepts. They do not validate StanStock's coefficients,
thresholds, horizons, single-stock policy, calibration, profitability, or
accuracy.

### Momentum

- Narasimhan Jegadeesh and Sheridan Titman (1993), “Returns to Buying Winners
  and Selling Losers: Implications for Stock Market Efficiency,” *Journal of
  Finance* 48(1), 65–91:
  <https://doi.org/10.1111/j.1540-6261.1993.tb04702.x>
- Mark M. Carhart (1997), “On Persistence in Mutual Fund Performance,”
  *Journal of Finance* 52(1), 57–82:
  <https://doi.org/10.1111/j.1540-6261.1997.tb03808.x>

StanStock adapts momentum into a simpler SPY-relative sign policy. It does not
replicate either paper's portfolio, factor model, total return, or trading
costs.

### Conditional variance and filtered shocks

- Tim Bollerslev (1986), “Generalized Autoregressive Conditional
  Heteroskedasticity,” *Journal of Econometrics* 31(3), 307–327:
  <https://doi.org/10.1016/0304-4076(86)90063-1>
- Giovanni Barone-Adesi, Kostas Giannopoulos, and Les Vosper (1999), “VaR
  without correlations for portfolios of derivative securities,” *Journal of
  Futures Markets* 19(5), 583–602.
- J.P. Morgan/Reuters (1996), *RiskMetrics—Technical Document*, fourth
  edition.

The product's variance target, coefficients, residual rules, paths, horizons,
and drift policy are fixed StanStock assumptions—not fitted reproductions.

### Data-snooping

- Andrew W. Lo and A. Craig MacKinlay (1990), “Data-Snooping Biases in Tests
  of Financial Asset Pricing Models,” *Review of Financial Studies* 3(3),
  431–467:
  <https://doi.org/10.1093/rfs/3.3.431>

This supports frozen protocols and honest holdout separation; it does not
certify StanStock's protocol or results.

## Official provider references

- [Twelve Data API](https://twelvedata.com/docs)
- [Twelve Data pricing](https://twelvedata.com/pricing)
- [Twelve Data commercial and personal usage](https://support.twelvedata.com/en/articles/5332349-commercial-and-personal-usage)
- [Twelve Data credits](https://support.twelvedata.com/en/articles/5615854-credits)
- [Twelve Data US equities](https://support.twelvedata.com/en/articles/9935903-us-equities-market-data)
- [Twelve Data terms](https://twelvedata.com/terms)
- [SEC EDGAR APIs](https://www.sec.gov/edgar/sec-api-documentation)
- [SEC fair access](https://www.sec.gov/os/webmaster-faq#developers)
- [filings.xbrl.org API](https://filings.xbrl.org/docs/api)
- [ECB Data Portal API examples](https://data.ecb.europa.eu/help/api/data-examples)

Recheck current source documentation and rights before enabling live access.
