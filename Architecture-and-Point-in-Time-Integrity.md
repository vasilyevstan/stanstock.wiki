# Architecture and Point-in-Time Integrity

StanStock is one Django modular monolith. Module boundaries protect evidence
and ownership; they are not a pretext for distributed infrastructure.

## Components

| Django app | Responsibility |
|---|---|
| `core` | Owner bootstrap, health, target-date jobs, backup, and restore |
| `data` | Permanent identities, universes, providers, immutable assets, SEC facts, FX, and as-of reads |
| `research` | Indicators, scores, risk, scenarios, analyses, predictions, and outcomes |
| `simulation` | Shared deterministic accounting for backtests and portfolio comparisons |
| `portfolio` | Owner-scoped holdings, deposits, purchases, planning, performance boundaries, and valuations |
| `web` | Authenticated server-rendered pages, filters, status, and limited JSON |

Raw provider clients stay under `stanstock.data.providers`. Architecture tests
prevent research and simulation code from importing those clients directly;
quantitative code receives normalized data through the controlled boundary.

## Runtime and stack

- Python 3.13
- Django 5.2
- PostgreSQL 17-compatible relational storage; SQLite for direct local
  development
- Polars and NumPy for data/numerical work
- Parquet and source-native binary/JSON assets under `STANSTOCK_DATA_DIR`
- Gunicorn and WhiteNoise for the production-style web runtime
- `exchange-calendars` for market-session logic
- `httpx` for bounded provider clients

There is no Redis, Celery, resident scheduler, SPA build chain, second query
engine, or fitted machine-learning model.

## Storage contract

PostgreSQL is the canonical relational store. Relational rows hold permanent
company/security/listing identities, snapshots, provider state, asset
manifests, normalized facts and FX, analyses, predictions, outcomes, jobs,
simulations, portfolios, ledgers, and valuations.

Large inputs and derived panels are immutable files. A `DataAsset` records:

- provider and subject;
- relative path;
- SHA-256 content checksum;
- `retrieved_at` and `available_at`;
- economic period and schema version; and
- provenance metadata.

A same-path/same-checksum write is idempotent. A same-path/different-checksum
write fails. Database rows and asset files are one recovery unit.

## The clocks are different

| Field | Meaning |
|---|---|
| `period_start` / `period_end` | Economic interval described by a fact |
| `published_at` / `filed_at` | Source-declared publication or filing time |
| `available_at` | Earliest defensible time StanStock may use the observation |
| `retrieved_at` | First storage time for those exact content-addressed bytes |
| `observed_at` | Time a particular retrieval actually carried those bytes |
| `target_date` | Logical market date being analyzed |
| `data_cutoff` | Latest information time permitted for the analysis |
| `generated_at` | Actual analysis/prediction creation time |
| `issued_on_time` | Per-run and per-prediction proof of issuance before the next-session deadline |

For an observed decision at time `T`, both asset availability and retrieval
must be no later than `T`. A later-created research reconstruction may use an
asset retrieved later, but fact availability and price rows remain capped at
the historical cutoff. The later generation/retrieval times and research
grade stay visible.

## Evidence flow

1. Store the exact provider response as immutable content.
2. Record its manifest, checksum, retrieval time, and defensible availability.
3. Normalize additive fact/FX vintages linked to the exact source asset.
4. Select evidence through `AsOfData`, never through a provider's current
   latest state.
5. Physically clip price rows to `date <= requested market date`.
6. Record `AnalysisRun.generated_at`, `data_cutoff`, universe snapshot,
   configuration hash, and code revision.
7. Persist schema-versioned scenarios and append immutable prediction
   versions with decision/advisory role and source closure.
8. Evaluate with distinct observed sessions. A prediction's one-to-one
   `PredictionOutcome` may be persisted as `unresolved` before maturity or when
   required evidence is unavailable, then updated later for that same
   prediction. Only `matured` carries a realized return; `matured` and
   `corporate_event` outcomes are terminal.

