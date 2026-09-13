# Getting Started and Using StanStock

StanStock is designed for one private owner and defaults to synthetic data. It
does not require a live provider or cloud service for its normal demo flow.

## Local startup

### Docker Compose

Requirements: Docker with Compose.

```bash
docker compose up --build
```

The development stack starts PostgreSQL and Django, applies migrations,
collects static files, creates the data directory, and runs the idempotent
synthetic refresh when demo mode is enabled.

Set a local owner password rather than reusing a public example outside
development:

```bash
printf 'Owner password: '
read -rs STANSTOCK_OWNER_PASSWORD
printf '\n'
STANSTOCK_OWNER_USERNAME=local-owner \
STANSTOCK_OWNER_PASSWORD="$STANSTOCK_OWNER_PASSWORD" \
docker compose up --build
unset STANSTOCK_OWNER_PASSWORD
```

Open `http://localhost:8000` and sign in with the local owner credentials you
set.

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

The hidden `read` keeps the actual owner password out of shell history.
Direct development uses SQLite unless `DATABASE_URL` is set. Compose uses
PostgreSQL and durable volumes for the database, assets, and backups.

## Main pages

All data-bearing pages require authentication. `/healthz` exposes only coarse
readiness.

| Page | Purpose |
|---|---|
| `/opportunities` | Completed analyses grouped/filterable by neutral current USD price bands |
| `/stocks/<listing-id>` | Selected analysis, method-specific scenarios, evidence, risk, and provenance |
| `/etfs/<listing-id>` | SPY price return, volatility, drawdown, role, and provenance without a stock recommendation |
| `/market` | Listings and persisted market state scoped to the selected serving analysis run |
| `/predictions` | Append-only decision/advisory prediction ledger |
| `/performance` | Decision results and separately gated advisory error/direction/inclusion results |
| `/my-list` | Private owner-scoped symbol preferences |
| `/portfolios` | Holdings, deposits, purchases, allocation previews, performance boundaries, and valuations |
| `/simulations` | Historical backtests and portfolio comparisons |
| `/status` | Database, asset store, providers, jobs, predictions, and outcomes |
| `/methodology` | Concise authenticated in-app explanation of methods and limitations |

## Reading a stock analysis

The page uses one latest completed `StockAnalysis`; all method identity,
scenarios, and provenance come from that selected record rather than filling
different horizons from different runs.

- Exact `us-price-baseline-v1`, `us-price-baseline-v2`, and
  `us-price-baseline-v3` results use three lanes: short decision, medium
  advisory, and long advisory.
- Exact `default-v1` results use one legacy medium-weighted, multi-horizon
  decision group. Its old medium and long scenarios remain decision evidence.
- An unknown configuration receives no unreviewed methodology framing.
- The page shows universe-membership grade separately from issuance status.
  Observed membership alone does not establish an on-time call.
- Medium cards show their own stored training grade, confidence/status, and
  current-universe survivorship limitation.
- Long V4 cards show unavailable confidence/probability as words rather than
  a misleading numeric zero.

Disagreement is expected and remains visible. A short BUY can coexist with a
withheld or adverse longer-horizon advisory range; StanStock does not convert
that into a combined recommendation.

## Monitoring without changing research

**My list** is a private preference list. It accepts an existing active US
common-stock/ADR listing or a symbol found in the latest checksummed local
NASDAQ/NYSE catalogs. Adding a symbol:

- does not call a provider;
- does not change universe membership;
- does not run an analysis;
- does not create a portfolio holding; and
- does not make unavailable price or analysis data look available.

The opportunities page uses four neutral current-price bands:

- Under $10 - speculative watchlist;
- $10 to under $50;
- $50 to under $300;
- $300 and above.

Price bands are filtering and execution context, not alpha or valuation
evidence. Under-$10 names cannot receive new allocation and are excluded from
new sample portfolios. Existing holdings and immutable historical evidence
remain visible.

SPY is a separate investable ETF identity, not a stock-universe member. It can
be held and valued in supported USD portfolio flows and has its own ETF detail
page, but it cannot enter My List, stock scoring, fundamentals, predictions,
opportunity ranking, or sample-stock construction. Its displayed returns are
split-adjusted price returns with dividends excluded.

## Portfolios and monthly contributions

Tracked portfolios are local research-accounting records, not brokerage
accounts.

- Deposits and confirmed planner purchases are append-only.
- A preview has no side effect.
- Confirmation records a local purchase at an eligible persisted close; it
  sends no brokerage order and makes no provider request.
- The default monthly preference is $600 and is editable.
- `monthly-allocation-v1` targets 70% of total NAV in SPY and at most 30% in
  one currently qualified short-horizon stock, never sells, and carries
  residual cash.
- Fractional mode rounds down to eight decimal places; whole-share mode rounds
  down to whole shares.
- Under-$10 names remain at 0% new allocation.

For NAV `N`, cash `C`, SPY value `S`, and other invested value `A`:

```text
SPY budget       = min(C, max(0, 0.70 * N - S))
satellite budget = min(remaining cash, max(0, 0.30 * N - A))
```

Contribution-adjusted performance is a simple since-boundary return, not a
time-weighted or money-weighted return. Manual quantity changes create a new
immutable boundary so they are not misreported as gains or losses.

## Simulations

Simulations use one accounting engine. They persist their exact price, signal,
benchmark, result, and, when conversion occurs, FX frames as checksummed
assets.

- Live ECB synchronization is not a released workflow; converted runs consume
  eligible FX vintages that have already been persisted.
- Multi-currency runs require one explicit base currency.
- FX is resolved separately for every valued date from point-in-time vintages.
- Missing, stale, or ambiguous rates fail the run rather than partially
  converting it.
- Converted runs execute on closing prices because the FX evidence has only
  end-of-day availability.
- Selected buy-and-hold listings must all have a price on one common inception
  date; allocation is never silently redistributed.

## Safe interpretation

StanStock presents research evidence, not investment advice. Before acting on
any result, inspect its exact method/configuration, decision date, data cutoff,
generation time, evidence grade, issuance status, source provider, return
basis, and insufficiency messages.
