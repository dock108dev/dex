# Local development

Dex has three separate entry points: the authenticated collection app, the
[original FastAPI app](ORIGINAL_APP.md), and the [lot watcher](legacy-watcher.md).
Their data stores do not synchronize. Use the authenticated app for accounts,
physical copies, collecting goals and Shopping.

## Requirements

Use Python 3.14 or 3.15 and uv on macOS or Linux. The checkout commands below use
3.15; an existing installation keeps its independently qualified runtime. JavaScript checks use Node.js 24
from `.nvmrc`. Windows process handling is unsupported. Run development commands
from the repository root.

The locked Pillow security fix builds from source. On macOS, install the Xcode
Command Line Tools and run `brew install jpeg-turbo webp freetype`. On Debian or
Ubuntu, install `g++ libjpeg-dev zlib1g-dev libwebp-dev libfreetype-dev` with apt.
Keep the codec libraries installed for the lifetime of the runtime. Then run

```sh
uv sync --locked --python 3.15 --extra dev
```

## Existing installations

An existing installation consists of a private data root and a compatible installed
Python runtime. Set their paths explicitly; do not initialize or reseed the root:

```sh
export DEX_APP_ROOT="/absolute/path/to/existing-dex-root"
export DEX_APP_PYTHON="/absolute/path/to/installed-runtime/bin/python"
"$DEX_APP_PYTHON" -I -m pokemon_hunter.beta.cli --root "$DEX_APP_ROOT" serve
```