The core invariants are:

- permanent UUID identity; ticker text is not identity;
- immutable `Prediction`, `DataAsset`, `FundamentalFact`, and `FxRate` rows;
- no mutation of a past prediction when a method or source is corrected;
- complete source/checksum closure for reproducibility;
- missing or incompatible data remains missing;
- generation time never substitutes for a historical cutoff;
- current market state advances by market session, not merely retrieval time.

## SEC correction and filing integrity

Companyfacts observations are joined to filing acceptance evidence from
current or historical submissions.

- Exact acceptance offsets are preserved.
- A naive SEC acceptance time is interpreted in `America/New_York`.
- A date-only filing becomes available conservatively at 00:00 New York time
  on the following local day.
- Quarterly, year-to-date, annual, and instant facts retain complete period
  identity.
- A changed value under the same accession appends a source revision; it never
  overwrites what an earlier decision could see.
- Each Companyfacts retrieval records a `SourceObservationEvent`. This is
  necessary when content later reverts to bytes already stored: the original
  asset retrieval time cannot prove when the reversion was observed.
- Amendments replace the eligible vintage for one period; they do not create a
  new growth period.

Unproven correction order fails closed. A fresh retrieval can establish a new
observation boundary without mutating the older uncertain row.

## Price and FX integrity

Price histories are immutable vintages because later split adjustment can
change earlier rows. Twelve Data requests use split adjustment only, and every
normalized frame is clipped to the target date before use.

FX conversion adds further constraints:

- each valued date has its own end-of-day availability cutoff;
- a rate published after that date is refused in every evidence grade;
- a later-retrieved asset is allowed only for explicit research
  reconstruction;
- carry over closures is recorded and capped at seven calendar days;
- derivation order is `identity`, `direct`, `inverse`, then `cross:<pivot>`;
- equally ranked paths that materially disagree are ambiguous and fail; and
- every date/currency must be covered before accounting begins.

## Prediction and outcome identity

Scoring groups (`short`, `medium`, `long`) are distinct from canonical
forecast identities (`short`, `6m`, `12m`, `3y`, `5y`). Historical `medium`
and `long` predictions retain their original 252-/756-session semantics.

A prediction has a permanent UUID and a database uniqueness boundary over
`(listing, target_date, horizon, model_version)`. A correction or reissue is a
new immutable prediction version, never an edit of the old row. Each outcome
is keyed one-to-one to the exact prediction it evaluates.

Canonical maturities are 10, 126, 252, 756, and 1260 observed sessions.
Weekends, holidays, and duplicate rows do not count as sessions.

Decision outcomes retain recommendation-success semantics. Advisory outcomes
store direction match, scenario inclusion, signed base error, and benchmark
return with `success=NULL`. An all-null advisory scenario is non-evaluable and
is excluded before any price lookup.

Aggregate performance counts the earliest reportable issuance once for each
exact listing/target/horizon/role/method/config/provider observation. Later
valid reissues stay in the ledger and can be evaluated, but cannot replace or
recount the first observation.

## Evidence grades and issuance

`UniverseSnapshot.grade=observed` means membership was captured at that time;
`research` means it was reconstructed later. Membership grade and issuance are
independent. An observed/live-skill claim additionally requires the immutable
prediction to be provider-backed and independently issued on time before its
next-market-session deadline. Research reconstructions and late issuances stay
visible but are excluded from observed headline performance.

## Security boundary

Every data-bearing page requires Django authentication; there is no public
signup. State-changing forms use CSRF protection. Production settings default
to HTTPS, secure cookies, HSTS, a non-root process, and a read-only root
filesystem.

The optional Twelve Data Basic path is additionally bound to one active user
recorded during explicit personal-use attestation. This technical guard is not
a legal entitlement determination. Credentials are read from a secret-bearing
environment or the current user's login Keychain and are never stored in
application tables.

For exact details, see the repository's
[architecture](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/architecture.md)
and
[point-in-time contract](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/point-in-time.md).
