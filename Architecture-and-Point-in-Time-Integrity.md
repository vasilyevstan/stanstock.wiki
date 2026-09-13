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

No part of the runtime is an AI agent. Scores and scenarios come from
deterministic, explainable rules, not from a trained model or an autonomous
decision-maker. The AI development and review agents described in
[Testing and Review](Testing-and-Review) operate only on source code before a
release; they never run inside the application, request provider data, place
orders, or generate forecasts at runtime.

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

## Plain-language glossary

Short definitions for the terms used across this wiki. The exact contract
lives in the repository documents linked at the bottom of this page.

- **Target date / decision time** — the market date a result reasons about,
  as if you were standing on that date.
- **Data cutoff** — the latest information time allowed into that analysis.
  Everything after it is physically excluded.
- **Available at** — the earliest defensible time StanStock is allowed to use
  an observation (e.g. a filing becomes usable only after it was public).
- **Retrieved at / generated at** — the real wall-clock times bytes were first
  stored and an analysis was actually produced. These are kept separate from
  the historical cutoff so a late result can never be made to look on-time.
- **Evidence grade — observed versus research** — this describes how the
  *evidence* was captured, not whether an issuance was on time. *Observed*
  means universe membership and evidence were captured live at the time;
  *research* means the history was faithfully reconstructed later. Research
  evidence stays visible but cannot back a live-skill claim.
- **On-time issuance (`issued_on_time`)** — a distinct fact from evidence
  grade: each immutable prediction is independently proven to have been issued
  before its own next-market-session deadline from cutoff-safe evidence. An
  observed/live-skill claim needs *both* an observed grade *and* proven on-time
  issuance; neither one implies the other.
- **Confidence status versus probability** — a confidence or status label is a
  qualitative statement about how much support the evidence gives. It is *not*
  a calibrated probability of a price move. When confidence or probability is
  unavailable it is shown in words, never as a misleading numeric zero.
- **Unavailable / insufficient evidence** — missing, stale, incompatible, or
  weak data is shown as unavailable or insufficient. It is never defaulted to
  zero or a success-shaped placeholder.
- **Training grade versus observed outcome** — a method's training grade
  describes how it fit historical cohorts in-sample; an observed outcome is a
  separately matured result on real forward sessions. They answer different
  questions and are labeled separately.

## Data flow at a glance

The runtime moves evidence in one direction, from a source to a rendered page.
This diagram renders as plain text with no Mermaid or plugin dependency.

```text
  Synthetic demo data ----+
                          |
  Gated live provider ----+--> Immutable raw asset / observation
  (only when enabled)          (checksum, retrieved_at, available_at)
                                        |
                                        v
                    Normalized vintages: price | SEC facts | FX
                                        |
                                        v
                    As-of selection (available_at <= decision_time;
                    price/fact rows physically clipped to target date)
                                        |
                                        v
                    Analysis methods (deterministic rules:
                    short decision + 6m/12m & 3y/5y advisory)
                                        |
                                        v
                    Immutable predictions (append-only ledger;
                    a correction is a new version, never an edit)
                                        |
                                        v
                    Outcome lifecycle (separately mutable:
                    unresolved -> matured | corporate_event)
                                        |
                                        v
                    Reads: UI pages | /performance | simulation
```

Raw assets, normalized vintages, and predictions are append-only; only the
outcome lifecycle is later updated in place, and only for its own prediction.

Provider access and web reads are different paths. Authenticated browsing
never reaches a provider; live access happens only through enabled,
deterministic management-command workflows the owner runs explicitly
(`source_spike`, `daily`, the SEC ingestion commands), including the optional
local schedule that wraps the refresh:

```text
Provider workflow (deterministic management command run by the owner:
manual daily/source_spike/SEC, or the optional 03:30-local schedule;
not an AI agent):
    gated provider fetch -> immutable assets -> normalize -> as-of analyze
    -> append prediction -> evaluate outcomes -> portfolio snapshot

Authenticated web read (browsing, My List, opportunities, portfolios):
    request -> read already-persisted rows and assets -> render
    No provider fetch. No new analysis. No order. No mutation of evidence.
```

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
