# Limitations and References

## Non-negotiable limitations

### Not investment advice or a guarantee

StanStock is a transparent research and recordkeeping tool. Scores,
recommendations, scenarios, empirical ranges, probabilities, confidence
labels, backtests, and simulations are not guarantees, broker instructions, or
evidence of profitability.

### Provider and coverage limits

- Live equity prices are a conditional, private US-only workflow over a
  curated 100-stock universe plus SPY.
- The default remains synthetic.
- Twelve Data use depends on the owner's current plan rights. Data is
  split-adjusted and excludes dividends.
- European live equity prices are not enabled.
- SEC ingestion and the optional ECB/filings.xbrl.org probes still depend on
  runtime network availability and source fair-access behavior.
- ECB and filings.xbrl.org have bounded adapters and probes, but no released
  scheduled live ingestion workflow. filings.xbrl.org also has documented
  jurisdiction gaps and repository lag.
- Stooq remains `NO_GO`; StanStock will not bypass browser or automation
  controls.

### Forecast limits

- Current-universe medium panels are survivorship-biased reconstructions.
- A central p20-p80 range has no promised coverage.
- A passed probability-publication gate is not proof of calibrated
  probabilities, significance, profitability, alpha, or live skill.
- Long scenarios are deterministic cases, not statistically calibrated price
  targets.
- Long positive-return probability is unavailable.
- Current SIC is a retrieval-time classification, not historical industry
  membership.
- Companyfacts omits custom issuer concepts and segment dimensions.
- Unsupported industries, taxonomies, period structures, share bases,
  corporate actions, stale facts, and weak peer groups can remain
  insufficient.
- Price returns exclude dividends/cash yield.
- Long V4 is research-only and unactivated. Its policy constants have not been
  fit or validated as forecast accuracy.

### Under-$10 limits

Under $10 is a speculative monitoring band, not evidence of undervaluation.
New allocation remains 0%. Released SEC, solvency/liquidity, and long-formula
capabilities are foundations or shadow diagnostics, not candidate approvals.
No reviewed, verified, and entitled split/reverse-split source is released.
Even if one is added, candidate-specific eligibility, joint material review,
and a separate release remain required before any activation.

### Portfolio and simulation limits

- Tracked portfolios are not brokerage ledgers.
- Recorded purchases are local bookkeeping at persisted closes, not fills.
- Withdrawals, tax lots, realized gains, commissions, spreads, taxes, and
  broker execution are not modeled.
- Contribution performance is a simple since-boundary return, not
  time-weighted or money-weighted performance.
- Tracked holdings are restricted to the portfolio base currency.
- FX reference rates are not executable transaction rates; spreads,
  commissions, and hedging costs are absent.
- Sample portfolios are frozen research-reference baskets, do not rebalance,
  and do not prove a short signal remains valid for long holding periods.

### Deployment limits

There is no promise of continuously free hosting. A durable deployment needs
PostgreSQL, private asset and backup storage, HTTPS, a secret manager, and
capacity for the configured universe. The intended deployment is one private
instance; multi-replica login throttling and job coordination require separate
review.

## How literature is used

The sources below motivate or define concepts. They do **not** validate
StanStock's lookbacks, transforms, weights, buckets, caps, growth deltas,
dilution multipliers, fade/reversion schedules, thresholds, support floors,
calibration, profitability, alpha, or forecast accuracy. Those are explicit
versioned policy assumptions and require genuinely out-of-sample evidence.

### Momentum, trend, risk, and liquidity

