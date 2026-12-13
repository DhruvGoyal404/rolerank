# Dependency exceptions

Releases younger than 14 days, allowed only because they fix a published security
advisory (CLAUDE.md, "Dependencies"). `scripts/check-deps.mjs` reads the table below.

An entry past its expiry date fails CI in any ecosystem, even if the release is now old
enough, so a stale exception can't linger. A row the script can't read fails too. A
daily scheduled run catches a lapse when nothing was pushed.

| Ecosystem | Package | Version | Published | Advisory | Recorded | Expires |
|---|---|---|---|---|---|---|
| go-toolchain | go | 1.27.5 | 2026-12-04 | GO-2026-7052, GO-2026-7051, GO-2026-7049, GO-2026-7038 | 2026-12-14 | 2027-03-31 |
| go | golang.org/x/net | v0.64.0 | 2026-12-08 | GO-2026-7052, GO-2026-7051 | 2026-12-14 | 2027-03-31 |

go 1.27.4 and golang.org/x/net v0.62.0 have four standard-library and two x/net
vulnerabilities that govulncheck reports as reachable from the worker (HTTP/2, IDNA and
JSON decoding). go 1.27.5 and x/net v0.64.0 fix them and pass the 14-day rule on
2026-12-18 and 2026-12-22; remove these rows after that. x/net v0.64.0 also lifts x/sync,
x/sys and x/text to releases already past 14 days.

Before 2026-12-14: none in use. The last three (minimatch 11.0.3, @isaacs/nonrecursive-glob-match 1.0.3 and
golang.org/x/net v0.62.0) were removed on 2026-11-18, all past 14 days; the removal was due on
11 and 12 November and the daily check was red until then.

minimatch and cross-spawn come in through ESLint, which declares vulnerable ranges, so
they're forced with npm overrides in `api` and `web` (since 2026-12-14: minimatch 11.0.9 and
cross-spawn 7.1.2, for the advisories published 2026-12-01 to 12-04). It's a development dependency only, and
`@isaacs/nonrecursive-glob-match` is required by that fix. ESLint and typescript-eslint
were tested with it, including a negative control. When ESLint declares a fixed range
itself, drop the override.

`Ecosystem` is `npm`, `go` (modules) or `go-toolchain`. Adding an ecosystem means adding
a reader to `scripts/check-deps.mjs`.

## Accepted advisories

Advisories with no fixed release to adopt, accepted for a stated reason and a short time.
`node scripts/check-deps.mjs --audit <dir>` runs `npm audit` there and fails on any finding
not listed here for that directory, on any entry past its expiry, and on any entry whose
advisory no longer appears, so the entry goes as soon as the fix is in.

| Where | Package | Advisory | Recorded | Expires |
|---|---|---|---|---|
| api | minimatch | GHSA-3924-r96c-gp9w | 2026-12-14 | 2026-12-31 |
| web | minimatch | GHSA-3924-r96c-gp9w | 2026-12-14 | 2026-12-31 |
| infra | minimatch | GHSA-3924-r96c-gp9w | 2026-12-14 | 2027-03-31 |

GHSA-3924-r96c-gp9w (low, published 2026-12-04) affects minimatch 11.0.6 to 11.0.9 and is
fixed in 11.0.10, which passes the 14-day rule on 2026-12-14 at 19:40 UTC.
- `api` and `web` force minimatch with an override (ESLint, development only): set both
  overrides to 11.0.10 then and remove their rows.
- `infra`: aws-cdk-lib 2.278.0 (the newest past the 14-day rule) bundles minimatch 11.0.9,
  which an npm override can't replace. It runs only when `cdk synth` builds the templates,
  on our own configuration, never on the host. Remove the row once an aws-cdk-lib release
  that bundles minimatch 11.0.10 or later passes the 14-day rule.

minimatch GHSA-g3hv-75wg-m249 was accepted for `infra` on 2026-11-09 and removed on
2026-12-14: aws-cdk-lib 2.278.0 bundles the fixed minimatch 11.0.9. Its schema override,
`@aws-cdk/cloud-assembly-schema`, moved from 55.2.0 to 55.7.0, the newest that 2.278.0
accepts (`^55.6.0`) past the 14-day rule.

picomatch GHSA-fc5q-39xc-vjpf was accepted for `api` and `web` on 2026-11-18 and removed the
next day: GitHub withdrew the advisory on 2026-11-18 at 15:38 UTC, so npm audit no longer
reports it.
