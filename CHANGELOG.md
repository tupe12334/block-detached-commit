# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Repository discovery and hooks directory resolution now use `gix`. `GIT_DIR`, bare repositories and `core.hooksPath` are honored.

### Added
- Initial CHANGELOG file.
- `linecheck.yml` and a `linecheck` CI job (pinned v1.2.2 release binary) that enforce per-file line-count limits (warn 200 / error 400).
