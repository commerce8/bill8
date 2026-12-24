# AGENTS.md - Bill8 Operating Rules

> Binding for all AI agent work opened in the `bill8/` repo. Inherits the
> platform rules from the aggregation root `../AGENTS.md` (the canonical
> file); this file carries the shared digest below plus the bill8-specific
> facts and invariants. Nothing here loosens a platform rule.


## Identity and kind

- Domain unit: **vertical**. GitHub org: `commerce8`.
- Group version: `VERSION` = `1.0.0` (group `CHANGELOG.md` carried).
- Platform facade: `sentin8` git tag `sdk-v1.0.6`. Group facade: `bill8-sdk`,
  current tag `bill8-v1.0.1`.
- Registry: `catalog.json` (group root). No `vertical-registry.json`;
  registration sections come from the binaries' `--print-registration`.

## Repository map

| Repo | Role |
|---|---|
| `bill8-sdk/` | Facade SDK workspace (`bill8::…` namespace) |
| `bill8-billing/` `bill8-ledger/` `bill8-payments/` `bill8-reporting/` `bill8-risk/` `bill8-webhooks/` | Service repos (`bill8:{service}` in `catalog.json`) |
| `bill8-checkout/` `bill8-merchant/` `bill8-portal/` `bill8-admin/` | Flutter apps (also registered service-type surfaces: `catalog.json` carries `bill8:checkout` etc. as app-backed services) |
| `bill8-site/` | Public site (site-engine harvested) |
| `app-listing/` fragments | Each app repo carries `service-registration.json` with an `apps` fragment |

Note: `catalog.json` registers `bill8:checkout` and `bill8:merchants` as
service types alongside the pure backend services - the checkout/merchant/
portal/admin repos ship both a web app and their registration fragments.

## Build, run, and enroll

- Group make targets: `help`, `build` (`build-sdk` -> `build-services`),
  `test`, `test-openapi`, `clean`, `enroll`, `status`, `start`, `stop`.
- Compile only via make targets; stamped builds (`SENTIN8_BUILD_PROFILE`,
  `SENTIN8_GIT_SHA`); no direct `cargo` calls.
- App repos build through the shared `sentin8/sentin8-flutter` package
  (`path: ../../sentin8/sentin8-flutter` intra-tree reference); apps never
  call backends directly - always `Bff8ApiClient` through Sentin8:BFF.
- Dependencies: `sentin8` git tag `sdk-v1.0.6`, `bill8` git tag
  `bill8-v1.0.1` - tags only, never path deps or `[patch]` overrides.

## Registration contract

- `catalog.json`: one entry per service (`service_type`, `binary`,
  `database_env_vars` = `BILL8_{SERVICE}_DATABASE_URL`).
- `service-registration.json` per repo (identity/metadata; apps carry an
  `apps` fragment with `slug`, `web_dir`, `listing.backend_url`);
  scopes/triggers/schedules/SQL/roles/grants/policies/admin UI/OpenAPI from
  each binary's `--print-registration`, applied by `vertical init` +
  `vertical enroll`.
- Per-service PostgreSQL role (`bill8_{service}_service`), database `bill8`,
  `bypass_rls: false`.

## Testing

- No e2e suite exists yet. When one lands it must be a `bill8-e2e` Playwright
  repo following the digest's UI-only rule (browser + BFF proxy only) with
  group-root make targets (`install`/`lint`/`test`/`clean`).

## Group invariants

1. Payment-page and hosted-checkout flows render through the checkout
   surfaces; backend services never embed UI.
2. Webhooks are the only push surface; secrets are references per the
   digest.
3. Hotel8 delegates its payment flows here (`hotel8-pms/DESIGN.md`) - the
   `bill8:payments`/`bill8:ledger` contracts are the platform-wide payment
   plane; breaking changes need owner approval.

## Documentation map

- Group level: `README.md`, `DESIGN.md`, `BUSINESS.md`, `CHANGELOG.md`,
  `VERSION`.
- Per repo: `README.md` + `DESIGN.md` + `BUSINESS.md` (+ `PRODUCT.md`,
  `SECURITY.md` where carried), refreshed in the same change as code
  per `documents.md`.

