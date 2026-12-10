# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.2] - 2026-12-10

### Changed

- Development builds use the `go1.27.5` toolchain, which fixes a standard
  library vulnerability flagged by govulncheck. The minimum Go version for
  consumers is still 1.26.
- Build and test images use Go 1.27.5 and Alpine 3.24.4.

## [2.0.1] - 2026-10-15

### Security

- Parse errors for dependency URLs no longer echo any part of the URL. They
  could expose a password fragment or a username in the startup panic text and
  in a result `message`.

## [2.0.0] - 2026-10-15

### Changed

- **Breaking:** the module path is now `github.com/twistingmercury/heartbeat/v2`.
- **Breaking:** `Handler` returns a standard `http.Handler` instead of a
  `gin.HandlerFunc`. Gin users register it with
  `router.GET("/health", gin.WrapH(heartbeat.Handler(...)))`. Status codes and
  `Content-Type` are unchanged.
- **Breaking:** the response timestamp key is now `utc_date_time` (was
  `utc_DateTime`), matching the other snake_case keys, and the Go field is
  `Response.UTCDateTime` (was `UtcDateTime`).

### Removed

- The dependency on Gin. The library now needs only the standard library at
  run time, which removes about 30 indirect modules from consumers' builds.

## [1.2.0] - 2026-10-14

### Security

- HTTP dependency results redact URL credentials in `resource`, and
  `DependencyDescriptor.String` redacts `connection`.
- Transport errors no longer echo internal addresses, and panic values from
  custom checks are logged instead of returned to callers.

### Added

- `CheckFunc`, a context-aware custom check. Its context is cancelled when the
  dependency's timeout expires, so timed-out checks no longer leak goroutines.
- `SlowThreshold` on `DependencyDescriptor` to tune when a successful HTTP
  check is reported as `Warning`.

### Changed

- The health check fails closed: a custom check returning `NotSet` or an
  unknown status is reported as `Critical` (HTTP 503). A service with no
  dependencies reports `OK` instead of `NotSet`.
- Concurrent requests to the handler share one run of the dependency checks.
- `Handler` panics at startup on descriptors that cannot be checked.
- A cancelled request returns 503 without a body instead of waiting for checks.
- Cancellation of a custom check is reported as cancellation, not as a timeout.
- Custom checks now report `request_duration_ms`.
- HTTP checks drain response bodies so connections are reused.
- The root module requires Go 1.26 instead of Go 1.27.1, and pins the
  `go1.27.2` toolchain for development builds. The workspace, example, test API
  and E2E modules require Go 1.27.2.
- Build images use Go 1.27.2 and `golang.org/x/net` is updated to v0.60.0 to
  pick up fixes for GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608 and
  GO-2026-6610 through GO-2026-6617 flagged by govulncheck.
- The status enum is hand-written; the `go-enum` generator is no longer needed.
- The format gate in the build fails on unformatted code instead of rewriting
  it, and `make test` no longer opens a browser.
- E2E tests require every dependency to be `OK` and no longer reach the public
  internet.

### Deprecated

- `StatusHandlerFunc` and `DependencyDescriptor.HandlerFunc`; use `CheckFunc`.

### Removed

- `tests/e2e/test-runner.sh`, which duplicated `build/build.sh`.

### Fixed

- `CheckDependencies` is exported and now documented in the README. The 1.1.0 entry below
  stating it was made internal was incorrect.

## [1.1.2] - 2026-09-09

### Changed

- Updated all modules, the workspace, and containerized build tooling to Go
  1.27.1.
- Updated runtime and test dependencies, including Testify 1.12.1, MongoDB Go
  Driver 2.9.0, and QUIC-Go 0.62.0.

## [1.1.1] - 2026-08-25

### Changed

- Consolidated build and E2E validation into the Docker-first `make build`
  workflow. It runs quality gates and race tests in the build image, starts
  health-gated Cassandra, RabbitMQ, and test API services with Docker Compose,
  runs the E2E test container, and cleans up the Compose resources afterward.
- CI now uses the same Docker-first build path instead of setting up Go and
  orchestrating E2E tests separately on the host.
- Updated the E2E Compose topology with service readiness checks, internal
  service networking, and a dedicated E2E test-runner container.

### Removed

