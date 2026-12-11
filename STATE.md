# Loop State — terraform-provider-unleash

Last run: 2026-12-11 (L1 report-only)

## High Priority (loop is acting or waiting on human)

None.

## Watch List

- Issues #156 ("Should I use it?", Oct 2026) and #81 ("Importing of existing resources", 2023) are open with no recent activity. Neither needs action now.
- Any future Dependabot PR that raises the `go` directive will need the workflow `go-version` to match. The workflows are now on Go 1.26.

## Resolved

- 2026-12-11: The Build failure on Dependabot PRs #162 and #164 was `go.mod requires go >= 1.26.0` on the Go 1.25 runners. PR #165 moved `go-version` to 1.26 in `test.yml` and `release.yml`. #162 and #164 are merged.

## Recent Noise (ignored this run)

- Scheduled `Tests` runs on main: all green for the last 10 days.
- Dependabot update runs and the Auto-merge workflow: passing.
- No `loop-pause-all` label.

---
Run log: loop-run-log.md
