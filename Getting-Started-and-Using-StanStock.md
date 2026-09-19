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
| `/` | Opens Opportunities after sign-in in product mode |
| `/opportunities` | Paginated stock comparison, with 20 entries per page and retained secondary shortlists |
| `/opportunities?price_band=under_10` | Under-$10 research through the on-page price filter, not a top navigation item |
| `/market` | Stored benchmark, breadth, sector and listing observations for the research cohort; access to Saved stocks |
| `/stocks/<listing-id>` | One listing's two methods, disagreement, evidence, source, timing, history, and archived versions |
| `/my-list` | Saved-stock readiness, admitted-stock summaries, and add/remove controls |
| `/performance` | Observed decision outcomes and advisory error diagnostics, separated from retrospective evidence |
| `/predictions` | Append-only decision/advisory history |
| `/status` | Operational provider, job, asset, analysis, prediction, and outcome status |
| `/portfolios` | Saved portfolios first, with holdings, activity, on-demand planning and settings |
| `/simulations` | Historical simulation records; new browser runs are retired |
| `/methodology` | Concise in-app explanation and limitations |

Historical score-led records remain reachable as archives. They retain their
old definitions and are not relabelled as the new product.

## Where to start

1. Open **Opportunities** to compare stocks. Search by symbol or company, then
   choose a 6m, 12m, 3y, or 5y projection. Filters stay selected when paging.
2. Choose **Under $10** through the Opportunities price-band controls;
   there is no need to scroll through the other stocks.
3. Open a stock for all four horizons, its suggestion restrictions, and
   detailed assumptions and source information.
4. Open **Market**, then **Saved stocks**, to manage the existing My List
   preferences and inspect data readiness.

The three primary destinations are **Opportunities, Market and Portfolios**;
there is no More menu or separate Under-$10 navigation item. Research
performance and prediction history are linked from Opportunities. Methodology
and Data & updates are quieter utilities; Methodology links historical
simulations. Technical detail can expand, but restrictions and unavailable or
adverse results stay visible. Research performance is not portfolio return.

### Opportunities sections

The comparison comes first. A secondary section on the first page without a
selected price band shows up to three candidates
in each group: BUY-qualified research, Under-$10 positive-momentum speculative
watch, $10-$50 positive momentum, and $50-$300 positive momentum. The
comparison includes $300+ listings. A stock can appear in both a
shortlist and the full comparison.

Bands use the verified run's dated USD close, not a live quote. Their exact
bounds are `0 < close < 10`, `10 <= close < 50`, `50 <= close < 300`, and
`close >= 300`; the shared endpoints never belong to two bands.

Shortlists rank the existing relative momentum, not model-simulation shares
or projected gains. The ranking disclosure explains the prior-year window
excluding the latest month; the six-month decision horizon is a future
period. Full cards retain the selected horizon's median cumulative return
and outcome shares.

Search and advanced filters apply to both selections and counts. A selected
price band or page 2+ hides every shortlist and shows only the focused full
comparison, with the ranking definition still available. An empty BUY group
does not mean forecasts are missing: inspect its recorded restrictions.
Under $10 remains a speculative watch with 0% new allocation, including when
its positive-momentum shortlist is empty.

Each verified daily run can change these shortlists within the curated core
and captured saved names. Automatic discovery of additional stocks is not
enabled. Nominal price is not value, and BUY-qualified research is not a
guaranteed gain or an instruction about an existing holding.

These are the retained momentum shortlists, not the proposed five-stock
buy/sell feature. The new candidate-policy module remains
[synthetic research only](Forecast-Methods#research-only-studies).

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

### Model-estimated probabilities

The three outcomes describe the stock's **ending price return** over the
selected horizon, measured from the dated reference close:

| Outcome | Meaning |
|---|---|
| Loss | Ending below the reference price |
| Flat to +20% | Ending unchanged or up by at most 20% |
| Above +20% | Ending up by more than 20% |

An **illustrative**, not actual, 12-month result might show **20% / 60% / 20%**
and **Median return +8%**. The percentages describe the fraction of model
simulations in each range, not how much the stock gains and not the chance of
one exact price.

**Shares of model simulations; not validated real-world odds.** The underlying
three shares cover all paths and total 100%; whole-percent labels are rounded.
Tiny nonzero shares can appear as `<1%`, and near-all shares as `>99%`.
Exact counts are in details; zero/all sampled outcomes are not guarantees.

The median remains the middle model outcome, not a mean or fair value.
Details retain Lower/Median/Upper prices (p20/p50/p80), whose span contains
60% of model mass, not proven real-world coverage. All returns are cumulative
and exclude dividends; a five-year gain is not an annual gain. See
[Forecast methods](Forecast-Methods#probabilities-of-outcome-ranges) for the
nested ending-loss event, drift sensitivity, and complete definitions.

Probabilities are recorded in a separate immutable report. A summary produced
after its source issuance is labelled as a later reconstruction, never as
something published earlier. Missing summary evidence does not erase a valid
median/range, change a suggestion, or make a stock eligible for investment.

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

Different unavailable states mean different things:

| State | Meaning |
|---|---|
| No overall score | The active momentum method does not calculate a legacy score; this is not missing price history |
| Forecast withheld | The method could not produce that projection; inspect its stated reason |
| Not observed evidence | Research-grade, late, or synthetic records do not become observed forecasts by waiting |
| Outcome pending | An eligible forecast still needs its horizon and usable outcome data to resolve |
| Not evaluable | An all-null advisory projection cannot enter forecast-accuracy calculations |

A HOLD suggestion can coexist with available projections. It may reflect a
mixed momentum signal or an unmet BUY restriction, not missing forecasts.

## My List and admission

For admitted saved stocks, choose a horizon to compare the same probabilities
and median return used in Opportunities. Readiness and add/remove controls
remain separate from those research summaries.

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

Choose **Under $10** in the Opportunities price filter. The view uses the dated reference close
from the verified research run, not a live quote or a broad cheap-stock scan.

A qualified Under-$10 listing can receive the suggestion and all four
projections. It always remains a speculative watch with **0% new allocation**:
no BUY promotion, opportunity highlight, or new basket entry.

Nominal price is not cheapness or alpha. Price-only research does not prove
solvency, dilution safety, corporate-action status, or investment suitability.

## Portfolios and simulations

Portfolios are local research-accounting records, not brokerage accounts.
Previews have no side effects; confirmation records local purchases from
eligible persisted closes and sends no order.

Saved records precede creation forms. Portfolio detail starts with
**Holdings**; **Activity**, **Plan** and **Settings** are separate sections.
Only an explicit eligible Plan request calculates the allocation preview;
confirmation independently recomputes the plan under the existing protections.
Visiting Holdings does not prepare a hidden full activity series.

New standalone simulation runs and generated sample portfolios are retired
from the browser. Existing records, historical simulation pages, ordinary
manual portfolio creation, and the underlying CLI/research engines remain.
Removing creation controls does not delete saved data.

Legacy scored sample-basket and short-horizon satellite selectors cannot
interpret the scoreless six-month momentum method. That method limitation is
not a claim that every stock was assessed and found unsuitable. Existing
holdings and the separate SPY/cash planning rules retain their own gates.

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
