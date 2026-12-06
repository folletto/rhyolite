# CI: run the checks and tests on every push and pull request

The only workflow, `build-macos.yaml`, builds a release when run by hand. Nothing checks a pull request, so a change that breaks `gofmt`, `go vet`, the cross-compile or a test is only caught when someone runs `make test` locally. This PR adds a test workflow that runs on every pull request and on every push to `main`.

## 1. Goals and non-goals

**Goals**
- Every pull request and every push to `main` runs the same checks as `make test`: `gofmt`, `go vet ./...`, the cross-compile for Linux and Windows, and `go test -race ./...`.
- The platform-specific code (trash per OS, the macOS app) is exercised on the OS it targets.
- The workflow is a required-check candidate: fast, read-only, no secrets.

**Non-goals**
- No release, packaging or signing: that stays in `build-macos.yaml`.
- No coverage upload, fuzzing or `--real-trash` run in CI (they stay local flags of `scripts/test.sh`).
- No branch protection changes: making the check required is left to the repository owner.

## 2. Workflow

`.github/workflows/test.yaml`, named "🧪 Test":

- Triggers: `pull_request` (any branch), `push` to `main`, and `workflow_dispatch`. Pushes to other branches are covered by their pull request, so they don't run twice.
- `permissions: contents: read`; no secrets are used, so pull requests from forks run safely.
- `concurrency` per ref with `cancel-in-progress`, so a new push to a pull request cancels the older run.
- Go is installed with `actions/setup-go`, at the version `go.mod` declares (as `build-macos.yaml` does), with the module and build cache on.
- A matrix over `ubuntu-latest`, `macos-latest` and `windows-latest`, with `fail-fast: false` so one OS failing doesn't hide the others:
  - Linux and macOS run `scripts/test.sh`, the same script as `make test`, so CI and local runs can't drift. On macOS it also runs the app's `swift test`.
  - Windows runs `go vet ./...` and `go test -count=1 ./...` directly. `scripts/test.sh` is not used there: the checkout converts line endings, which `gofmt -l` would flag, and the race detector needs cgo and a C toolchain. The gofmt and race checks already run on the other two.

## 3. Fixes needed for a green run

- `internal/logfile`: `TestAppendsAcrossRestartInSameMonth` used a fake clock in October 2026, but the writer takes an existing file's month from its real mtime, so the test failed from November 2026 on. The test now sets the file's mtime to the fake clock's time.
- Any other failure the first CI run shows on a given OS is fixed in this PR, or the OS is left out of the matrix with the reason noted here.