<!-- AGENTS-DIGEST-START -->
## Platform Rules Digest

The binding rule set, restated compactly. This block is the embeddable
source of truth: every domain-unit group (`{group}/AGENTS.md` in each
vertical and extension repo) carries it verbatim - verified by
`scripts/check-agents-md.sh`. The sections below the digest expand these
rules; when the digest and a long section disagree, the long section wins
and the digest is repaired.

- **English only** in all communication and all written artifacts.
- **No em/en-dash** (U+2014/U+2013) in any repo artifact - use a spaced
  plain hyphen. Range and compound hyphens keep plain `-`.
- **No machine-absolute paths** (`/home/...`, `/Users/...`, drive letters)
  in any artifact - repo-relative or runtime-resolved references only;
  dependency pins by git tag, never local path deps or `[patch]` shims.
- **Scratch files only under `/tmp/`** (system temp, never tracked); never
  pipe raw output into the transcript - redirect to a `/tmp/` file, then
  read a small window.
- **Terminal discipline**: no `!` inside double quotes; check every
  command's result before continuing; chain defensively.
- **Design-first**: no implementation without a design-doc update + a
  `backlog.md` story + the service `README.md`/`DESIGN.md`/`BUSINESS.md`
  refresh, in the same change as the code. Comments reference `DESIGN.md`.
- **Documentation follows `documents.md`**: greenfield, reality over plans,
  no migrations/history/dates in docs, rustdoc standard for public items.
- **No service counts and no implementation-language names** in doc/site
  prose ("eleven services", "Rust service", "Built with Rust" badges are
  banned); literal make targets, file names, and code-fence hints are fine.
- **Target state only** - no phases, waves, transitional defaults, or
  partial ships.
- **SDK version discipline**: platform SDK is `1.0.x`; only the patch
  component changes without owner approval; pins propagate by git tag.
- **Event names**: `vertical:service:resource:operation`, colon-separated,
  no dots. Scope names follow the same shape.
- **Zero vertical references in the platform group**; verticals never touch
  the platform database; every cross-service edge rides one of the four
  planes (`acme`/`auth`/`sys`/`bus`), one-way, never on the request path.
- **Restarts/deploys only via the group Makefile wrappers** (Sentin8:Captain
  under the hood); no `pkill`/`kill`/direct CLI when a make target exists.
- **Compile only via make targets** (`make build` at group root, the
  service repo's `make build`); never run `cargo build/check/clippy`
  directly; a warning-emitting build is not acceptable.
- **No migration code** - greenfield; change the `CREATE TABLE` schema and
  structs, re-run init; `sqlx::query!` caches are committed per repo.
- **E2E is UI-only** through the browser + BFF proxy; no direct SQL, no
  direct backend calls, no auth bypass in tests.
- **Tenant isolation is mandatory**: RLS + `FORCE ROW LEVEL SECURITY` on
  every tenant table, `set_tenant_context` awaited on the same connection,
  explicit `env_id` filters, Shield (`sentin8-policy`) decides authorization
  from live-resolved roles, `scope` only pre-filters.
- **Persistence via Sentin8:DB / Sentin8:Storage only**; secrets as
  references; capped connection pools; each service its own schema, its own
  PostgreSQL role - cross-schema reads declared `cross_schema_grants`,
  never blanket.
- **Service data access order**: membus refresh → Bus event → owner HTTP
  API; never another service's tables; events self-contained in payload;
  triggers declared in `vertical-registry.json`, registered at enroll.
- **Domains derive from `SENTIN8_DOMAIN`** - nothing hardcoded; Sentin8:Proxy
  is the single ingress; post-quantum TLS exclusive via `sentin8-tls`.
- **Flutter**: one shared package (`sentin8/sentin8-flutter`); apps never
  call backends directly - always `Bff8ApiClient` through Sentin8:BFF.
- **Group repos**: services/apps are sibling child repos, facade SDKs are
  separate tag-pinned git repos; registration via `catalog.json` +
  `service-registration.json` + the binary's `--print-registration`, applied
  by `sentin8-cli vertical init` / `vertical enroll`.
<!-- AGENTS-DIGEST-END -->
