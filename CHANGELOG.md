# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.4] - 2026-12-14

### Changed

- Docker Publish now publishes full semver image tags (`1.0.4`, `v1.0.4`, `1.0`, `1`) alongside `latest` on release tags.
- Pinned compose files and documentation to `drumsergio/web-mirror:1.0.4`.
- Upgraded the Edge base image from `selenium/standalone-edge:155.0` to `158.0` and updated Python dependencies since `1.0.3`.
- Migrated documentation to Zensical and refreshed documentation checks and pages.

## [1.0.3] - 2026-10-20

### Security

- Stopped trusting the eight eMudhra (emSign) intermediates revoked on 2026-10-18 for a key compromise in every client: pinned `certifi` to `2026.10.19` for `requests`, upgraded Ubuntu's `ca-certificates` to `20260816ubuntu0.24.04.1`, and added a managed `CADistrustedCertificates` policy for Edge and Playwright's Chromium.

### Changed

- `src/main2.py` now launches full Chromium (`channel="chromium"`), because the default headless shell reads no browser policies.
- Upgraded the base image to `selenium/standalone-edge:155.0` and updated Python dependencies since `1.0.2`.

## [1.0.2] - 2026-09-29

### Added

- First release with a versioned Docker image: `drumsergio/web-mirror:1.0.2` (earlier releases only reached Docker Hub as `latest`).

### Changed

- Upgraded the base image from `selenium/standalone-edge:147.0` to `153.0`.
- Updated Python dependencies: `playwright` from `1.58.0` to `1.63.0`, `selenium` from `4.43.0` to `4.49.0`, `requests` from `2.33.1` to `2.34.2`, `requests-cache` from `1.3.1` to `1.3.3`, `beautifulsoup4` from `4.14.3` to `4.15.0`, and `pytest` to `>=9.1.1`.
- Switched CI to GitHub-hosted runners and updated GitHub Actions to their current major versions.

## [1.0.1] - 2026-04-27

### Added

- Added a `pytest` test suite with CI and Codecov coverage tracking.
- Added Docker Hub publish and README sync workflows (`linux/amd64`).
- Added `SECURITY.md` and Dependabot configuration.

### Changed

- Upgraded the base image from `selenium/standalone-edge:145.0` to `147.0` (previously upgraded from `121.0` to `145.0`).
- Updated `pytest` requirement from `>=7.0` to `>=9.0.3` and `pytest-cov` from `>=4.0` to `>=7.1.0`.
- Updated Python dependencies (`selenium`, `requests`, `lxml`).

## [1.0.0] - 2026-03-10

### Added

- Initial release: mirror webpages to local HTML files with Playwright and Selenium, and serve the offline copy with nginx (`src/`, `Dockerfile`, `docker-compose.yaml`, `docker-compose-worker.yml`, `nginx/default.conf`).

[Unreleased]: https://github.com/GeiserX/web-mirror/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/GeiserX/web-mirror/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/GeiserX/web-mirror/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/GeiserX/web-mirror/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/GeiserX/web-mirror/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/GeiserX/web-mirror/releases/tag/v1.0.0
