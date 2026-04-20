# Build and Release

## Local build

```sh
make build
```

Produces `./bin/keyseal`. The Makefile injects version metadata via `-ldflags`:

```makefile
VERSION  ?= $(shell git describe --tags --abbrev=0 --match 'v*' || echo dev)
COMMIT   ?= $(shell git rev-parse --short HEAD || echo unknown)
DATE     ?= $(shell date -u +"%Y-%m-%dT%H:%M:%SZ" || echo unknown)
```

On a clean tagged commit, `VERSION` resolves to something like `v0.1.0`. On a development build without a tag, it falls back to `dev`. The commit hash and build date are embedded unconditionally.

The build cache is written to `.cache/go-build/` by default (controlled by the exported `GOCACHE` variable).

## Makefile targets

| Target | What it does |
|--------|--------------|
| `build` | Compiles to `./bin/keyseal` with ldflags |
| `test` | Runs `go test ./...` |
| `fmt` | Formats all Go files under `cmd/` and `internal/` with `gofmt -w` |
| `fmt-check` | Checks formatting without modifying; fails if any file is unformatted |
| `check` | Runs `fmt-check`, then `test`, then `build` (in that order) |
| `run` | `go run ./cmd/keyseal` - no ldflags, version will be `dev` |
| `tidy` | Runs `go mod tidy` |
| `dist` | Builds release archives for all four platforms |

`check` is the gate before a release. It must pass cleanly.

## Cross-platform dist

```sh
make dist
```

Builds for:
- `linux/amd64`
- `linux/arm64`
- `darwin/amd64`
- `darwin/arm64`

Each platform produces a `.tar.gz` archive containing:
- The `keyseal` binary
- `README.md`
- `LICENSE`

Archives land in `dist/` with names like `keyseal_v0.1.0_linux_amd64.tar.gz`.

A checksum file is generated alongside the archives:

```
dist/keyseal_v0.1.0_checksums.txt
```

This uses `sha256sum` on Linux or `shasum -a 256` on macOS. The checksum file covers all `.tar.gz` archives in `dist/`.

The `dist/` directory is removed and recreated at the start of each `dist` run, so you always get a clean set of archives.

You can override the version, commit, and date:

```sh
make dist VERSION=v0.2.0 COMMIT=abc1234 DATE=2026-04-20T00:00:00Z
```

## Version stamping

Three variables in `internal/buildinfo/buildinfo.go` are injected at build time:

```go
var (
    Version = "dev"
    Commit  = "unknown"
    Date    = "unknown"
)
```

These default to `"dev"`, `"unknown"`, and `"unknown"` for builds that do not set them via ldflags (e.g. `go build` without `make`, or `go run`).

The `keyseal version` output reflects whatever was stamped at build time. To verify you are running a properly stamped release binary:

```sh
keyseal version
# should show tag, commit, and date - not "dev" or "unknown"
```

## CI workflow

`.github/workflows/ci.yml` runs on every push and pull request:

1. `make fmt-check` - formatting gate
2. `make test` - full test suite
3. `make build VERSION=ci COMMIT=${GITHUB_SHA} DATE=...` - compilation check

This uses Go 1.22 on `ubuntu-latest`.

## Release workflow

`.github/workflows/release.yml` runs on pushes of tags matching `v*`:

1. `make check` - fmt + test + build
2. `make dist VERSION=${GITHUB_REF_NAME} COMMIT=${GITHUB_SHA} DATE=...` - all four platform archives
3. Publishes the archives and checksums file to a GitHub Release via `softprops/action-gh-release`

To cut a release:

```sh
git tag v0.2.0
git push origin v0.2.0
```

The release workflow runs automatically. The resulting release will have four `.tar.gz` archives and a checksums file attached.

## Development builds

For development work where you just need to test behavior:

```sh
make run -- doctor
# equivalent to: go run ./cmd/keyseal doctor
# version will show as "dev"
```

Or build once and use the binary directly:

```sh
make build
./bin/keyseal doctor
```

The `.cache/go-build/` directory speeds up repeated builds. It is excluded from Git via `.gitignore`.
