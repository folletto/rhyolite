# CI: run the checks and tests on every push and pull request

The only workflow, `build-macos.yaml`, builds a release when run by hand. Nothing checks a pull request, so a change that breaks `gofmt`, `go vet`, the cross-compile or a test is only caught when someone runs `make test` locally. This PR adds a test workflow that runs on every pull request and on every push to `main`.

## 1. Goals and non-goals

**Goals**
- Every pull request and every push to `main` runs the same checks as `make test`: `gofmt`, `go vet ./...`, the cross-compile for Linux and Windows, and `go test -race ./...`.
- The platform-specific code for Linux and macOS (trash, the macOS app) is exercised on the OS it targets.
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
- A matrix over `ubuntu-latest` and `macos-latest`, with `fail-fast: false` so one OS failing doesn't hide the other. Both run `scripts/test.sh`, the same script as `make test`, so CI and local runs can't drift. On macOS it also runs the app's `swift test`.
- Windows is left out for now (see §3). Its build is still checked by the cross-compile step in `scripts/test.sh`.

## 3. Fixes needed for a green run

- `internal/logfile`: `TestAppendsAcrossRestartInSameMonth` used a fake clock in October 2026, but the writer takes an existing file's month from its real mtime, so the test failed from November 2026 on. The test now sets the file's mtime to the fake clock's time.
- Windows: the first CI run had a Windows job (`go vet` and `go test`, without `-race`). Vet passed, but four tests failed because they assume Unix behaviour: `config.TestLoadCreates` and `vault.TestWritesPreserveFileMode` check `0600` modes, which Windows reports as `0666`, and `trash.TestFreedesktopHomeTrash`/`TestFreedesktopOtherVolume` run the freedesktop trash code with Windows paths. Making them platform-aware is a separate change, so Windows is not in the matrix yet.
