# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.6](https://github.com/jvanbuel/pattrick/compare/v0.8.5...v0.8.6) - 2026-12-28

### Other

- update Cargo.lock dependencies

## [0.8.5](https://github.com/jvanbuel/pattrick/compare/v0.8.4...v0.8.5) - 2026-12-23

### Added

- *(cli)* publish to PyPI

## [0.8.4](https://github.com/jvanbuel/pattrick/compare/v0.8.3...v0.8.4) - 2026-12-23

### Other

- drop homepage, it duplicates repository

## [0.8.3](https://github.com/jvanbuel/pattrick/compare/v0.8.2...v0.8.3) - 2026-12-23

### Fixed

- *(cli)* make `pattrick update` work for symlinked and Homebrew installs

## [0.8.2](https://github.com/jvanbuel/pattrick/compare/v0.8.1...v0.8.2) - 2026-12-22

### Other

- update Cargo.lock dependencies

## [0.8.1](https://github.com/jvanbuel/pattrick/compare/v0.8.0...v0.8.1) - 2026-12-21

### Other

- keep Renovate out of release.yml, update self_update to 1.4

## [0.8.0](https://github.com/jvanbuel/pattrick/releases/tag/v0.8.0) - 2026-12-21

### Fixed

- skip Azure auth for pattrick update
- breaking tests

### Other

- [**breaking**] split into pattrick lib and pattrick-cli crates, release with release-plz and dist
- replace PNG logo with SVG
- Enhance README with organization detection details
- Update README.md
- add pattrick logo
- add CI
- Add rust-specific badges to README
- Add build pipeline status badge to README.md
- activate tar feature flags self_update
- Update README.md
- Add Linux installation instructions
- use chrono for timestamp
- add clap config
