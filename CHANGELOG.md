# Changelog

All notable changes to NIAC will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.66.27](https://github.com/krisarmstrong/niac-go/compare/v0.66.26...v0.66.27) (2026-01-27)


### Bug Fixes

* correct case sensitivity in device-editor component files ([f5eb787](https://github.com/krisarmstrong/niac-go/commit/f5eb787061033eeaaf3e3d5dc840280644e478bf))
* **lint:** resolve all 26 lint issues properly ([79ec597](https://github.com/krisarmstrong/niac-go/commit/79ec5977d4720a9ea989d8aadc36787bf4086af2))

## [Unreleased]

### Changed
- Migrated `pkg/` packages to `internal/` for better encapsulation
- Renamed `pkg/httpapi` to `internal/api`
- Moved `pkg/snmp` to `internal/protocols/snmp`
- Renamed `test/` to `tests/` for consistency
- Renamed `ui/src/context/` to `ui/src/contexts/` for consistency

## [0.1.0] - Initial Release

- Initial NIAC implementation
