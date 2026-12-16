# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2022-01-10

### Added

- Initial Release

### Changed

- Initial Release

### Removed

- Initial Release

## [1.1.0] - 2022-01-11

### Changed

- Default Ruby changed to 3.0.3.
- Default Postgres changed to 12.9.

## [1.2.0] - 2022-01-12

### Added

- Install Firefox option to test-rails.
- Install Java option to test-rails.

### Changed

- Fixed example.

### Removed

- Removed parallelism from test-rails and test-gem since breaking code coverage.

## [2.1.0] - 2022-02-18

### Changed

- Added caching to Rubocop runs

## [3.0.0] - 2022-02-22

### Changed

- Bumped dependency orbs to latest

## [3.0.1] - 2022-02-25

### Added

- Added lint-gem job appropriate for using with gems

## [3.1.1] - 2022-05-23

### Changed

- Stop using sudo to install openapi-enforcer-cli package

## [3.2.0] - 2023-01-30

### Added

- Adds extra_build_args param to docker/build.

## [4.0.0] - 2023-05-12

### Changed

- Default Ruby changed to 3.2.2.

## [4.1.0] - 2023-08-18

### Changed

- Updated to latest orbs.
- Enabled rerun-fail for ruby tests.

## [4.3.0] - 2025-01-27

### Changed

- Updated to latest orbs.
- Updated to Ruby 3.4.1.

## [4.4.0] - 2025-01-30

### Changed

- Add support for CodeCov (eventual replacement for CodeClimate, we hope)

## [4.5.0] - 2025-03-11

### Changed

- Remove support for CodeClimate

## [4.7.0] = 2026-03-20

### Changed

- Added optional job-level parallelism support back to `test-rails` and `test-gem`.
- Adds stylelint.
- Adds herblint.

## [4.8.0] = 2026-05-06

### Changed

- Updated ruby orb to 2.6.0.

## [4.9.0] = 2026-06-03

### Changed

- Updated docker orb to 4.0.0.
- Build docker images from amd64 and arm64 by default.

## [4.10.0] = 2026-06-08

### Changed

- Updated codecov orb to 6.0.0

## [4.11.0] = 2026-06-08

### Changed

- Added ability to configure node version.

## [5.0.0] = 2026-10-09

### Changed

- Updated to Ruby 4.0.7

## [5.1.0] = 2026-12-15

### Added

- `install-exiftool`, `install-libvips`, and `install-kakadu` commands, with matching options on `test-gem` and `test-rails`.
- `install-chrome` option to `test-gem`.
- `build-assets` option to `test-rails`, which runs `bin/rails test:prepare` to build JavaScript and CSS before the specs.

## [5.1.1] = 2026-12-15

### Fixed

- `build-assets` runs `bin/rails spec:prepare` in place of `bin/rails test:prepare`, which doesn't exist in apps that don't load `rails/test_unit/railtie`.

## [5.2.0] = 2026-12-16

### Changed

- **Breaking for `herblint` users:** `herblint` lints templates with the Herb linter (`@herb-tools/linter`) and then runs `herb analyze`, in place of `herb analyze` alone. Repositories using it must pin `@herb-tools/linter` exactly in package.json (matching their `herb` gem) and commit a yarn.lock; see the README.
- `herblint` warns when the `herb` gem and `@herb-tools/linter` versions differ.

### Added

- `path` and `node-version` options to `herblint`.
