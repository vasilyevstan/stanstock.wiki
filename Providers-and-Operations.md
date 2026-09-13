# Providers and Operations

StanStock is usable without any live source. Synthetic demo data is the
default; every live source is separately gated.

## Provider status

| Source | Released verdict | Current boundary |
|---|---|---|
| `synthetic_demo` | Built in | Default, deterministic, visibly synthetic |
| Twelve Data | `CONDITIONAL_GO` | Private bounded US prices only; explicit account-rights activation; no redistribution |
| SEC EDGAR | `GO` subject to local preflight | US filings/facts with identifying User-Agent and fair-access controls |
| ECB Data Portal EXR | `GO` | Bounded SDMX adapter/probe; no released scheduled live FX ingestion |
| filings.xbrl.org | `CONDITIONAL_GO` | Bounded index/xBRL-JSON adapter/probe; no released European ingestion workflow |
| Stooq | `NO_GO` | No access-control bypass; automation/retention rights were not verified |
| European live equity prices | Deferred | No approved provider |

Provider terms and behavior can change. The source probe records current
runtime classifications but does not grant rights or enable a provider.
Capability verdicts are engineering gates, not legal-entitlement findings.

## Demo operations

```bash
uv run python manage.py seed_demo
uv run python manage.py refresh_demo
```

Both commands are synthetic-only. `refresh_demo` validates its target against
an observed synthetic benchmark session and uses the same target-job
idempotency pattern as scheduled work.

## Optional US workflow

The high-level sequence is:

1. Store the key in an approved private secret source for manual use.
2. Run `source_spike`.
3. Confirm that the account rights cover the intended private use.
4. Explicitly enable the provider.
5. Run one manual `daily --region us`.
6. Verify jobs, assets, analyses, predictions, and provider status locally.
7. Prepare the schedule's private project-root `.env` as described below;
   only then install the local schedule.

Example commands, without a credential value:

```bash
uv run python manage.py store_twelve_data_key
uv run python manage.py store_twelve_data_key --status
uv run python manage.py source_spike
uv run python manage.py configure_twelve_data \
  --enable \
  --plan basic \
  --confirm PERSONAL_SINGLE_USER_NONCOMMERCIAL_AUTHORIZED
uv run python manage.py daily --region us
```

The interactive Keychain commands support manual use. The unattended
LaunchAgent explicitly disables Keychain fallback, so a key stored only in
Keychain is not sufficient for the schedule. Its scheduled Twelve Data child
requires `TWELVE_DATA_API_KEY` in the private project-root `.env` described
below.

Basic mode is restricted to one active StanStock user recorded during an
explicit personal, non-commercial, non-redistributed attestation. Other plans
require the separate internal-display confirmation. The owner must verify
current account terms; the application guard is not legal advice.

The curated workflow uses 100 US common-stock symbols plus one SPY request.
SPY is fetched once and the same immutable series supports benchmark evidence
and the investable ETF listing. The local Basic budget is 8 credits/minute and
800/day; a full configured market run is approximately 103 credits. StanStock
cannot see credits consumed by another application on the same account.

## SEC workflow

SEC EDGAR needs no API key, but automated requests must carry a private
identifying application/contact value in `SEC_USER_AGENT`.

```bash
uv run python manage.py source_spike \
  --skip twelve_data,stooq,filings_xbrl_org,ecb
uv run python manage.py configure_sec --enable
uv run python manage.py fetch_sec_mapping
uv run python manage.py sync_sec_fundamentals --target-date YYYY-MM-DD
```

Do not put the identifying contact value in Git, command examples, screenshots,
job metadata, or logs. Enable SEC only after the bounded preflight succeeds
from the actual runtime network.

The ingestion preserves official mapping, current and historical submissions,
Companyfacts, filing boundaries, revisions, and current SIC snapshots before
normalization. Provider/network failure remains an explicit job failure; it is
not interpreted as a company having no fundamentals.

## Daily local schedule

The supported macOS LaunchAgent invokes one recoverable refresh at **03:30
local time, Tuesday through Saturday**.

Before installation, create the ignored `.env` in the project root. It must be
owned by the current user and have mode `0600` (for example, `chmod 600 .env`);
the installer rejects a missing file, a different owner, or any group/other
access. Define the scheduled credentials with private values:

```dotenv
TWELVE_DATA_API_KEY=<private-api-key>
# Required only when scheduled SEC ingestion is enabled:
SEC_USER_AGENT=<identifying-application-and-monitored-contact>
```

`TWELVE_DATA_API_KEY` is required for the scheduled Twelve Data child.
`SEC_USER_AGENT` is required when scheduled SEC ingestion is enabled. The
entrypoint loads this file before Django settings and explicitly disables
unattended Keychain fallback, so a key stored only in Keychain cannot service
the schedule. Keep the populated file out of Git, screenshots, and logs.

The LaunchAgent runs `.venv` directly on the host. Its database and data
settings must therefore match that direct runtime: configure a host-reachable
`DATABASE_URL` or `STANSTOCK_SQLITE_PATH` and a host-valid
`STANSTOCK_DATA_DIR`. Do not blindly copy container-only `/app/...` paths from
Compose into this file.

After those prerequisites, install and inspect the schedule:

```bash
.venv/bin/python manage.py launchd_refresh install
.venv/bin/python manage.py launchd_refresh status
```

Installation checks more than a year of regular/early XNYS closes and
US/local DST transitions. Every scheduled invocation must satisfy:

```text
XNYS close + provider publication delay <= 03:30 local < next XNYS open
```

An unsafe timezone blocks installation rather than moving the selected time.
A timezone change blocks runtime until reinstall. A late sleep/wake invocation
cannot manufacture an observed call.

At this release, `Europe/Tallinn` passes the same 400-day validation, including
local and New York DST changes plus regular and early XNYS closes. This is not
a universal claim that 03:30 is safe in every timezone: installation validates
the machine's own IANA timezone and refuses an unsafe zone.

The scheduled checkout must be clean and committed so observed predictions
record an exact 40-character revision. A separate clean runtime checkout can
share the same configured SQLite database and asset directory when the
development checkout is intentionally dirty.

The aggregate refresh records independently recoverable children:

1. enabled SEC ingestion;
2. market retrieval, universe snapshot, analysis, and prediction;
3. provider/maturity-filtered outcome evaluation; and
4. immutable portfolio snapshots for the resolved XNYS session.

A retry recovers completed children before resolving credentials or spending
quota. A failed enabled SEC stage blocks analysis rather than presenting stale
facts as current. Evaluation and portfolio snapshots are attempted
independently after market success.

The scheduled market child binds `us-price-baseline-v2` and
`us-price-medium-v1`; when SEC is enabled it also binds `us-sec-long-v2`.
Short v1/v3, medium v2, and long v1/v3/v4 remain unscheduled.

### Remove the local schedule

Remove the LaunchAgent without deleting historical logs or job evidence:

```bash
.venv/bin/python manage.py launchd_refresh uninstall
```

## Did data actually arrive?

Use several local signals; do not rely on a provider dashboard alone.

1. Open authenticated `/status` and check provider state, recent target-date
   jobs, asset-store status, prediction counts, latest analyses, and
   unresolved failures.
2. Run:

   ```bash
   .venv/bin/python manage.py launchd_refresh status
   ```

   Confirm the job is installed and loaded, the actual trigger is 03:30
   Tuesday-Saturday, and the recorded timezone still matches the machine.
3. Run the bounded provider probe when testing access:

   ```bash
   uv run python manage.py source_spike
   ```

   Run it only when deliberately testing external access: it contacts each
   unskipped source and can consume one Twelve Data credit. A successful probe
   does not enable the provider or prove display rights.
4. Verify every registered immutable asset:

   ```bash
   uv run python manage.py verify_assets
   ```

   A missing file or checksum mismatch is a failure.
5. Inspect the latest `JobRun` state. `success`, `skipped`, `no_data`,
   `failed`, and `running` have distinct meanings. A repeated successful target
   should be skipped without another provider request.
6. Open the affected stock detail and `/predictions`; confirm the expected
   target date, provider, source asset, configuration, code revision,
   `generated_at`, `data_cutoff`, universe grade, and issuance status.
7. Review the private structured logs for the exact child failure. Common
   causes of no provider traffic are: already-completed target recovery, dirty
   scheduled checkout, disabled provider, unavailable non-interactive
   credential source, quota refusal, holiday/no eligible session, missed
   on-time deadline, or an upstream SEC-stage failure.

Never solve a missing-request symptom by bypassing the clean-revision,
deadline, entitlement, quota, SEC, provenance, or asset-checksum gates.

## Job states and retries

Jobs are keyed by job, region, target date, and attempt. One successful target
cannot execute twice.

| State | Meaning |
|---|---|
| `success` | Required work completed; do not repeat it |
| `skipped` | Already complete or intentionally ineligible |
| `no_data` | No usable source data; a later retry may be valid |
| `failed` | Explicit failure recorded |
| `running` | Active attempt; a stale row is failed by the next lock holder |

Historical `--target-date` catch-up is research-grade. `manage.py analyze` is
always research tooling and explicitly uses `issued_on_time=False`; changing
provider/config flags cannot make it an observed issuance path.

## Backup, restore, and provider termination

Backups contain the database and every registered asset:

```bash
uv run python manage.py backup
uv run python manage.py restore BACKUP_BUNDLE.tar.gz --verify-only
uv run python manage.py restore BACKUP_BUNDLE.tar.gz --confirm RESTORE
```

Stop web/job processes before restore. Restore rejects path traversal,
symbolic links, missing/unlisted members, size/checksum mismatches, and wrong
database format. PostgreSQL restore is fail-fast and single-transaction.

If Twelve Data rights end, disabling the provider is not enough. Immutable
assets can be referenced by analyses, predictions, outcomes, and backups, so
the supported process is a full StanStock installation reset covering the
database, data assets, backups, snapshots, and replicas after the key is
revoked/removed. Selective purging is intentionally unsupported.

Disable new provider work immediately before that reset:

```bash
uv run python manage.py configure_twelve_data --disable
```

See the repository's
[operations manual](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/operations.md)
and
[source capability record](https://github.com/vasilyevstan/stanstock/blob/0b98e9af062cd7749f4d40e284c70330b9c1ff97/docs/source-spike.md).