- The former split Docker build and host-orchestrated E2E workflow, including
  the legacy E2E Compose definition.

## [1.1.0] - 2026-08-21

### Added

- Docker-first build support through `build/Dockerfile`,
  `build/build-docker.sh`, and the `make build-docker` target
- `SKIP_E2E` support in the build script for containerized unit-test and build
  runs

### Changed

- Root module and workspace Go directives updated to Go 1.26.6
- Root-module runtime and test dependencies updated, including Gin 1.12.0
- CI now runs the build in Docker and executes E2E tests separately with Go
  1.26.6
- E2E host ports moved to `9080`, `9142`, `5682`, and `15682` to reduce
  clashes with local services
- The E2E test API image now builds with the shared Go tooling image and runs
  as a non-root user

### Removed

- The exported `CheckDependencies` helper introduced in v1.0.1; dependency
  aggregation is internal again and consumers should use `Handler`
- The tag-driven GitHub release workflow

## [1.0.1] - 2026-01-28

### Added

- Exported `CheckDependencies` so callers could aggregate dependency results
  without the Gin handler

### Changed

- GitHub release publishing switched to the GitHub CLI and a release token

## [1.0.0] - 2025-11-24

### Added

- GitHub Actions CI workflow (.github/workflows/ci.yaml) with Go 1.24/1.25 matrix
  testing for automated build and test validation
- GitHub Actions release workflow (.github/workflows/release.yaml) for automated
  releases on tag push
- `TestHandlerNameField` test with 6 test cases to verify Name field population
  in Response struct

### Fixed

- `Name` field in Response struct now correctly populated (was documented but
  not being set)
- Go version requirement in README corrected from 1.25+ to 1.24+
- Custom dependency resource field example in README corrected to show actual
  populated value
- Added `NotSet` status to HTTP 200 OK status list in README documentation

## [0.9.1] - 2025-11-17

### Added

- Panic recovery for custom handlers prevents single faulty handler from crashing
  the service
- End-to-end testing for use and functionality from a "consumer's" perspective
- Comprehensive unit tests for edge cases and race conditions:
  - Context cancellation in Handler, executeHandlerWithTimeout, and checkURL
  - Thread-safe concurrent execution validation (race detector)
  - Handler timeout edge case (completion after timeout)
  - Panic recovery validation
  - StatusWarning switch case behavior
- Configurable timeout for HTTP dependency checks via `Timeout` field in
  `DependencyDescriptor`
- Request size limiting (1 MB) for HTTP requests to prevent memory exhaustion
  attacks
- TLS/HTTPS support for secure communication with dependencies

### Changed

- Dependency health checks now execute concurrently instead of sequentially,
  significantly improving response times for services with multiple dependencies
- HTTP status code behavior: Returns 200 OK when overall status is OK or Warning,
  503 Service Unavailable when overall status is Critical
- Documentation improvements: Fixed syntax errors in code examples, improved
  clarity and formatting

### Fixed

- Unchecked error from r.Body.Close() at heartbeat.go:235 (golangci-lint critical
  issue)
- If-else chain refactored to tagged switch statement for better maintainability
  (staticcheck violation)
- Custom handler functions now respect timeout configurations, preventing
  indefinite hangs that could block health check endpoints
- Health check operations now properly support context cancellation, allowing
  graceful handling of client disconnections and request timeouts
- Custom dependency results now consistently populate the Resource field in API
  responses, matching the behavior of HTTP dependencies
- Documentation inaccuracies corrected: default timeout is 10 seconds (not 5),
  HTTP status codes are 200 for OK/Warning and 503 for Critical (not 500),
  removed incorrect claim about 1MB request body limiting

### Improved

- Test coverage increased from 83.8% to 91.0%
- Function-level coverage improvements:
  - Handler: 85.7% → 100%
  - checkDeps: 95.2% → 100%
  - executeHandlerWithTimeout: 90.9% → 100%
  - checkURL: 71.7% → 79.2%
- All tests pass with race detector enabled
- Zero golangci-lint issues in production code
- Refactored exports_test.go to use clean variable assignment instead of wrapper
  functions

### Security

- HTTP request bodies are now limited to 1 MB to prevent memory exhaustion
  attacks
- Timeout protection prevents hanging connections with configurable timeouts
  (defaults to 10 seconds)