- J. Welles Wilder, Jr. (1978), *New Concepts in Technical Trading Systems*,
  Trend Research, ISBN 0-89459-027-8
  ([Library of Congress record](https://lccn.loc.gov/78060759)). StanStock
  explicitly uses Cutler/SMA RSI rather than Wilder smoothing.
- Narasimhan Jegadeesh and Sheridan Titman (1993), "Returns to Buying Winners
  and Selling Losers: Implications for Stock Market Efficiency," *Journal of
  Finance* 48(1), 65-91
  ([DOI](https://doi.org/10.1111/j.1540-6261.1993.tb04702.x)).
- Tobias J. Moskowitz, Yao Hua Ooi, and Lasse Heje Pedersen (2012), "Time
  Series Momentum," *Journal of Financial Economics* 104(2), 228-250
  ([DOI](https://doi.org/10.1016/j.jfineco.2011.11.003)).
- William F. Sharpe (1964), "Capital Asset Prices: A Theory of Market
  Equilibrium under Conditions of Risk," *Journal of Finance* 19(3), 425-442
  ([DOI](https://doi.org/10.1111/j.1540-6261.1964.tb02865.x)).
- Yakov Amihud (2002), "Illiquidity and Stock Returns: Cross-Section and
  Time-Series Effects," *Journal of Financial Markets* 5(1), 31-56
  ([DOI](https://doi.org/10.1016/S1386-4181(01)00024-6)). StanStock's dollar
  turnover is not the Amihud illiquidity measure.

### Accounting, valuation, peers, and intangibles

- Doron Nissim and Stephen H. Penman (2001), "Ratio Analysis and Equity
  Valuation: From Research to Practice," *Review of Accounting Studies* 6(1),
  109-154 ([DOI](https://doi.org/10.1023/A:1011338221623)).
- Aswath Damodaran (2012), *Investment Valuation: Tools and Techniques for
  Determining the Value of Any Asset*, 3rd ed., Wiley
  ([official NYU companion](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/Inv3ed.htm)).
- Eugene F. Fama and Kenneth R. French (1997), "Industry Costs of Equity,"
  *Journal of Financial Economics* 43(2), 153-193
  ([DOI](https://doi.org/10.1016/S0304-405X(96)00896-3);
  [industry mapping](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/det_48_ind_port.html)).
- Sanjeev Bhojraj and Charles M. C. Lee (2002), "Who Is My Peer? A
  Valuation-Based Approach to the Selection of Comparable Firms," *Journal of
  Accounting Research* 40(2), 407-439
  ([DOI](https://doi.org/10.1111/1475-679X.00054)).
- Sanjeev Bhojraj, Charles M. C. Lee, and Derek K. Oler (2003), "What's My
  Line? A Comparison of Industry Classification Schemes for Capital Market
  Research," *Journal of Accounting Research* 41(5), 745-774
  ([DOI](https://doi.org/10.1046/j.1475-679X.2003.00122.x)).
- Patrick Vorst and Teri Lombardi Yohn (2018), "Life Cycle Models and
  Forecasting Growth and Profitability," *The Accounting Review* 93(6),
  357-381 ([DOI](https://doi.org/10.2308/accr-52091)).
- Baruch Lev and Theodore Sougiannis (1996), "The Capitalization,
  Amortization, and Value-Relevance of R&D," *Journal of Accounting and
  Economics* 21(1), 107-138
  ([DOI](https://doi.org/10.1016/0165-4101(95)00410-6)).
- Ryan H. Peters and Lucian A. Taylor (2017), "Intangible Capital and the
  Investment-q Relation," *Journal of Financial Economics* 123(2), 251-272
  ([DOI](https://doi.org/10.1016/j.jfineco.2016.03.011)).
- Michael Ewens, Ryan H. Peters, and Sean Wang (2025), "Measuring Intangible
  Capital with Market Prices," *Management Science* 71(1), 407-427
  ([DOI](https://doi.org/10.1287/mnsc.2021.02058);
  [NBER working paper](https://www.nber.org/papers/w25960)).

StanStock currently does not capitalize R&D or estimate intangible useful
lives. These sources explain why silently treating missing intangible
investment as zero would be misleading; they do not authorize a guessed
adjustment.

### Validation and data-snooping

- Andrew W. Lo and A. Craig MacKinlay (1990), "Data-Snooping Biases in Tests
  of Financial Asset Pricing Models," *Review of Financial Studies* 3(3),
  431-467 ([DOI](https://doi.org/10.1093/rfs/3.3.431);
  [NBER](https://www.nber.org/papers/w3001)).

This motivates frozen versions, cutoff-safe replay, truly prior-only
validation, and separation of research reconstructions from observed
out-of-sample evidence.

### Accounting standards

- Financial Accounting Standards Board, Statement No. 2 (1974), *Accounting
  for Research and Development Costs*
  ([official summary](https://www.fasb.org/page/PageContent?pageId=/reference-library/superseded-standards/summary-of-statement-no-2.html&bcpath=tff);
  [official PDF](https://storage.fasb.org/fas2.pdf)). It is superseded;
  current guidance is
  [ASC Topic 730, Research and Development](https://asc.fasb.org/730/).
- Financial Accounting Standards Board,
  [ASC Topic 260, Earnings Per Share](https://asc.fasb.org/260/), with the
  historical
  [Statement No. 128 summary](https://fasb.org/page/PageContent?pageId=/reference-library/superseded-standards/summary-of-statement-no-128.html&bcpath=tff).

These standards define reported-accounting boundaries. Weighted diluted shares
are period denominators, not a count of issued shares; StanStock does not
convert accounting research into an unreported GAAP fact.

## Official source documentation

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

Provider documentation can change independently of StanStock. Re-run the
bounded source probe and confirm current rights before enabling a live path.

For the complete current caveat set, see
[Limitations](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/limitations.md).
