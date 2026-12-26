# Changelog

All notable changes to this project will be documented in this file.


The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [11.0.2] - 2026-12-26

### Added
- Allow Laravel 13 alongside Laravel 9 through 12. Laravel 13 requires PHP 8.3 or later; the package PHP minimum remains 8.1.

## [11.0.1] - 2025-06-04

### Removed
- Unused return statement from `Debounceable::handle`.
- `@return` annotation from `debouncedHandle`.

## [11.0.0] - 2024-06-23

### Changed
- Versions bump.

### Removed
- dbal library. No longer required on Laravel 11.

## [10.0.1] - 2024-06-23

### Changed
- Versions bump.

## [1.0.0] 2022-06-20

### Added

* Debounceable job.
* Throttleable job.
