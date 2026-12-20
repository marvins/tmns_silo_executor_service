# Changelog

All notable changes to `sil-executor-service` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions are pre-release (`0.x`) and not yet semver-committed.


## [0.2.5] — 2026-12-19

### Changed

- Build scripts target the renamed `nexus`/`gitlab` host aliases
  (the `rpi5` hostname is retired).
- Image build passes the Nexus `.netrc` via an env-sourced
  `nexus_netrc` build secret instead of a temp file, so podman no
  longer leaves `podman-build-secret-*` files in the build tree.

## [0.2.4] — 2026-12-19

### Changed

- Renamed from `sil-test-executor-service` to `sil-executor-service`
  (module `sil_executor_service`, chart, and CLI all renamed) to match
  the `tmns_silo_executor_service` remote.

## [0.2.3] — 2026-12-19

### Fixed

- `step_push_image` passes `--tls-verify=false` on `podman push` calls
  against the plain-HTTP Nexus registry; the flag previously applied
  only to `podman login`, so pushes failed with
  "server gave HTTP response to HTTPS client".

## [0.2.2] — 2026-12-19

### Fixed

- Runtime image build resolves Nexus PyPI credentials
  (`NEXUS_USER`/`NEXUS_PASSWORD` from the environment or `.env`) and passes
  them to the container build as a BuildKit `nexus_netrc` secret, so
  `pip install` of internal dependencies authenticates without writing
  credentials into an image layer.

## [0.2.1] — 2026-12-15

### Added

- Per-application Helm chart under `chart/` (depends on the `silo-app`
  library chart; image tag defaults to `appVersion`) so the
  `silo-system-payload` umbrella can pin this app by version.

### Fixed

- Runtime image build passes `--trusted-host` for the HTTP Nexus index so
  `pip install` resolves internal dependencies instead of ignoring the host.

## [0.2.0] — 2026-12-15

### Added

- Four-script build chain replacing the monolithic `build.sh`:
  `scripts/build.sh` (wheel), `scripts/container_build.sh` (runtime image
  + `--version` smoke test), `scripts/publish.sh` (wheel → Nexus PyPI),
  `scripts/container_publish.sh` (image → Nexus OCI registry). Shared
  logic lives in `scripts/common.sh`.

### Changed

- Version bumped to `0.2.0` to track the `tmns-silo-types==0.2.0`
  dependency (snake-case message rename).

## [0.1.2] — 2026-11-27

### Added

- Package build provenance through `get_build_info()`, `version_details()`,
  `__version__`, Git branch/commit/dirty fields, and build date; wheel builds
  inject the generated `_build_info.py` module.

### Changed

- `--version` output now includes the package version, short Git commit,
  branch, dirty marker, and UTC build timestamp.

## [0.1.1] — 2026-11-22

### Changed

- Default CLI/container execution stays alive and idle without opening listeners or busy-waiting; SIGTERM and SIGINT stop it cleanly. Help and version flags still exit immediately.

## [0.1.0] — 2026-11-22

### Added

- Stub CLI (`sil-executor-service`, `python -m
  sil_executor_service`) with `--version`/`-h` for smoke testing.
- Container build chain (`container/` + `scripts/build.sh`): builder
  image → wheel → twine upload to Nexus PyPI → runtime image →
  `--version` smoke test → registry push.
