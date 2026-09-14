# Getting Started and Using StanStock

> Product/release state: [Home](Home#release-status).

StanStock is designed for one private owner and defaults to synthetic data. It
does not need a live provider or cloud service for the demo flow.

## Safe local start

### Docker Compose

```bash
docker compose up --build
```

Compose starts PostgreSQL and Django, applies migrations, collects static
files, creates the asset directory, and refreshes deterministic
`synthetic_demo` evidence.

Configure a private local owner password rather than copying a public example:

```bash
printf 'Owner password: '
read -rs STANSTOCK_OWNER_PASSWORD
printf '\n'
STANSTOCK_OWNER_USERNAME=local-owner \
STANSTOCK_OWNER_PASSWORD="$STANSTOCK_OWNER_PASSWORD" \
docker compose up --build
unset STANSTOCK_OWNER_PASSWORD
```

Open <http://localhost:8000> and sign in.

### Direct Python

Requirements: Python 3.13 and `uv`.

```bash
uv sync --all-groups
uv run python manage.py migrate
printf 'Owner password: '
read -rs STANSTOCK_OWNER_PASSWORD
printf '\n'
STANSTOCK_OWNER_USERNAME=local-owner \
STANSTOCK_OWNER_PASSWORD="$STANSTOCK_OWNER_PASSWORD" \
  uv run python manage.py bootstrap_owner
unset STANSTOCK_OWNER_PASSWORD
uv run python manage.py refresh_demo
uv run python manage.py runserver
```

The hidden read keeps the password out of shell history. Direct development
uses SQLite unless `DATABASE_URL` is set.

## Main product pages

All data-bearing pages require authentication. `/healthz` exposes only coarse
readiness.

| Page | Purpose |
|---|---|
| `/opportunities` | Primary current product list: suggestion, risk blockers, four projection horizons, and neutral price-band filters |
| `/stocks/<listing-id>` | One listing's two methods, disagreement, evidence, source, timing, history, and archived versions |
| `/my-list` | Owner-saved candidate requests and admission status |
| `/performance` | Observed decision outcomes and advisory error diagnostics, separated from retrospective evidence |
| `/predictions` | Append-only decision/advisory history |
| `/status` | Operational provider, job, asset, analysis, prediction, and outcome status |
| `/portfolios` | Local research holdings, deposits, purchases, planning, and valuation |
| `/simulations` | Deterministic historical accounting/backtests |
| `/methodology` | Concise in-app explanation and limitations |

Historical score-led records remain reachable as archives. They retain their
old definitions and are not relabelled as the new product.

## Reading one result

The product writes exactly five predictions per completed listing analysis:

1. a six-month **decision** from relative momentum; and
2. four **advisory** FHS projections at 6m, 12m, 3y, and 5y.

The separate six-month rows have different methods and evidence roles. They
must not be merged.

### Suggestion

- A negative stock-and-SPY-relative direction produces AVOID.
- A mixed direction produces HOLD.
- A positive direction can produce BUY only after source, volatility,
  drawdown, compatible-liquidity, and $10 price gates pass.
- Missing evidence is unavailable, not zero or an invented HOLD.

A recommendation is research policy output, not a brokerage instruction.

### Projection

Lower, Median, and Upper mean p20, p50, and p80 of the fixed-parameter FHS
simulation. The central range is 60% model mass, not real-world coverage or
confidence. Probability of gain is not estimated.

Historical drift and zero-drift sensitivity use the same shocks. The
difference shows assumption sensitivity, not two votes.

### Evidence labels

Always inspect:

- method/configuration;
- target date and immutable target close;
- source and exact asset verification;
- `data_cutoff` versus actual generation/retrieval time;
- research versus observed grade;
- per-version `issued_on_time`;
- return basis; and
- explicit blockers/unavailability.

A retrospective reconstruction, even with exact math, is not an observed
historical forecast.

## My List and admission

My List records a private candidate request. Adding a known/catalog symbol:

- does not call a provider on the page request;
- does not immediately change product membership;
- does not run analysis;
- does not create a holding; and
- does not make unavailable evidence available.

A daily intake can add at most 20 qualified saved candidates to the unchanged
100-name core. Permanent listing identity deduplicates names. SPY is a
separate benchmark.

Admission states remain visible. Existing qualified registered history is
reused before acquisition; missing or short history stays pending/insufficient
rather than shrinking the recorded candidate denominator.

## Under $10

A qualified Under-$10 listing can receive the suggestion and all four
projections. It always remains a speculative watch with **0% new allocation**:
no BUY promotion, opportunity highlight, or new basket entry.

Nominal price is not cheapness or alpha. Price-only research does not prove
solvency, dilution safety, corporate-action status, or investment suitability.

## Portfolios and simulations

Portfolios are local research-accounting records, not brokerage accounts.
Previews have no side effects; confirmation records local purchases from
eligible persisted closes and sends no order.

Simulations persist complete inputs/results. Multi-currency work requires one
base currency and dated point-in-time FX; missing, stale, or ambiguous rates
fail rather than partially convert. A selected basket needs a usable common
inception date for every listing.

## Enabling real data

Do not enable live data merely to make the UI look current. First read
[Providers and Operations](Providers-and-Operations). A live path requires
current rights, non-demo credentials, owner/display authorization, bounded
candidate scope, quota, verified catalog identity, exact revision/deadline
gates where applicable, backup readiness, and successful operational
acceptance.
