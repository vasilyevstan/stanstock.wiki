# Testing and Review

> Product/release state: [Home](Home#release-status). This page describes
> acceptance requirements, not a claim of integrated CI, private acceptance,
> a real study, or release approval for a particular revision.

StanStock treats tests and review evidence as product evidence. Tests use
synthetic fixtures only—never live providers, real credentials, or private
portfolio/source data.

## Repository quality gate

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest
uv run python manage.py makemigrations --check --dry-run
uv run python manage.py check --settings=stanstock.settings.test
```

Production-settings and PostgreSQL integrity/concurrency checks run
separately with non-secret test values. Validation binds to the exact final
revision. A copied test count from an earlier release proves nothing about the
redesign.

Documentation drafts need no application build, but they still need an
independent multi-model clarity/privacy review before publication.
Review new claims and the exact changed pages; retain accepted evidence for
unchanged source instead of rerunning application acceptance for a Markdown
edit. Required final-SHA CI still runs. Documentation publication does not
require an application restart.
Publication privacy also covers commit author/committer metadata, newly
reachable history, and the explicit destination ref. A safe page does not
make an auto-detected local Git identity or an unrelated branch public-safe.

## Product tests

### Mathematics and output

- exactly 757 common stock/SPY closes and target-date closure;
- 12–1 momentum endpoints and mixed/equality behavior;
- FHS variance indexing, 252-return burn-in, 504 residuals, centering/scaling,
  and innovation-only future recursion;
- fixed 8,192-path PCG64 path-major output and linear p20/p50/p80;
- cumulative price returns and independent half-even rounding;
- invalid horizon triplets withheld together;
- exact one analysis plus five prediction rows;
- one 6m decision and four 6m/12m/3y/5y advisories kept separate;
- null score/confidence/probability fields; and
- frozen old-method base/head differential reproduction.

### Model-outcome summaries

- three exhaustive terminal-return buckets and exact boundary ties;
- nested ending-loss risk, distinct from interim drawdown;
- deterministic counts from the same paths, never inferred from quantiles;
- internal-only derivation and complete source/run/listing/horizon identity;
- actual publication time and earlier as-of invisibility;
- no inherited prediction on-time status;
- exact counts, whole-percent rounding, and honest small/extreme labels;
- absent/failed summary state without erasing a valid median/range;
- same-quantile/different-count forgery detected by offline re-derivation;
- one committed report under concurrent registration, plus recovery retry;
- frozen original payloads and historical parent replay unchanged;
- no calculation, write, credential resolution, or fetch on GET; and
- native synthetic issuance-to-report-to-reader-to-rendered-summary coverage.

Probabilities, median return, horizon links, and caveats must stay consistent
across the product pages without sacrificing the compact mobile/desktop
layout. Model shares are not numeric calibration evidence; no such metric is
introduced by the display change.

### Risk and source provenance

- source/catalog/security/date/currency failures close safely;
- split-equivalent price/volume transforms preserve compatible signals;
- a fixed-volume split counterexample blocks the liquidity gate;
- documented Twelve Data prices do not imply compatible volume;
- missing liquidity blocks BUY without blocking raw direction/projections;
- Under-$10 stays 0% allocation/no promotion;
- no SEC dependency for active price research; and
- no missing value becomes zero.

### Intake and recovery

- captured owner/saved/authorization intent precedes provider work;
- unchanged 100 core plus at most 20 saved permanent identities;
- SPY is one separate benchmark;
- adequate registered history is reused before key/quota;
- inadequate history never shadows qualified full history;
- explicit pending/rejected/failed/insufficient states;
- same-key retry preserves intake membership;
- completed-target and recorded-parent recovery precedes provider checks;
- conflicting completed work fails; and
- no partial cohort is served.

### Reader and UI

The native end-to-end contract must persist genuine synthetic evidence, call
the production writer, pass the shared fail-closed reader, and render the
authenticated product pages.

Adversarial cases include:

- wrong owner/provider/catalog identity;
- missing/changed physical bytes;
- future rows/sources;
- extra, missing, wrong-role, wrong-method, or wrong-horizon prediction;
- forged self-consistent calculation JSON without independent evidence;
- stale target or inaccessible display authorization;
- zero provider fetch or Monte Carlo execution on ordinary authenticated GET;
- explicit unavailable/reason text;
- keyboard/responsive tables; and
- clearly distinct synthetic, research, observed, retrospective, and archived
  labels.

`/status` remains operational and does not duplicate forecast cards.

Shortlist coverage exercises exact USD boundaries, invalid aliases,
filter-scoped counts, deterministic momentum/ticker/permanent-ID ordering,
and horizon/scenario changes that cannot change selection. A genuine
producer/reader-qualified synthetic BUY and a realistic empty-BUY,
empty-positive-Under-$10 state are separate required cases.

Real Chromium at 375x812, 1280x900, and 1440x900 measures the first actual
comparison result in the initial viewport, not just headings or card counts.
Retained shortlists follow the primary comparison and must not displace it.
Keep at most twelve shortlist cards distinct from twenty full-list cards.
Selected bands and later pages suppress the shortlists but retain the ranking
definition. Domain counts and provider/simulation raisers cover the complete
GET journey from its first request.

The saved workspace also covers 320px wrapping, local and Linux/wider-font
rendering, readable contrast, and populated, empty and unavailable portfolios.
Prove that Holdings does not calculate the optional plan or hidden full
activity series. Retired simulation/sample-creation POSTs reject before their
workflows or writes; historical records and CLI behavior remain available.
Fewer menus alone do not prove memory or latency savings.

Injected sessions or rendered HTML are layout evidence only. Authentication
acceptance uses real rendered-form HTTP sign-in/sign-out and same-cookie
stale-tab recovery; it must not manufacture an installed owner login by
creating or resetting an account.

### Schedule and observed issuance

- 03:30 Europe/Tallinn Tuesday-Saturday;
- regular/early XNYS closes, both DST regimes, holidays, and sleep/wake;
- schedule/web profile and configuration alignment;
- reserved scheduled issuance identity;
- exact clean 40-hex revision;
- cutoff-safe proof and next-session-open deadline;
- unsafe observed requests raise;
- same-target reissues prove their own deadlines;
- child and parent recovery; and
- completed work recovers without credentials or fetch.

Manual daily and generic analyze remain research-only.

### Retrospective

- fixed 2019-09-03 epoch and 756 prior returns;
- horizon-spaced anchors;
- development, 2024 validation, and 2025+ holdout boundaries;
- complete holdout outcomes only through 2026-09-11;
- partition-crossing purge and no holdout tuning;
- FHS plus two Gaussian baselines on identical paired support;
- equal target-cohort means;
- realized-return MAE, pinball, width, inclusion, and interval score;
- empty/worse/unavailable partitions retained;
- 16,384 paths labelled only as numerical diagnostics;
- read-only CLI and exclusive mode-0600 output outside the data directory;
- registration calculates all selected members and rejects caller metrics;
- replay/source/report/registration provenance remains separate; and
- synthetic results never become market skill.

## Synthetic-study boundaries

Synthetic drift and candidate-policy studies establish implementation behavior,
not empirical skill. Disconnected hypothetical payoff examples are not outcomes
of their synthetic price patterns.

Cold-start checks use a fresh interpreter and do not prewarm calendars. The
candidate study's narrow installed-timezone resource exception must still
reject application/private I/O, writes, path aliases and unexpected operations.
Compare complete cold/warm bytes. Finite-input checks also exercise quotient
underflow, accumulation overflow and fixed-decimal representability, preserving
native controlled insufficiency rather than hiding it.

The [repository test guidance](https://github.com/vasilyevstan/stanstock/blob/main/docs/testing.md#pure-synthetic-studies)
names the existing tests and precise boundary. Preserve actual artifact
execution identity when binding unchanged evidence to a later merge.

## Agent review and ownership

The [Agent Team and Workflow guide](Agent-Team-and-Workflow) describes all six
roles, their inputs/outputs and permissions, the tiered chains, and the
orchestrator's responsibilities. These are development roles, not runtime
forecasting, ingestion, scheduling, or trading services.

There is no self-approval. Planning and specialist readiness do not authorize
implementation; an implemented slice is not automatically a released or
installed result. Corrections return to their owner, and evidence is bound to
the exact candidate without repeating unchanged-source reviews unnecessarily.
Only the designated human/orchestrator performs authorized Git and deployment
operations.

## Release record

Every pull request records exact base/head, commands/results, compatibility
and frozen-contract impact, data/methodology and point-in-time impact,
security/operations impact, risk/rollback, and each required agent result.
Stale hashes/statuses are corrected before merge.

Publication and local activation require complete independent implementation,
integrity, critic, exact-head CI, private operational and final acceptance
evidence, plus a separate clarity/privacy review of the wiki. None follows
automatically from an earlier gate. The actual release record is linked from
[Home](Home#release-status).