Open [Dex](http://127.0.0.1:8011/) and use ordinary sign-in. Reuse an existing server
instead of starting a second one. A foreground server stops with Ctrl-C. The server
binds only to loopback and rejects foreign Host/Origin and forwarded headers.
Changing the checkout environment does not update an installed wheel.

For a private root under the checkout (such as `.local/customer`), use an installed interpreter.
Launching checkout code through `.venv` or `uv run` would put this root inside
that code's `PROJECT`; `beta/settings.py` refuses that layout. The installed
wheel's `PROJECT` is outside the checkout, so the established root remains valid.
Do not move, copy or reinitialize the collection to work around this guard.

### macOS launcher

`Dex.command` uses `DEX_APP_PYTHON`, or the ignored `.local/runtime/bin/python`
when no interpreter override is supplied. To configure an existing installed
runtime for double-click startup:

```sh
mkdir -p .local
ln -s "/absolute/path/to/installed-runtime" .local/runtime
```

Do not replace an existing runtime link casually. The link selects code, not data;
compatible updates need the backup procedure in [operations](operations.md).
Environment overrides must be available to the process launching `Dex.command`.
The helper uses `DEX_APP_ROOT`, defaulting to `.local/customer/`, and reuses a
listener on port 8011. Its listener test only detects an occupied port; it does not
verify that the process belongs to Dex or uses the selected root/runtime. Verify
the listener's command and root before relying on reuse. With no listener, it
refuses a missing installation and never seeds one.
Both the runtime link and default private root are excluded from Git.
The launcher clears inherited eBay credential/destination overrides so the installed
app reads its configured private `.env`. Direct CLI startup keeps normal environment
precedence.

### Storage and capabilities

Keep the database, authentication secret, photos, configuration and independent
accounting private. Do not run initialization, import, migration or capability
enablement merely to start an existing installation. Historical marker names such
as `B1_ISOLATED` and `B2_ISOLATED` are persisted capability contracts; their names
do not identify a personal collection as a test fixture. Startup checks private
permissions and enabled capabilities. See [recovery and backups](operations.md).

## Engineering fixtures

A fresh checkout contains code and public inputs, without a personal collection or
login. For an explicitly synthetic development instance, choose a new directory
outside the checkout. The initializer refuses an existing directory.

```sh
export DEX_DEMO_ROOT="$HOME/.local/share/dex/synthetic"
uv run --no-sync python -m pokemon_hunter.beta.synthetic --output "$DEX_DEMO_ROOT"
uv run --no-sync python -m pokemon_hunter.beta.cli --root "$DEX_DEMO_ROOT" serve
```

Port 8011 must be free. Generated passwords are in the new root's private
`credentials.json`. Photo entry is manual; reference coverage may be absent.
Later launches use only `serve`. Never substitute fixture state for an existing
user's collection.

The lower-level CLI can initialize a new root from an explicit inventory copy and
provision an owner through a private terminal. Inspect its arguments before use:

```sh
uv run --no-sync python -m pokemon_hunter.beta.cli --help
```

`scripts/init_local.py` initializes the separate [original app](ORIGINAL_APP.md),
not the authenticated collection app.

## Configuration

| Setting | Purpose |
| --- | --- |
| `DEX_PROFILE` | `local` by default; `staging` selects PostgreSQL/HTTPS settings |
| `DEX_B1_ROOT` | Private root set by the local CLI |
| `DEX_GRADING_ENABLED` | Set to `1` at process startup to enable the graded experience; absent or any other value keeps it off. Existing grading data and saved scenarios remain stored. |
| `ollama.json` | Optional owner-only listing-text gateway configuration; see [listing interpretation](hunts.md#local-text-adapter-and-listing-review) |
| `scan-config.json` | Photo admission and retained historical settings; see [photo entry](photo-entry.md) |
| `hunter-policy.json` | Owner-selected ordinary Hunter policy marker; use Hunter's Usage settings |
| `EBAY_CLIENT_ID`, `EBAY_CLIENT_SECRET` | eBay credentials; nonempty process values override `.env` |
| `EBAY_DELIVERY_POSTAL_CODE` | Optional delivery destination override |
| `config/settings.yaml` | eBay environment, marketplace, destination and watcher bounds |

Use [.env.example](../.env.example) and
[settings.example.yaml](../config/settings.example.yaml). Keep local secrets private
and untracked. The authenticated app reads only allowlisted eBay keys from `.env`;
no recognition credentials are consumed. Missing optional eBay
settings use model defaults; malformed existing settings fail.

The eBay configuration directory is Django's `PROJECT`, independently of the data
root and working directory. For source launches it is the checkout; an installed
wheel derives it above the package directory. See `beta/settings.py` and
`beta/ebay_hunts.py`. Do not assume checkout settings configure an installed server.
Restart after process environment changes. Readiness is a local configuration check,
not proof of provider access or remaining quota.

## Testing

Choose focused tests for the changed behavior:

```sh
uv run --no-sync ruff check .
uv run --no-sync ruff format --check .
uv run --no-sync pytest -q tests/test_b2.py tests/test_filtered_goals.py
```

For browser and renderer changes or an explicit full-suite run, use Node 24 and
the `ci` extra for Playwright. Install their dependencies before running those checks.

```sh
uv sync --locked --extra dev --extra ci
npm ci --ignore-scripts --no-audit --no-fund
uv run --no-sync playwright install chromium
uv run --no-sync python scripts/ci/source.py
uv run --no-sync pytest -q --disable-socket --allow-unix-socket
```

Tests use disposable state and controlled providers. See [CI](CI.md) for the
hosted smoke suite and local checks for browser, performance and PostgreSQL changes.

## Maintenance conventions

Ruff uses a 110-character line setting and E4/E7/E9/F/I checks. Split by responsibility,
not equal-sized chunks. Python files above 500 physical lines warrant review;
above 1,000 require extraction or a concrete cohesion constraint. JavaScript/styles
use 300/600 and templates 250/500. Tests follow their language role. Count readable
blanks/comments; exclude generated data, locks and fixed consumer artifacts.

Templates and assets live under `src/pokemon_hunter/beta/`; `web/` serves the
original app. Preserve the `collection-base.css` then `collection-browse.css`
cascade. Client renderers do not own account, possession or price policy.

`bulk_formats.py` parses input; `bulk_input.py` resolves account/catalog identity.
Photo processing and journal ownership are described once under
[photo service boundaries](#photo-service-boundaries). Keep Stop, authorization
and journals explicit when extracting.

`discovery_contracts.py` defines checked input and ephemeral run types without
account storage or worker activity. `discovery.py` retains the compatible exports
and the orchestrator's lock/admission/Stop lifetime. `hunter_lot_parser.py` owns
bounded seller-text/quantity interpretation; `hunter_lots.py` owns reauthorized
review leases, corrections and current-reference arithmetic. Parser limits and
the existing `hunter_lots.parse` import remain available to callers.

The discovery orchestrator keeps account checks, consumed-attempt journals,
deadline dispatch and final publication together because Stop must synchronize
with those phases. Hunter review projection stays with its checked lease and
comparison adapters; splitting its individual result fields would hide the
revalidation boundary. Photo jobs similarly retain transactional lease/journal
sequencing, with image processing and journal storage separate.

The 1,090-line `discovery.py` retains that lifecycle boundary and compatible
dispatch/lease exports used by listing checks, Hunter and automatic lot Hunts.
Transport, contracts, catalog reads, comparison and lot valuation already have
separate owners. Further splitting the synchronized transitions would spread
their shared lock and cancellation state across modules. The 686-line
`static/discovery.js` likewise owns one page's request, polling, recovery and
navigation lifecycle; display, value rendering and catalog exploration are
separate assets. Keep its closure-scoped authority and pending-request state
together rather than duplicating them in forwarding modules. Reassess these
retentions if either module gains another independent responsibility.

Private V2 reads share `account_read_context.py` for the verified actor, snapshot,
revision selectors, final revalidation and bounded payload links. Goal summary,
item and source queries live in `account_read_goal_queries.py`; the existing
`account_read_goals.py` still owns preparation/incremental refresh. Both query
families depend on the shared context, never on one another. Existing
`account_read_queries` exports and route bindings remain compatible.

Catalog membership and bounded private resources share group/scope predicates and
resource fallbacks in `account_read_queries.py`. Keep those SQL constraints together;
extract independent domains rather than forwarding individual fields through tiny
modules. Shared context owns authorization and revision checks for every read.

Snapshot tooling separates execution from `tcgcsv_capture_contract.py`,
`tcgcsv_capture_history.py` and `tcgcsv_capture_transport.py`. Execution retains the
installation lock through reservation, dispatch and terminal accounting. Pilot,
batch and cadence tests share non-collected `tcgcsv_capture_helpers.py` fixtures.
The Hunter browser runner separates process ownership from `hunter_ui_journey.py`;
the ordered journey retains one browser context, held responses and final cleanup.

Packaging selects runtime inputs in `pyproject.toml`; `runtime_data.py` resolves
source and installed layouts. Keep credentials, personal state and removable prices
out of Git. Generated checks belong in ignored `reports/`; maintained instructions
must work without local notes or generated evidence. Specialized acquisition and
runtime-transition operators remain bound to private reviewed installations; they
are not general setup commands.

## Private price snapshots

See [snapshot contracts and lifecycle](price-snapshots.md) for source admission,
activation, expiry and withdrawal. Import performs no acquisition; some current-price
reads prune managed files. [Operations](operations.md#snapshot-retention-and-backups)
describes backup exclusions and independent revocation/accounting state.


## Photo service boundaries

`photo_batch_journal.py` owns durable journal I/O and reservation projection;
`photo_batches.py` re-exports its existing public functions. Journal reads create
no files. Locking, fsync and unsettled-attempt charging remain independent of
recoverable database state.

The photo coordinator retains admission, Stop, publication, deletion and receipt
sequencing because those transitions share revision checks, leases and transaction
ordering. Its independent image processing, matching, addition planning and journal
storage are separate modules. Keep transaction bodies together when refactoring.

Photo lifecycle, provider-neutral photo contracts and confirmation/report tests live in
`test_photo_batches.py`, `test_photo_contracts.py` and `test_photo_confirmation.py`.
Their synthetic fixtures are in non-collected `tests/photo_batch_helpers.py`.

## Complete successor qualification

Use a separately built wheel and fresh noneditable environments for complete release
qualification. Do not replace `.local/runtime` merely to test checkout changes.
Separate qualification environments from the proposed immutable customer runtime
and retain the existing root, credentials and independent accounting. Follow
[runtime updates and recovery](operations.md#runtime-updates-and-recovery).
Explicit migration/read preparation and compatible rollback
are required; ordinary launch remains free of those mutations.

Hunter package verification enumerates installed application members on each check.
Unchanged file identities may reuse their content hashes; changed identities must be
rehashable regular files, with before/after verification and symlink rejection. This
optimization grants no new acquisition authority and does not cache seller or price data.
