# AGENTS.md

## Test commands
- Build: `go build ./...`
- Vet: `go vet ./...`
- Acceptance tests: `make testacc` (sets `TF_ACC=1`, needs Docker for the Postgres container)
- There is no lint config in this repo and CI does not run a linter

## Loop conventions
- Report-only week one (L1) before enabling auto-fix (L2)
- See LOOP.md for cadence and human gates
