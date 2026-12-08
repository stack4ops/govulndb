# govulndb

Daily snapshots of the [Go vulnerability database](https://go.dev/security/vuln/database)
and of the GitHub advisories for Go modules, one commit per day, so that a
state can be pinned and fetched again.

| Path | What |
| --- | --- |
| `db/` | the unpacked [`vulndb.zip`](https://vuln.go.dev/vulndb.zip), in the layout `govulncheck -db file://<path>/db` reads (`index/db.json`, `index/modules.json`, `index/vulns.json`, `ID/<id>.json`) |
| `ghsa/` | GitHub advisories (`GHSA-*.json`) for Go modules from [OSV's Go export](https://osv-vulnerabilities.storage.googleapis.com/Go/all.zip), reduced to `id`, `modified`, `aliases`, `severity` (CVSS vectors) and `database_specific.severity` |
| `checked.json` | `checked`: when this snapshot was taken; `modified`: the Go database's own `modified`; `ghsa`: number of advisories |

A commit is made every day, also when nothing upstream changed; its message
names both times.

## Why

vuln.go.dev serves the database under fixed URLs whose content changes in
place. A Nix fixed-output fetch of `vulndb.zip` breaks the day after it was
pinned, and an old state cannot be fetched again at all. A vulnerability
analysis that should be reproducible -- same source, same database, same
result -- needs the database as a pinned input, and this repository provides
it.

**Why a commit every day.** A VEX is dated by `checked`, not by the
database's `modified`: what a consumer asks is how recently the statements
were checked, and the Go database can go days without a change. Dated by
`modified`, a current analysis looked stale to an admission policy requiring
a VEX younger than three days.

**Why the GitHub advisories.** The Go database assigns no severity, by
design. Admission policies count exploitable findings by severity, and a
finding without one is not counted at all. The GHSA an entry lists as an
alias carries a severity and a CVSS vector, which the VEX records as its
rating.

## Use

stack4ops/pkgs takes it as a flake input, moved daily by Renovate:

```nix
inputs.govulndb = {
  url = "github:stack4ops/govulndb/main";
  flake = false;
};
# govulncheck -db file://${govulndb}/db ...
```

## Licence

The Go vulnerability database is published by the Go project under
[CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/); see
https://go.dev/security/vuln/database. The GitHub Advisory Database is
published by GitHub under [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/);
see https://github.com/github/advisory-database. The OSV export it is taken
from is provided by [OSV](https://osv.dev). This repository only mirrors
these; the advisories in `ghsa/` are reduced to the fields named above.
