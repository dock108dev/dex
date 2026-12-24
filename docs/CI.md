# Continuous integration and testing

The [Tests workflow](../.github/workflows/tests.yml) runs one **Beta smoke** job
on pushes to `main` and on manual dispatch. It uses Ubuntu 24.04 and the single
Python version in `.python-version` (currently 3.15). New runs supersede earlier
runs on the same ref. The job has a five-minute limit.

| Check | What it verifies |
| --- | --- |
| Ruff | Source lint and formatting |
| Collection and Shopping regressions | Session and collection writes, Shopping search and return state, native lot-guide dates, prepared snapshot decoding, and reuse of stopped results without acquisition |
| Fresh wheel smoke | Packaged modules and catalog assets, JPEG/PNG/WebP support, a locked installation, ordinary local startup and public and signed-in HTTP requests against disposable SQLite state |

The workflow lists the test modules directly. The same set runs for every push,
including lockfile-only changes. Pytest blocks external connections, and installed
smoke uses a disposable home and data root with its own network guard. GitHub's
step logs contain the results for the tested commit. CodeQL, secret scanning and
Dependabot provide separate repository-level checks.

## Local checks

Install the [native build dependencies](local-development.md#requirements) first.
Choose the tests for the behavior you changed. The default development tools can
run the hosted regression set without installing a browser.

```sh
uv sync --locked --extra dev
uv run --no-sync ruff check .
uv run --no-sync ruff format --check .
uv run --no-sync pytest -q --disable-socket --allow-unix-socket tests/test_b2.py
```

For an affected browser journey, renderer change or explicit full-suite run, use
Node 24 and add the Playwright extra. Use `playwright install --with-deps chromium`
when Linux also needs the browser's system dependencies.

```sh
uv sync --locked --extra dev --extra ci
npm ci --ignore-scripts --no-audit --no-fund
uv run --no-sync playwright install chromium
uv run --no-sync python scripts/ci/source.py
uv run --no-sync pytest -q --disable-socket --allow-unix-socket
```

Use `scripts/ci/browser.py` for a disposable Chromium journey and `scripts/ci/staging.py`
for changes to the optional PostgreSQL profile. The browser runner blocks marketplace
acquisition. The staging runner requires an explicitly selected disposable database.
Run the performance suites below when a change needs timing or scale evidence.

## Beta installation

For an installation, use the smoke result for the exact source commit and check the
changed flow on the Mac that runs Dex. See [runtime updates and recovery](operations.md#runtime-updates-and-recovery)
for protected state, migration and rollback. Hosted smoke uses authored disposable
data. Market results and installed behavior require separate observations.

## Browsing performance qualification

Measure startup, restart navigation and warm interactions separately. Use at least
20 comparable samples for p95, include worst cases, and retain fixed full-size and
2× test datasets. Account isolation, exact counts, unknown quantities, archived
ownership, revision invalidation, interruption and recovery must remain correct.
Use disposable fixtures and blocked providers; do not benchmark by reducing the
real catalog or moving request work into unmeasured startup. Performance suites
are in `tests/test_catalog_read_performance.py`, `tests/test_account_read_performance.py`
and `tests/test_perf04_*.py`. Their filenames are stable test entry points.

## Performance budgets

These are fixed implementation budgets, not passing measurements. Qualify on the
full existing catalog and machine, plus isolated full-size and 2× scale regression
cases. Do not raise the budgets to match optimized results. Milliseconds below are
p95 with at least 20 comparable samples; record worst case and all failures too.
Startup/repair with fewer samples reports every observation without a percentile.

| Boundary | Budget | Rationale / accounting |
| --- | ---: | --- |
| Spawn to browsing-ready with valid prepared state | 2,000 ms | Bounded import/manifest checks; no hidden full rebuild |
| First usable cards after restart navigation | 1,000 ms | Existing accepted product target, including cold client assets and correct primary actions |
| Ordinary search/filter/page/detail action to usable result | 300 ms | Existing accepted target; includes debounce, request, parse and render |
| Ordinary local API including authorization and serialization | 180 ms | Leaves 120 ms for dispatch, local transfer and client work |
| SQL execute plus fetch per ordinary API | 40 ms, at most 20 queries | Includes both authorization checks and exact counts; no N+1 per tile |
| Decoding/ownership composition per ordinary API | 80 ms | Typed shared rows plus selected account overlay; no full catalog or journal decoding |
| Serialization/adapter/other server work | 60 ms | Completes the 180 ms server allocation |
| Client scheduling/debounce plus loopback transfer | 50 ms | Avoid artificial long search delays and waterfalls |
| JSON parse, DOM update and next paint | 70 ms | Completes 300 ms action budget; correct text/actions, not skeleton only |
| Default page/detail primary JSON, uncompressed | 128 KiB | Bounds parse/transfer; child/history/evidence overflow is separately paged |
| Context or filter-options page JSON | 32 KiB | No all-copy bootstrap; complete options via explicit continuation |
| First navigation total local HTML/CSS/JS/primary JSON | 512 KiB | Allows current assets with bounded primary data; excludes remote art |
| Expanded groups per API | 100 maximum | Page cap; SQL membership/count work stays in indexed typed rows |
| Full catalog preparation, explicit maintenance | 30,000 ms | Separate measured repair/publication task, never concealed in startup or GET |
| Incremental account overlay preparation for ordinary edit | 200 ms | Affected identities only; imports/source replacement separately measured |
| Invalid/missing state recognition at startup | 2,000 ms | Fail observably within startup budget; no stale success |

Measure SQLite VM work/query plans and rows fetched as well as query count. Reject
ordinary reads that fetch/decode all printings or replay all operations, even with
few queries. Exact counts may traverse compact posting IDs inside SQL; no claim
of constant-time arbitrary search is implied. Require the time/scale gates for
common-character queries, variant combinations and deep pages. If those fail,
optimize indexes/materialized counts before broadening the accepted scope.

Remote art is not on the primary critical path. Report first visible art, failures
and completed/failed image counts separately; reserve layout dimensions. The 1-second
restart-navigation target is separate from the 2-second startup target: do not add
the latter to the former and call a 3-second navigation a pass.

## Verification coverage and limits

Qualification belongs to exact source, test, dependency and environment inputs.
Keep failed samples and their dispositions alongside later focused follow-ups;
a subsequent pass does not change a failed hosted job into success. If a
timing-only miss recurs, retain request-level phase attribution under the original
budgets before changing code or repeating a wider suite.

A clean or committed checkout is not an installed update. See
[runtime updates](operations.md#runtime-updates-and-recovery) and
[interface review](UI_DESIGN.md#review-scope-and-known-limitations) for those
separate boundaries. Dated candidate results and local investigation notes are
operator records, not prerequisites for using a fresh checkout.

## Integrated Shopping decision qualification

Run the ordinary Chromium journey and private snapshot volume checks with the locked test environment. Both create disposable state. The browser test replaces the marketplace transport, submits a real Shopping search through the local server, and intercepts the seller tab. The volume check independently measures the source-validation work inside a decision. Both sizes retain the raw samples in `reports/shop-17-prepared/`. The browser case uses the two-source release at 7,653 or 15,306 observations. Preserve previous reports before repeating a series.

Keyboard-driven phase measurements start in the browser's capture-phase Enter
handler, before the application handles that input. Arming the probe and delivering
the key through Playwright happen beforehand; their elapsed time is recorded as
`input.driver_wait_ms`, separately from product latency. The action timestamp and
input metadata survive navigation. Browser scheduling, transfer, parsing and two
animation-frame opportunities still count, with the same budgets and 20 samples.
The seller-tab return retains its explicit close/return boundary.

Automatic lot parsing, alternative-price composition and valuation use the same
composition timing field as manual comparison. Catalog lookup and initial price
loading happen before those spans; valuation includes its immediate evidence
validation, while final publication checks remain outside. The unchanged total
response budget still includes every phase.

Search-start records also include `hunt_context_ms`, `hunt_policy_ms`,
`hunt_journal_ms`, `hunt_bind_ms` and `hunt_launch_ms`. These nested spans locate
pauses in scope validation, policy preflight, durable progress, policy capture
and worker launch. They are not deducted from `other_ms` or total response time.
Policy preflight reads authority and remaining headroom together under one lock;
it reserves no usage, and binding and dispatch retain their independent checks.

```sh
uv run --no-sync pytest -q tests/test_shop17_journey.py tests/test_shop17_snapshot_volume.py --disable-socket --allow-unix-socket
```

Retained local qualification reports apply only to their recorded source, runtime and
inputs. Historical failed samples and release holds remain independent of later passing
runs. Packaging, hosted verification, installation and [owner review](operations.md#shopping-owner-review-after-delivery)
are separate checkpoints. Local handoff notes are not prerequisites for a clean checkout.

For routine cleanup, select affected test modules; no dependency-aware selector is
configured. Include changed/new tests and callers of shared schema, authority and lease
code. Reuse retained results only after checking source, tests, lockfiles and environment.
Run new measurements in a disposable working directory or preserve previous reports
before running tests that write fixed report paths. A selected pass is not full release
qualification.

The following reviewed cases protect the Shopping boundaries; other cases and the
complete suite are outside this focused test-value review:

| Behavior | Tests | Defect detected and boundary | Disposition |
| --- | --- | --- | --- |
| Reject conflicting schema versions | `test_shop12_indexed.py::test_schema_checks_reject_multiple_markers` | Standalone and actual indexed reads must reject extra account/catalog markers in disposable SQLite | Strengthened; account cases reproduced the prior defect |
| Preserve ambiguity and seller quantities | `test_shop14_contents.py` | Exact quantities, conflict reasons, complete families and source evidence prevent claims becoming confirmed contents; parser fixtures only | Strengthened formerly redundant uncertainty assertion |
| Reconcile lost responses without redispatch | `test_shop12_recovery.py` | Same-session handles, concurrent submission and admission failure cannot replay acquisition; controlled transport | Keep |
| Recheck value and original authority | `test_shop15_assessment.py` | Independent cent-by-cent arithmetic oracle and interleaved source withdrawal, expiry, changed review and Stop reject stale ceilings; fabricated admitted references | Keep |
| Summary interpretation remains distinct from full seller details | `test_feedback_repair.py`, `test_lv04_integration.py` | Forty summaries can be interpreted locally while only two receive full seller details; exact authored quantities, five sends, and withdrawal/Stop/session rejection; controlled provider and authored prices | Keep; summary availability alone cannot establish identified contents or value |
| Infer original numbered finishes without inventing seller claims | `test_listing_sections.py`, `test_lv02_variant_selection.py` | An unambiguous catalog finish carries inference evidence; conflicting language/edition and generic seller prose cannot resolve exact variants | Updated positive inference case while retaining ambiguity checks |
| Retain withdrawn sources across late Hunt results | `test_lv06_browser.py`, `test_shop02_discovery_ui.py` | Source checks continue during acquisition; late result rendering cannot restore a withdrawn value, while bounded read recovery remains usable; controlled transport | Repaired lifecycle handling and retained withdrawal, timeout and recovery checks |
| Preserve saved-goal return links with the full Shopping filter state | `test_cx07_navigation.py`, `test_shop13_browser_performance.py` | Accepted Shopping fields fit the bounded return parser; unknown/duplicate fields and external destinations remain rejected | Replaced the older generic field cap with Shopping's existing allowed-field count |
| Exercise compact Shopping rows through their disclosures | `test_lv06_browser.py`, `test_shop12_browser.py`, `test_shop13_browser_performance.py`, `test_shop14_browser.py`, `test_shop15_performance.py`, `test_shop16_return.py`, `test_shop17_journey.py` | Open seller contents and cost evidence before inspecting details; verify retained budget inputs, keyboard navigation and local-only filtering; authored browser state | Updated selectors and copy without changing catalog sizes, samples or latency budgets |
| Verify installed members despite matching size/mtime | `test_lv08_package_identity.py` | Changed bytes, added/removed members, linked files/directories and mutation during hashing cannot reuse a stale package identity; disposable files | Keep |
| Revalidate only contributing references | `test_lv08_reference_scope.py` | Changed or removed snapshot and legacy amounts reject publication; empty contributing sets avoid hashing/reloading unrelated records; scoped selection is restored, no provider | Strengthened while preserving final evidence checks |
| Reuse release mappings only within the current read | `test_shop12_indexed.py` | Repeated projections share catalog release dates inside one authorized snapshot; caller edits cannot alter the retained mapping, and a new request reads again | Scoped reuse; no price or seller-assessment cache |

These checks do not establish current market prices, live provider behavior or customer
usability. Rendered review of changed source remains separate from source inspection;
use the actual customer installation only after authorized delivery.

## Artifact and transition qualification

For a runtime or schema transition, qualify the selected wheel in a noneditable
environment matching the intended installation. Required distribution members include the automatic Hunt,
shared valuation/preparation modules and `discovery-values.js`. Use exact wheel,
application-member, lockfile and asset hashes; an rc label alone is insufficient.
Existing full-size/2× suites and fixed budgets remain unchanged. Preserve failed
and interrupted runs separately; passing repairs do not rewrite historical samples.

`scripts/qualify_lv08_compatibility.py --previous-python PREVIOUS --candidate-python CANDIDATE --report REPORT`
creates only generated disposable state and blocks external networking. It rehearses
previous-runtime preparation, successor transition, unsupported-reader rejection,
append-only policy binding with spent capacity, derived-only rollback and re-upgrade.
It has no customer-root option. Retain exact outcomes with the operator's release
records alongside the hosted smoke result. The transition rehearsal uses disposable
state, before the protected update on the actual installation.
