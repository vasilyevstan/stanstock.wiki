# Providers and Operations

> Product/release state: [Home](Home#release-status).

StanStock is usable without a live source. `synthetic_demo` is the default;
every live source is separately gated. The main app's research-product feature
setting defaults on (`STANSTOCK_RESEARCH_PRODUCT_ENABLED=true`), but that does
not enable a provider or create observed evidence.

The current-product version selector defaults to `research-product-v1`.
An explicitly selected v2 requires its reviewed source, configuration,
declaration and correctness gates. Source-code availability does not change
an installed profile, consume a paper activation or establish live coverage.

## October 22 installed checkpoint

The [versioned decision-support work](https://github.com/vasilyevstan/stanstock/pull/84),
[finite CI-budget correction](https://github.com/vasilyevstan/stanstock/pull/85)
and [complete-report row-reuse repair](https://github.com/vasilyevstan/stanstock/pull/86)
are merged. The reviewed main revision
`2b334486ff9fe43436666b4a006e796ee2d1b8eb` is installed in the existing
native profile; its exact-main CI passed all six jobs.

Actual complete authenticated HTTP acceptance measured **25.988 seconds fresh
and 25.455 seconds repeat**, each strictly below 30 seconds, with all **29**
then-eligible historical runs and independently checked canonical counts.
These are dated measurements, not a fixed future denominator, constant-latency
promise or source-screen substitute. The earlier installed repeat failure
remains recorded in the linked release history.

Current and historical reader fields, all 32 domain-model hashes, physical
assets, permanent identities, owner and unrelated sessions were preserved.
The current paired backup passed restored-copy integrity, foreign-key and
model-hash checks; no older database was restored. The exact validation session
was removed, both canonical locks were verified free, and the loaded scheduler
definition, arguments and wrapper were preserved. Authentication used a bounded
operator-issued session, not a credential sign-in journey.

V1 remains selected. No v2 declaration/adoption, paper or study activation,
capture schedule, provider expansion or personal-portfolio change followed.

## Provider boundary

| Source | Verdict | Boundary |
|---|---|---|
| `synthetic_demo` | Built in | Offline, deterministic, visibly synthetic research |
| Twelve Data | `CONDITIONAL_GO` | Private bounded US price path after non-demo key, current rights, owner/display, quota, identity, and cutoff gates |
| SEC EDGAR | Conditional runtime use | Separate fundamentals/archive workflow; **not required** for active price research |
| filings.xbrl.org | Bounded adapter/probe | Documented jurisdiction/lag limitations |
| ECB EXR | Bounded adapter/probe | Point-in-time FX capability; not an active USD price-model input |
| Stooq | `NO_GO` | No access-control bypass; automation/retention rights unverified |
| European live equity prices | Deferred | No approved source |

Provider documentation and account rights can change independently of the
code. The source probe records runtime capability; it does not grant legal
rights, enable a provider, release the product, or authorize publication.

## Safe demo

```bash
uv run python manage.py refresh_demo
```

The demo follows the real intake, membership, calculation, persistence,
verification, and reader path with genuine `synthetic_demo` identities. It
includes qualified, insufficient-history, and Under-$10 cases. It performs no
live fetch and can never be called observed or predictive evidence.

## Live stop/go gate

Before any private US acquisition:

1. verify current account rights for the exact use/audience;
2. store a non-demo key in an approved secret source;
3. run the bounded `source_spike`;
4. record the required personal/internal-display authorization;
5. keep the candidate scope bounded; and
6. keep redistribution disabled.

Examples omit secret values:

```bash
uv run python manage.py store_twelve_data_key
uv run python manage.py store_twelve_data_key --status
uv run python manage.py source_spike
uv run python manage.py configure_twelve_data \
  --enable \
  --plan basic \
  --confirm PERSONAL_SINGLE_USER_NONCOMMERCIAL_AUTHORIZED
```

Basic mode is restricted to the explicitly authorized single user. Another
plan/agreement requires its own internal-display authorization.

The keychain commands above are interactive onboarding, not unattended
scheduler configuration. Before installing automation, configure the ignored,
owner-only project `.env` file with mode `0600` using the repository's
operations guidance. The scheduler must be able to read that file without an
interactive prompt; keychain fallback is deliberately disabled. Never put
populated values in command arguments, a plist, documentation, or logs.

Stop on missing/expired rights, demo/missing key, disabled provider, owner or
audience mismatch, Basic extra-user violation, quota refusal, catalog/security
ambiguity, checksum failure, future/malformed data, inadequate exact history,
dirty observed checkout, or missed issuance deadline.

### Cloud hosting and secret storage

Cloud hosting is not supplied by GitHub Actions. Its
[hosted runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners)
are temporary workflow machines, not an always-on web server or durable
database/asset store.
[Standard runners are free for public repositories](https://docs.github.com/en/billing/concepts/product-billing/github-actions),
but that does not pay for a separate VM, managed host, or durable storage.

An Actions secret is available to eligible workflows; it is not a value an
arbitrary cloud application can retrieve on demand. A deployment still needs
reviewed delivery to a private runtime secret source. Authorized workflows,
people able to control them, and runtime administrators are part of the trust
boundary, so "only the owner can access the key" is not an absolute guarantee.
Never send the provider key to PR/test workflows, public artifacts, or logs.
See [GitHub's secret documentation](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets).

The current unattended path already disables Keychain; GitHub secret storage
is not required merely to run without Keychain. The supported trigger is
still the macOS LaunchAgent. No Linux timer or cloud secret-delivery workflow
is implemented.

The production image excludes `.git`, whereas fresh observed issuance
verifies an actual clean checkout. Setting `STANSTOCK_CODE_REVISION` alone
does not satisfy that check. A future cloud design must preserve independent
revision proof, shared persistent state, one scheduler, provider rights,
paired backups, and real installation acceptance. A SQLite installation also
needs a validated migration to the production PostgreSQL profile.

The [deployment guide](https://github.com/vasilyevstan/stanstock/blob/main/docs/deployment.md#cloud-readiness-and-credentials)
explains the current boundary. Discussing a VM or moving a key is not
authorization to provision, migrate credentials, or replace working local
automation.

### Price and volume are different provenance claims

The reviewed Twelve Data source establishes split-adjusted price history for
price returns excluding dividends. Its currently documented behavior does not
prove that volume is adjusted on a compatible split basis.

StanStock does not infer that compatibility. Direction, volatility, drawdown,
and projections may calculate while turnover remains unavailable. In that
case a positive direction stays HOLD instead of becoming BUY.

The separately versioned v2 lane admits only purpose-qualified matched-mode
activity evidence. A fresh same-batch NVDA split control tests mode application;
it does not prove a universal volume contract. Failure withholds batch
liquidity and stops additional liquidity-only requests without erasing valid
split-adjusted research. Its `none` assets cannot shadow normal price history,
`LatestMarketData` or paper sources.

This reuses the same entitled provider and canonical acquisition mutex.
With `N` requested stocks, the bound is `2N+1` price requests plus at most two
catalog requests; the longer NVDA control replaces its short `none` request.
Normal quota reservation and spacing still apply. Completed output and valid
closed batches recover before credentials or quota. A disabled product
profile permits that recovery, not fresh v2 acquisition or issuance.

## Bounded admission

Each intake captures before provider work:

- the unchanged 100-name core;
- at most 20 owner-saved requests;
- permanent listing identity and owner/authorization state; and
- an issuance key.

SPY is acquired/reused separately and is not a stock candidate. Existing
qualified registered history is recovered before provider enablement,
credential resolution, or quota use. Missing candidates are bounded and keep
explicit pending/rejected/insufficient states.

Daily shortlist re-ranking is not automatic discovery of additional stocks.
The current interface does not change the captured intake or mutate My List.

The official [Market Movers endpoint](https://twelvedata.com/docs/llms/market-data/market-movers.md)
requires Pro (individual) or Venture (business) and above, not Basic. It costs
100 credits per request and returns at most 50 current-trading-day movers.
Its price filter is a lower bound, not a general price-range or liquidity
screen, and it has no historical target-date parameter.

Other bounded intake designs need separate owner approval, source/rights
review, captured target-safe evidence, and quota/recovery handling. The
catalog alone supplies identities, not price or liquidity screening. No
upgrade or new acquisition job is activated by the Opportunities layout.

## Manual research

```bash
uv run python manage.py daily --region us
```

With the product enabled:

- US daily is **always research-grade**;
- `--issuance-key` defaults to `manual`;
- the same key retries the same captured set;
- a new non-reserved key starts a deliberate same-target intake; and
- `scheduled` is reserved and rejected for manual use.

The generic `manage.py analyze` command is demo/research tooling, not the live
US or observed-reissue interface. It defaults to the generic demo provider,
default scoring configuration, and `code_revision()` (including its
`"working-tree"` fallback), and explicitly uses `issued_on_time=False`. No
provider/config/benchmark/revision option can turn it into observed issuance.

## Isolated native runtime

A working web server does not prove that scheduled research is current.
Development edits can trip the clean-revision guard while HTTP remains healthy.
Keep the native web process and its single refresh scheduler in a dedicated
clean clone, separate from development, pinned to a reviewed revision with its
own lockfile-synchronized environment. Do not weaken the guard or automatically
pull development changes into the running installation.

Source isolation must preserve the existing database, assets, backup location,
private environment, settings and provider/profile bindings. Establish those
identities before opening a candidate database or creating an asset store.
An old release-verification snapshot is historical evidence, not a durable
server launcher or permission to restore older data.

The [canonical cutover and rollback procedure](https://github.com/vasilyevstan/stanstock/blob/main/docs/operations.md#isolated-local-runtime)
requires a usable fallback, paired backup, canonical fencing and actual
quiescence. Verify the native process and loaded scheduler plus same-data,
same-cutoff reader behavior. A new withheld result where the baseline was
available is a regression; HTTP 200 is not enough. Rollback changes source and
process bindings against the same current data.

This reduces one failure class, not provider outages, host sleep or every dirty
checkout. It adds no recurring monitor, alert or automatic repair. Diagnose
the recorded failed stage rather than assume a provider quota error.

## Schedule

The reviewed macOS LaunchAgent runs at **03:30 Europe/Tallinn local time,
Tuesday through Saturday**:

```bash
.venv/bin/python manage.py launchd_refresh install --timezone Europe/Tallinn
.venv/bin/python manage.py launchd_refresh status
```

Installation verifies regular and early XNYS closes plus Tallinn/New York DST
behavior. A timezone change requires reinstallation. A late sleep/wake run
cannot backdate an issuance.
Confirm `status` reports the selected timezone and 03:30 Tuesday-Saturday
schedule, and that the machine timezone matches before relying on automation.

The private scheduler environment must point to the same database, asset
directory, owner, product profile/configuration, and serving profile as the web
process. Keychain fallback is disabled for unattended work. Keep credentials
and local paths out of documentation and logs.

The scheduled parent records independent market/intake/issuance, evaluation,
and portfolio children. It verifies child identity, membership, manifests,
physical checksums, calculation proof, and the exact one-analysis/five-row
output. Parent success is not accepted from a status field alone.

Refreshes created by the summary-enabled version additionally record a
separate model-outcome summary child. Older recorded parents retain their
original verification payload and do not imply a summary exists. Use
[Model-outcome summary recovery](#model-outcome-summary-recovery) for the
independent summary state or an explicit one-run reconstruction.

### Observed issuance

Fresh scheduled observed work requires:

- an eligible target window;
- current owner/display authorization;
- `research-product-v1` and its pinned configuration;
- `provider="twelve_data"` and SPY benchmark;
- a clean committed checkout;
- exact 40-hex `STANSTOCK_CODE_REVISION`; and
- proof before commit that evidence is cutoff-safe and issuance precedes the
  next regular XNYS session open.

An unsafe explicit observed request raises; it is not downgraded silently.
Only an exceptional direct service call to
`analyze_snapshot(..., issued_on_time=True, ...)` can request an observed
same-target reissue, after independently rebinding all production
provider/config/benchmark/revision/deadline gates. No reissue inherits another
version's on-time status.

The explicitly selected v2 path instead binds its own reviewed configuration
and an existing prospective v2 declaration, while retaining the same provider,
benchmark, clean-revision, cutoff and next-session-open safeguards. Declare
and inspect that version explicitly before its first acquisition:

```bash
uv run python manage.py forecast_scorecard --owner USER --product-version research-product-v2 --declare
uv run python manage.py forecast_scorecard --owner USER --product-version research-product-v2
```

The command's default remains v1. No declaration is replaced, reset or
backdated when selecting v2. These commands do not activate either paper
policy or the separate study.

### Optional paper-v2 capture

Select `--policy-version current-method-paper-6m-v2` on the existing
`paper_portfolio` command to inspect its separate terminal and path states.
Omitting the option retains paper v1. The policy's source identity stays v1
even if current research later adopts v2.

The native-only `scheduled_refresh --capture-paper` option is off by default.
Disabled invocations perform no paper imports or lookups; an opted-in but
unactivated invocation performs at most one exact activation lookup, without
capture jobs, locks, provider work or files. Existing committed capture
recovers before parent credentials and quota; a fresh capture uses retained,
verified sources after market work and acquires no additional quote.

Capture identity binds owner, policy, activation, session and originating job.
It does not rewrite old parent stages or enable the installed scheduler.
Never infer unattended capture coverage or activation from the presence of
the option. See the [forward and paper command procedure](https://github.com/vasilyevstan/stanstock/blob/main/docs/operations.md#forward-scorecard-and-paper-research).

## Recovery and status

A retry verifies already committed target work before provider checks or
quota:

- recorded parent and child jobs;
- captured owner/intake/issuance identity;
- immutable membership/admission state;
- exact catalog, stock, and SPY source assets;
- calculation/output manifests; and
- physical file checksums.

Conflicting completed runs are an integrity error. A saved pending candidate
does not block qualified core output, disappear from the denominator, or count
as analyzed. My List changes affect only a later intake.

Operational verification uses:

1. authenticated `/status` for health, jobs, admission, freshness, and
   verification;
2. `/opportunities` and stock detail for product/method/source/timing;
3. `/predictions` for one decision plus four advisory rows;
4. `/performance` for separated observed and retrospective evidence;
5. `launchd_refresh status` for trigger/timezone/profile;
6. `verify_assets` for file/checksum closure; and
7. private structured logs for exact child failure.

Ordinary HTTP GET performs no provider acquisition, calculation, replay, or
registration.

## Model-outcome summary recovery

The probability-first view uses a separate source-bound report, not a new
prediction or provider acquisition. With the application's private
environment configured, one existing run can be processed explicitly:

```bash
uv run python manage.py derive_price_frequencies --run '<analysis-run-uuid>'
uv run python manage.py derive_price_frequencies --run '<analysis-run-uuid>' --verify
```

Registration recovers an existing report before expensive replay, or
internally derives one from the original registered sources.
`--verify` re-derives and compares without writing. Neither operation
fetches a provider, accepts supplied statistics, changes a prediction, or
bulk-backfills history.

An old source run can be complete while its probability summary is absent.
Summary readiness is therefore reported separately. New refreshes have a
separately retryable summary stage; old recorded parent verification remains
unchanged. A later manual summary has its actual publication time and is
labelled as a reconstruction, not as an earlier scheduled probability.

## Read-only retrospective replay

```bash
uv run python manage.py replay_price_product \
  --run ANALYSIS_RUN_UUID \
  --all-selected \
  --format json \
  --output-file PRIVATE_NEW_REPORT_FILE
```

Replace the output placeholder with a new private file outside
`STANSTOCK_DATA_DIR`. Omit the option only when intentionally viewing a report
in a private terminal; stdout can contain source/listing details and must not
be copied into public logs or issues.

The caller selects either all recorded members or explicit listing UUIDs. The
CLI:

- reads immutable registered source evidence;
- contacts no provider and resolves no credentials;
- creates no jobs, assets, analyses, predictions, or study rows;
- cannot create observed evidence; and
- writes only to a new exclusive mode-0600 file outside
  `STANSTOCK_DATA_DIR` when `--output-file` is used.

## Registration

Study registration is neither a public management command nor a GET:

```python
register_price_product_study(run=run, store=store)
```

The parent-invoked service calculates all selected listings itself under the
frozen protocol. It accepts no caller-authored metrics and registers a
canonical private report for each source run. New source runs append reports;
same-run retries reuse evidence, while conflicting or duplicate identities
fail closed. The performance page only
reads and re-verifies registered evidence.

Replay execution revision, source-run revision, report generation time, and
actual registration availability are separate facts. A report becomes visible
only after source, physical-integrity and current-owner verification. An
installation without a registered report shows that absence explicitly.

## Backups and safe rollback

Database and registered assets are one recovery unit:

```bash
uv run python manage.py backup
uv run python manage.py restore BACKUP_BUNDLE.tar.gz --verify-only
uv run python manage.py restore BACKUP_BUNDLE.tar.gz --confirm RESTORE
```

Keep backups private and outside the data directory. Stop web/jobs before
restore. Verify paths, members, checksums, and database format before
destructive work.

Before a migration or schema change, create and verify a paired private
database-and-assets backup. Do not treat a database-only dump as a rollback
plan, or proceed when the paired backup cannot be verified.

A software rollback disables prospective serving/scheduling or redeploys a
compatible revision while preserving every immutable prediction, source,
membership, outcome, and study row. Do not reset successful jobs, rewrite old
definitions, or refetch just to make rollback look complete.

If provider retention rights end, disable acquisition/display immediately and
follow the documented rights-termination procedure for every database, asset,
backup, snapshot, replica, and external copy. Do not selectively mutate
immutable ledgers or restore a bundle that reintroduces prohibited data.

See the repository's [operations
manual](https://github.com/vasilyevstan/stanstock/blob/main/docs/operations.md)
and [source capability
record](https://github.com/vasilyevstan/stanstock/blob/main/docs/source-spike.md).
