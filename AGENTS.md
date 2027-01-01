# AGENTS.md

Go CLI (`github.com/workmule/gitsparse`): copies only the directories or file globs you need from a Git repo. Shallow fetch (`--depth=1`), optional cone sparse-checkout (`snip` mode), reusable local cache keyed by `repo|ref|mode`. Go 1.22+, no external Go dependencies; requires `git`, optional `git-lfs`.

## Commands

- `go build ./...`, `go test ./...`
- `make run` / `make build` / `make clean` / `make clean-cache`
- `make version-check` validates the version format
- `docker-compose.test.yml` + `Dockerfile.test` cover the multi-Git-version test matrix

## Conventions

- Version is `const Version` in `main.go` (`vx.x.x.<timestamp>`); `.github/workflows/release.yml` turns the first three segments into a release tag when `main.go` changes.
- Pull modes implement `puller.Puller`, register in `init()` under `internal/puller/<mode>`, and are blank-imported in `main.go`.
- `docs/` is local-only (see `.gitignore`): design docs, PRDs and promotion drafts are never committed.
