# StanStock

> Wiki baseline: StanStock `main` at
> [`0b98e9a`](https://github.com/vasilyevstan/stanstock/commit/0b98e9af062cd7749f4d40e284c70330b9c1ff97),
> including [#49](https://github.com/vasilyevstan/stanstock/pull/49).

StanStock is a private, local-first Django application for transparent stock
research, immutable prediction tracking, portfolio research, backtesting, and
simulation. It is a rules-based research system, not an automated trading
service, broker, or promise of investment performance.

The default experience uses deterministic synthetic data. The optional live
price path is a bounded, private, US-only Twelve Data workflow that remains
disabled until the owner confirms the required account rights and enables it;
this capability boundary is not an entitlement claim.
SEC EDGAR has a separately gated fundamentals-ingestion workflow. ECB and
filings.xbrl.org are bounded adapter/probe capabilities at this release, not
scheduled ingestion workflows; persisted FX evidence remains point-in-time
controlled.

## Who builds StanStock versus what runs

StanStock is developed and reviewed with the help of AI **development and
review agents** (architect, simplifier, developer, research integrity,
critic-tester, and final validator). These agents read and edit *source code*
during development; they are described in
[Testing and Review](Testing-and-Review).

Nothing in the running application is an AI agent. The **runtime** is
deterministic Django code. It does not forecast with a model, decide on its
own to call a provider, trade, or act as an autonomous investor. Authenticated
browsing never triggers a provider request or a new analysis. Live provider
access happens only through enabled, deterministic management-command
workflows the owner runs explicitly (for example `source_spike`, `daily`, and
the SEC ingestion commands), including the optional local schedule that wraps
the refresh. See the
[data flow](Architecture-and-Point-in-Time-Integrity#data-flow-at-a-glance)
for the exact path.

## Released capabilities

| Area | Current behavior |
|---|---|
| Research | Deterministic short decision scoring plus separate 6m/12m and 3y/5y advisory methods |
| Method comparison | Stock detail presents horizon methods side by side without voting, blending, or inventing consensus |
| Evidence | Immutable source assets, explicit availability/retrieval times, historical cutoffs, and observed versus research grades |
| Predictions | Append-only decision/advisory ledger with method, configuration, provider, code revision, and outcome provenance |
| Monitoring | Private **My list** with add/remove support from known listings or stored provider catalogs |
| Affordability | Neutral USD price bands; Under $10 remains a speculative watchlist with a 0% new-allocation cap |
| ETF | SPY can be valued as an ETF while remaining outside stock scoring, predictions, and opportunity ranking |
| Portfolios | Private holdings, immutable deposits and recorded purchases, monthly allocation previews, and immutable valuations |
| Simulation | One deterministic accounting engine with point-in-time FX and complete input/result asset hashes |
| Operations | Idempotent target-date jobs, a machine-timezone-validated 03:30 local macOS schedule (including Europe/Tallinn), data-arrival checks, and paired database/asset backups |

## Interpretation rules

1. A score or scenario is not a guarantee, calibrated probability, or trading
   instruction.
2. Short, medium, and long methods answer different questions. Their
   cumulative returns have different horizons and must not be compared as if
   they were votes on one outcome.
3. Canonical 6m/12m and 3y/5y rows are advisory and cannot change
   BUY/HOLD/AVOID, opportunity ranking or highlighting, allocation, or
   decision hit rates.
4. `default-v1` is a frozen legacy exception: it used a medium-weighted,
   multi-horizon decision policy. Its historical medium/long rows are not
   relabeled as the newer canonical advisory forecasts.
5. `observed` universe membership and on-time issuance are different facts.
   Both must qualify before a result can support an observed/live-skill claim.
6. Missing, stale, incompatible, malformed, or weak evidence is shown as
   unavailable or insufficient. StanStock does not turn it into zero.
7. Twelve Data histories are split-adjusted price returns. Dividends are not
   included, so results are not total returns.

## Start with synthetic data

Docker Compose is the simplest supported local path:

```bash
docker compose up --build
```

For direct Python development:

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
Open <http://localhost:8000> and sign in with the configured owner. Do not
place real credentials in commands, documentation, commits, or screenshots.

## Wiki guide

- [Getting Started and Using StanStock](Getting-Started-and-Using-StanStock)
- [Architecture and Point-in-Time Integrity](Architecture-and-Point-in-Time-Integrity)
- [Forecast Methods](Forecast-Methods)
- [Providers and Operations](Providers-and-Operations)
- [Testing and Review](Testing-and-Review)
- [Limitations and References](Limitations-and-References)

The repository remains the normative source for exact versioned behavior:

- [README](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/README.md)
- [Architecture](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/architecture.md)
- [Methodology](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/methodology.md)
- [Point-in-time integrity](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/point-in-time.md)
- [Operations](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/operations.md)
- [Limitations](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/limitations.md)
