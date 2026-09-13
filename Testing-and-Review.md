# Testing and Review

StanStock treats tests and review evidence as part of the product contract.
Tests and CI use synthetic fixtures only; they never use a live provider,
provider credential, or private portfolio data.

## Local quality gate

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest
uv run python manage.py makemigrations --check --dry-run
uv run python manage.py check --settings=stanstock.settings.test
```

Production-settings validation uses placeholder non-secret values and does
not prove that a database is reachable.

For the exact release, local validation recorded in
[#49](https://github.com/vasilyevstan/stanstock/pull/49) passed **3,594 tests**
with **31 expected skips**, including the available Chromium checks. The
[post-merge main CI run](https://github.com/vasilyevstan/stanstock/actions/runs/34741494553)
passed:

- Python quality: lint, formatting, typing, migrations, Django checks, and
  **3,580 passed / 45 skipped** tests;
- PostgreSQL integrity/concurrency regressions: **371 passed / 8 skipped**;
  and
- the production container build.

The 14-test skip difference is the Chromium-dependent browser matrix, which
ran locally and skipped in hosted CI where that browser executable was not
installed. Counts will change as the application evolves; the exact workflow
result, not a copied count alone, is the release authority.

## What is tested

### Data arrival and provider boundaries

- provider parsing and explicit failure states from synthetic payloads;
- activation/disable gates, entitlement and single-user enforcement;
- credentials in headers/private sources rather than URLs or logs;
- quota accounting and request pacing;
- exclusive provider end-date handling with inclusive local clipping;
- target-date idempotency and credential-free retry recovery;
- SPY fetched once for benchmark plus ETF identity; and
- no provider request from watchlist, planner, portfolio confirmation, tests,
  or ordinary authenticated GETs.

### Point-in-time and immutability

- no future price row or fact can enter an earlier cutoff;
- generation time, cutoff, retrieval time, availability, and issuance remain
  distinct;
- SEC amendments, same-accession corrections, reversions, and filing-source
  evidence select the right vintage;
- SQLite and PostgreSQL reject update/delete of immutable rows;
- migration table rebuilds reinstall custom triggers; and
- complete input hashes change when any meaningful frame/calendar/source
  content changes.

### Forecast methods

- fixed factor maps, missingness, risk, recommendations, and explanations;
- split-equivalent price/volume invariance and dollar-liquidity
  counterexamples;
- short common-window risk and source-selection rollback;
- medium fixed-epoch non-overlapping cohorts, no-look-ahead labels, equal
  cohort weight, shrinkage, support gates, and prequential evidence;
- long metric-family selection, period continuity, FCF fallback refusal,
  peer locking, formula ordering, and missing-input withholding;
- frozen base/head differential tests for released methods; and
- decision/advisory policy isolation.

### Outcomes, portfolios, and simulation

- observed-session maturity and corporate-event handling;
- earliest reportable observation counted once;
- advisory error/inclusion/direction separate from recommendation success;
- point-in-time FX, bounded carry, exact attribution, and common inception;
- immutable deposits, purchases, and performance boundaries;
- stale-preview and concurrent-spend rejection; and
- Under-$10 and ETF isolation.

### End-to-end UI and adversarial behavior

Authenticated end-to-end Django contracts persist real application objects,
issue authenticated HTTP requests through the released views and readers,
and render the same templates used by the local site. They cover:

- exact legacy/current method identity and same-selected-run provenance;
- research versus observed/on-time labels;
- missing/corrupt nested evidence and numeric Boolean aliases;
- oversized counters and non-finite values failing closed;
- HTML escaping and stored-script safety;
- unique headings and ARIA references;
- responsive watchlist/opportunity/portfolio flows; and
- data retrieval/status/asset verification paths.

When Chromium is installed, focused Playwright adversarial rendering checks
load the HTML returned by those authenticated Django requests. They prove that
complete forecast and Under-$10 audit text remains visible without horizontal
overflow at 320, 375, 768, and 1280 pixel viewports, and that stored script
text does not execute. They complement, rather than masquerade as, a separate
browser-driven login/network test. The contracts are deliberately capable of
finding design inconsistencies, not only checking happy-path HTML strings.

## Review chain

StanStock changes pass through six reusable **development and review AI
agents**. They read and edit source code and evidence during development; none
of them runs inside the deployed application, forecasts, requests provider
data, or acts as a scheduler. Each row below states what the role reads, what
it delivers, its hard boundary, and when it is required.

| Role | Reads as input | Delivers | Boundary | When required |
|---|---|---|---|---|
| Architect | Accepted request and the repository | A bounded, dependency-ordered implementation contract at an exact revision | Read-only; no edits, no git | Material changes only |
| Simplifier | The architect contract and repository | Three sealed independent passes plus one matching-revision synthesis that removes unnecessary scope | Read-only | Material changes only |
| Developer | The handed-off slice (contract or short check) | Local edits to `src/`, `templates/`, `static/`, `tests/` plus focused test runs | Edits code but has no git or deploy authority; cannot approve its own work | Every change |
| Research integrity | The exact diff and its evidence | Findings on provenance, as-of/look-ahead, methodology, SEC semantics, outcomes, and simulations | Read-only | Provider, as-of, methodology, outcome, or simulation work |
| Critic-tester | The exact diff and checklists | Adversarial diff review plus executed security, UX, contracts, and operations checks | Read-only | Every change |
| Final validator | Accumulated chain evidence | A milestone/release acceptance decision | Read-only | Milestone or release boundaries |

Routing is proportional to the change, in plain terms:

- **Ordinary** (templates, view logic, non-data fixes, docs): developer, then
  critic-tester.
- **Data or quantitative** (a model/migration, provider integration, scoring/
  risk/scenario logic, outcome/backtest/simulation logic, or as-of handling):
  developer, then research integrity, then critic-tester.
- **Material** (new or changed architecture, schema, security boundary, or
  scoring/simulation methodology): architect, then the three-pass simplifier
  and synthesis, then developer, research integrity, critic-tester, and final
  validator.

There is no seventh role or separate planning framework;
`docs/change-planning.md` defines only how proportionally each existing gate
applies.

```text
ordinary:   developer -> critic-tester
data/quant: developer -> research-integrity -> critic-tester
material:   architect -> 3-pass simplifier + synthesis
            -> developer -> research-integrity
            -> critic-tester -> final-validator
```

### Orchestrator and human authority

The **orchestrator** (a human, or an explicit orchestrator role the human has
designated) conducts the chain. It coordinates handoffs, pins every handoff and
approval to an exact revision, returns each finding to the agent that owns the
affected gate, unblocks stalled or waiting work, and keeps a clean committed
runtime available for scheduled refreshes. It is the **sole git and release
authority**: only the orchestrator may stage, commit, push, open or merge a
pull request, dispatch a workflow, or deploy, and only when the human has
granted it that ownership for the task.

No agent approves its own work, and no agent status is by itself a merge or
deploy approval. Final authority rests with the human owner, who decides
whether the accumulated evidence is sufficient to release.

## Pull requests as release records

Every PR must use a specific title and document:

- what changed, why, and how;
- exact base/head revisions;
- exact commands and results;
- planning class and reviewed drift;
- compatibility and frozen-contract impact;
- data/methodology and point-in-time impact;
- security and operations impact;
- risks and rollback; and
- each required agent result.

A placeholder such as `not run` is not acceptable evidence. Stale hashes or
review statuses are corrected before merge. CI and final validation bind to
the exact PR head.

See
[Testing](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/testing.md),
[agent workflow](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/.github/agents/README.md),
and
[change planning](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/change-planning.md).
