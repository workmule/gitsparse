# gitsparse

**English** | [简体中文](README.zh-CN.md)

A single Go CLI binary that copies **only the directories or file globs you need** from a Git repo into any `-output` directory, without downloading the full history. It wraps a **shallow fetch (`--depth=1`)** with optional **cone sparse-checkout** (`snip` mode), a **reusable local cache** keyed by `repo|ref|mode`, and path copying; retries, timeouts and Git LFS are handled for you. Built for CI/CD jobs and large monorepos where a full `git clone` wastes bandwidth.

```bash
go install github.com/workmule/gitsparse@latest
gitsparse -repo https://github.com/numpy/numpy.git -ref main -dirs numpy -output ./numpy
```

## Why not just use git?

| Approach | What you end up with |
|---|---|
| `git clone` / tarball download | The whole repo (and history), however little you need |
| `git sparse-checkout` | A sparse worktree in a repo you must `init`/`set` yourself; no copy-out to a separate directory, retries or cache |
| `git clone --filter=blob:none --sparse` | Needs partial-clone support on the server and Git 2.25+; still a repo, not a plain output directory |
| `gitsparse` | One command → selected dirs/globs copied to `-output`; cached, retried, timeout-bounded; `full` mode works on Git 2.0+ |

## Features

- **Shallow fetch** — `fetch --depth=1`, no full history
- **Multiple pull modes** — `full` (full shallow checkout, maximum compatibility) and `snip` (sparse-checkout cone, Git 2.25+); `auto` picks by local Git version
- **Directories or globs** — `-dirs` copies whole directories, `-files` copies glob matches keeping the original layout
- **Reusable cache** — one cached repo per `repo + ref + mode`; later runs only `fetch + reset`
- **Automatic retries** — retries for network steps, plus an overall retry that cleans a broken work dir
- **Timeouts** — per git command and for the whole run
- **Git LFS support** — detects LFS pointers and pulls only the requested paths
- **Cache cleanup** — entries older than the TTL are removed

## Pull modes

| `-mode` | Behavior | Git |
|---|---|---|
| `full` (default) | `git init` + `fetch --depth=1` + checkout, then copy requested paths to `-output` | 2.0+ |
| `snip` | `sparse-checkout init --cone` + `set <dirs>` — only requested directories are checked out | 2.25+ |
| `auto` | Picks `snip` on Git ≥ 2.25, otherwise `full`; logs the decision | either |

## Use cases

- Pulling only the subdirectories a CI/CD build needs
- Extracting part of a large monorepo
- Inspecting one directory of a large repo quickly
- On-demand fetching on bandwidth-limited networks

## Installation

### Option 1: `go install` (recommended)

```bash
go install github.com/workmule/gitsparse@latest
```

The `gitsparse` binary lands in `$GOPATH/bin` (or `$GOBIN`); make sure it is on `PATH`:

```bash
gitsparse -h
```

### Option 2: build from source

```bash
git clone git@github.com:workmule/gitsparse.git
cd gitsparse
go build -o gitsparse .
```

### Option 3: `go run`

No install needed:

```bash
go run github.com/workmule/gitsparse@latest \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -dirs numpy
```

### Prerequisites

