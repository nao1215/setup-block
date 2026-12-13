# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Workflows should pin the major tag — `nao1215/setup-block@v0` — which moves to
the newest `v0.x.y` release. Pin a full version instead when you need the
action itself to stay still.

## [Unreleased]

### Fixed

- On Windows runners without `unzip`, the release zip is extracted with PowerShell's `Expand-Archive`, which now gets native Windows paths. It was given Git Bash paths such as `/tmp/...`, could not open them, and every install failed.

## [0.1.1] - 2026-11-19

### Fixed

- A malformed `version` (`vv0.8.0`, `V0.8.0`, `Latest`, `0.8`) now fails the step before any download with a message naming the accepted forms, instead of failing later as a 404 for an asset name built from it.

### Changed

- API calls and downloads retry five times with exponential backoff (1, 2, 4, 8 and 16 seconds) instead of three times two seconds apart, so a release asset host that answers 504 for half a minute no longer fails the step.
- `checksums.txt` downloads while the archive does, saving a round trip on every install.
- CI scans the repository with Trivy (dependency vulnerabilities, committed secrets and misconfigurations) on every pull request and daily, and with gitleaks for committed secrets.
- Workflow actions, and the `actions/cache` step of `action.yml`, are recorded in `.github/workflows/actions.lock` and checked on every pull request. The tests run the action as `uses: $/` so the lockfile can follow it.

## [0.1.0] - 2026-08-22

The first release, alongside [block v0.1.0](https://github.com/nao1215/block/releases/tag/v0.1.0).

### Added
- Installs a prebuilt `block` binary on Linux, macOS and Windows, on x86-64
  and arm64 — every platform block itself publishes a build for. No Go
  toolchain and no `go build` on the runner.
- `version` selects a release (`v0.1.0`, `0.1.0`) or takes `latest`, and the
  resolved version is an output.
- Verifies the download against `checksums.txt` by default, and can also
  verify the cosign signature over that file (`verify-signature`) and the
  GitHub build provenance of the archive (`verify-attestation`).
- Caches `$BLOCK_HOME` keyed by the project's `block.lock`, so a workflow
  whose lockfile has not moved installs nothing and downloads nothing. Reports
  `cache-hit`.
- `sync: "true"` runs `block sync` after installing, so later steps can call
  `block exec` — or the shims, since `$BLOCK_HOME/shims` is on `PATH`.
- `working-directory` points at the `block.toml` and `block.lock` to use, for
  monorepos where they are not at the root.
- Exports `$BLOCK_HOME` and adds the install directory to `PATH` for the steps
  that follow, both switchable.
- Every path the action exports is in the runner's native form: on Windows the
  outputs said `/c/Users/...` while `$BLOCK_HOME` said `C:\Users\...`, so an
  output could not be handed to a PowerShell or cmd step and did not compare
  equal to the environment variable naming the same directory.
- The install script reads every pipeline to the end. A reader that stops
  early — `grep -m1`, `head -n1` — sends SIGPIPE to whatever is still writing,
  and under `set -o pipefail` that failed the action with
  `printf: write error: Broken pipe` after it had already resolved the answer.
  Found by the integration test on its first run against a real release, which
  is what that test is gated on block having.
- An integration test that installs block on all five supported runners,
  syncs a real toolchain, and proves it runs through `block exec` and through
  the shims.

[Unreleased]: https://github.com/nao1215/setup-block/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/nao1215/setup-block/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/nao1215/setup-block/releases/tag/v0.1.0
