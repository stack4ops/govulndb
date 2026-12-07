# govulndb

Daily snapshots of the [Go vulnerability database](https://go.dev/security/vuln/database),
one commit per state, so that a state can be pinned and fetched again.

`db/` is the unpacked [`vulndb.zip`](https://vuln.go.dev/vulndb.zip), in the
layout `govulncheck -db file://<path>/db` reads (`index/db.json`,
`index/modules.json`, `index/vulns.json`, `ID/<id>.json`). A commit is made
only when the database's own `index/db.json` `modified` moved; its message
names that timestamp.

## Why

vuln.go.dev serves the database under fixed URLs whose content changes in
place. A Nix fixed-output fetch of `vulndb.zip` breaks the day after it was
pinned, and an old state cannot be fetched again at all. A vulnerability
analysis that should be reproducible -- same source, same database, same
result -- needs the database as a pinned input, and this repository provides
it.

## Use

```nix
govulndb = fetchFromGitHub {
  owner = "stack4ops"; repo = "govulndb";
  rev = "<commit>"; hash = "<narHash>";
};
# govulncheck -db file://${govulndb}/db ...
```

stack4ops/pkgs pins it in `pkgs/govulndb.json` and moves the pin with
`scripts/update-govulndb`.

## Licence

The database content is published by the Go project under
[CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/); see
https://go.dev/security/vuln/database. This repository only mirrors it.