- **Go** 1.22+ (build only)
- **Git** 2.0+ for `full`; 2.25+ for `snip` (see [Git version compatibility](#git-version-compatibility))
- **Git LFS** (optional, needed when the repo contains LFS files)

## Usage

```bash
gitsparse -repo <url> -ref <branch|tag|sha> [-dirs <dir1,dir2,...>] [-files <glob1,glob2,...>]
```

`-dirs` or `-files` (or both) is required.

### Flags

| Flag | Default | Description |
|---|---|---|
| `-repo` | (required) | Git repository URL |
| `-ref` | (required) | Git ref: branch, tag, or commit SHA |
| `-dirs` | (optional) | Comma-separated directory paths (whole-directory copy); at least one of `-dirs`/`-files` |
| `-files` | (optional) | Comma-separated file paths or globs, e.g. `common/protocol/*.xml`; output keeps the directory layout; matches inside `-dirs` are skipped as duplicates |
| `-mode` | `full` | Pull mode: `full`, `snip`, `auto` (see [Pull modes](#pull-modes)) |
| `-output` | `.` | Output directory |
| `-timeout` | `1m` | Timeout per git command; `0` = no limit |
| `-total-timeout` | `0` | Timeout for the entire run; `0` = no limit |
| `-retries` | `3` | Retry count for network steps (fetch / LFS pull) |
| `-fetch-retries` | `1` | Overall retries of the fetch step (clean work dir and re-run); `0` = no overall retry |
| `-cache-dir` | `$TMPDIR/gitsparse-cache` | Cache root directory |
| `-cache-ttl` | `24h` | Cache TTL; entries older than this are cleaned up; `0` = no cleanup |
| `-no-cache` | `false` | Bypass the cache, force a fresh fetch |
| `-no-lfs` | `false` | Skip Git LFS pull (LFS files stay as pointers, not real content) |
| `-skip-missing-dirs` | `false` | Skip `-dirs` paths that don't exist in the repo instead of failing |
| `-skip-missing-files` | `false` | Skip `-files` globs that match nothing instead of failing |
| `-list-modes` | `false` | Print available pull modes and exit |
| `-version` | `false` | Print version and exit |

### Examples

Pull the `numpy` directory:

```bash
gitsparse \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -dirs numpy \
    -output ./output
```

Pull multiple directories:

```bash
gitsparse \
    -repo https://github.com/microsoft/vscode.git \
    -ref main \
    -dirs src/vs,build \
    -output ./vscode-src
```

Pull files by glob (output keeps the directory layout, only matching files are copied):

```bash
gitsparse \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -files "numpy/*.py,numpy/py.typed" \
    -output ./numpy-files
```

`-dirs` and `-files` can be combined: whole directories plus selected file types; matches inside `-dirs` are deduplicated.

Pull a specific commit:

```bash
gitsparse \
    -repo https://github.com/pytorch/pytorch.git \
    -ref a1b2c3d4e5f6 \
    -dirs torch \
    -output ./torch
```

Let the tool choose the mode, disable the cache, set timeouts and retries:

```bash
gitsparse \
    -repo https://github.com/numpy/numpy.git \
    -ref main \
    -dirs numpy \
    -mode auto \
    -no-cache \
    -timeout 10m \
    -total-timeout 30m \
    -retries 5
```

### Using the Makefile

The Makefile provides quick test targets:

```bash
# Test with defaults (pulls numpy)
make run

# Custom arguments
make run REPO=https://github.com/pytorch/pytorch.git REF=main DIRS=torch

# Build the binary (runs checks first)
make build

# Clean the output
make clean

# Clean all caches
make clean-cache
```

## How it works

```
1. Cache check + fetch        → fresh: git init + remote add + fetch --depth=1 --no-tags origin <ref>
                                + checkout FETCH_HEAD (snip adds sparse-checkout init --cone + set <dirs>)
                                cache hit: fetch --depth=1 + reset --hard (snip re-applies sparse config)
2. LFS pull (if LFS found)   → git lfs pull --include=<dirs,globs>
3. Copy to -output           → whole dirs first, then glob matches (dedup against -dirs)
4. Clean expired cache       → remove entries older than TTL
```

> **Design note**: v2.0 replaced the fragile hand-written `sparse-checkout` setup of v1.x with a full shallow checkout into the cache plus directory copying — `--depth=1` downloads only the latest commit's objects, so checkout does not add network traffic. Since v2.1, `snip` mode uses cone sparse-checkout where Git supports it, to save checkout time and disk space.

## Git version compatibility

- **`full`** uses only basic git commands (`init` / `remote` / `fetch` / `checkout` / `reset`), works on Git 2.0+
- **`snip`** needs `git sparse-checkout init --cone` (Git 2.25+); on older Git it fails with a message suggesting `-mode full`
- **`auto`** parses `git --version` at startup: ≥ 2.25 → `snip`, otherwise (or on unparsable output) → `full`
- Startup prints the Git version as `[git] git version x.y.z` for pipeline diagnostics. Distributions may strip features; use `-mode full` explicitly if that happens.

## Caching

- Cache key = first 12 chars of SHA-256 over `repo|ref|mode`; the mode isolates `full` and `snip` workspaces, which are not compatible
- Each cache entry is a full git repo with a worktree; `-dirs` and `-files` share the same cache
- On a cache hit, `git fetch --depth=1 origin <ref>` + `git reset --hard` bring it up to date; a missing or damaged entry triggers a fresh fetch
- Fetch failures are retried (`-retries` per step, `-fetch-retries` for the whole step); the run fails after retries are exhausted
- `-no-cache` forces a fresh fetch; `-cache-ttl` controls cleanup of stale entries

## License

MIT
