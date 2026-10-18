# StanStock

StanStock is a local-first Django application for private, transparent stock
research and immutable evidence tracking. It is a research tool—not a broker,
automated trading service, autonomous investor, or promise of performance.

## Release status

This wiki describes **`research-product-v1`**: momentum research and
price-only projections, with earlier score-led methods kept in an explicit
archive. [The release record](https://github.com/vasilyevstan/stanstock/pull/53)
contains the exact source revisions, independent reviews, CI and operational
acceptance evidence.

The [focused workspace release](https://github.com/vasilyevstan/stanstock/pull/62)
puts Opportunities, Market and saved Portfolios in the primary navigation,
with the stock comparison before the retained secondary shortlists.
[Runtime isolation](https://github.com/vasilyevstan/stanstock/pull/61) documents
separating development from a clean native installation without moving data.

The [checkpoint improvements](https://github.com/vasilyevstan/stanstock/pull/82)
add fully verified, narrower performance reads, versioned simulation-accounting
corrections, a declaration-gated forward scorecard and a separate notional paper policy.
Frozen forecasts and personal portfolios are unchanged. Installing the code
does not automatically declare a protocol or start the one-shot paper experiment.
See [the forward checkpoint](Forecast-Methods#forward-checkpoint-and-paper-policy).

The [drift-sensitivity study](https://github.com/vasilyevstan/stanstock/pull/60)
and [candidate-policy study](https://github.com/vasilyevstan/stanstock/pull/63)
are **synthetic-only research**. Neither changes the active forecasts or
publishes new buy/sell lists. See [research-only studies](Forecast-Methods#research-only-studies).

An existing installation does not upgrade automatically. Its code, database,
asset storage, serving profile and scheduler must be aligned through the
[operations procedure](Providers-and-Operations). A release or successful
calculation is not proof of forecasting skill; historical comparisons and
their limitations remain visible separately.

## Product purpose

The redesign answers two deliberately separate questions:

| Method | Question | Output |
|---|---|---|
| `us-relative-momentum-v1` | Has the stock moved positively or negatively relative to SPY over a 12–1 window? | One explainable six-month BUY / HOLD / AVOID research suggestion |
| `us-price-fhs-v1` | What conditional price-return distribution follows if recent drift and filtered shocks continue? | Lower / Median / Upper at 6m, 12m, 3y, and 5y |

There is no overall score, fitted machine-learning model, analyst target, or
calibrated confidence. Model-estimated probabilities summarize the same
simulation paths in a separate source-bound report, not validated real-world
odds. Original prediction probability/confidence fields remain null. The
methods are adapted from research ideas; they are not paper replications or
proven profitable.

## How it works

```text
fixed core + owner-saved candidates + authorization
  -> captured immutable intake
  -> reuse qualified local history
  -> bounded authorized acquisition only where needed
  -> exact catalog identity and 757 common stock/SPY closes at target T
  -> 6m momentum decision + 6m/12m/3y/5y FHS projections
  -> one analysis + exactly five immutable prediction rows
  -> separate offline same-path outcome summary, when registered
  -> shared fail-closed reader
  -> authenticated Opportunities, stock detail, My List, history,
     performance, status, and archived-method views
  -> later exact-endpoint outcomes and separately labelled retrospective
```

Authenticated GET requests read persisted evidence. They do not call a
provider, calculate a new study, write evidence, or place an order.

The candidate universe remains the curated 100-name core plus at most 20
owner-saved candidates. SPY is a separate benchmark. A candidate enters
analysis only after identity and history qualify.

Opportunities leads with the paginated stock comparison; BUY-qualified
research and positive-momentum price bands remain secondary shortlists.
Shortlists re-rank this verified cohort
after each new run; they do not automatically discover additional stocks or
use simulation shares to choose a BUY. Empty groups preserve the evidence
gates, including Under-$10's 0% new-allocation restriction.

## Reading projections

The main comparison shows **Loss**, **Flat to +20%**, and **Above +20%**
model-estimated probabilities alongside **Median return**, for the selected
horizon. These are **shares of model simulations; not validated real-world
odds**. They describe cumulative ending-price returns from the dated reference
close, excluding dividends, not annual returns or interim drawdowns.
The detailed price range remains available:

- **Lower** = p20.
- **Median** = p50.
- **Upper** = p80.
- Lower-to-Upper contains 60% of the simulated **model distribution**.

That interval is not demonstrated 60% market coverage, an 80% interval, gain odds,
confidence, a worst-case range, or a fair value. Returns are cumulative,
split-adjusted price returns excluding dividends.

The central FHS model extrapolates trailing three-year mean log return. A
same-shock zero-drift sensitivity shows dependence on that assumption. Long
horizons can be dominated by historical drift and regime change.

Missing summary evidence is distinct from a withheld projection. A later
summary is an explicitly dated reconstruction and does not make the original
prediction a historically published probability forecast.

## Safe default

`synthetic_demo` is deterministic, offline, and visibly synthetic:

```bash
docker compose up --build
```

No live provider or cloud service is required. Do not put real credentials in
commands, documentation, commits, screenshots, or issue/PR text.

The optional live path is a bounded private US Twelve Data workflow. It stays
disabled without a non-demo key, explicit internal-display/personal-use
authorization, quota, identity, cutoff, and operational gates. Provider
capability is not legal entitlement.

## Who builds StanStock versus what runs

Six reusable AI development/review roles help change the source:

1. architect;
2. simplifier;
3. developer;
4. research integrity;
5. critic-tester; and
6. final validator.

They do not run inside StanStock, request market data at runtime, forecast,
schedule jobs, or trade. The application is deterministic Django/Python.
See [Agent Team and Workflow](Agent-Team-and-Workflow) for each role's inputs,
outputs, permissions, tiered handoffs, and the orchestrator's responsibilities.
[Testing and Review](Testing-and-Review) describes the acceptance evidence.

## Wiki guide

- [Getting Started and Using StanStock](Getting-Started-and-Using-StanStock)
- [Architecture and Point-in-Time Integrity](Architecture-and-Point-in-Time-Integrity)
- [Forecast Methods](Forecast-Methods)
- [Archived Forecast Methods](Archived-Forecast-Methods)
- [Providers and Operations](Providers-and-Operations)
- [Agent Team and Workflow](Agent-Team-and-Workflow)
- [Testing and Review](Testing-and-Review)
- [Limitations and References](Limitations-and-References)

The repository is normative after release:

- [README](https://github.com/vasilyevstan/stanstock/blob/main/README.md)
- [Architecture](https://github.com/vasilyevstan/stanstock/blob/main/docs/architecture.md)
- [Methodology](https://github.com/vasilyevstan/stanstock/blob/main/docs/methodology.md)
- [Price research](https://github.com/vasilyevstan/stanstock/blob/main/docs/price-research.md)
- [Point-in-time integrity](https://github.com/vasilyevstan/stanstock/blob/main/docs/point-in-time.md)
- [Operations](https://github.com/vasilyevstan/stanstock/blob/main/docs/operations.md)
- [Limitations](https://github.com/vasilyevstan/stanstock/blob/main/docs/limitations.md)
