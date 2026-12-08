# Flexberry ORM GisMSSQLDataService Changelog
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]
### Added

### Fixed

### Changed

## [3.0.0] - 2026-12-07

### Changed
- Updated `Microsoft.Spatial` up to 7.10.0.
- Updated `NewPlatform.Flexberry.ORM` up to 8.0.0.
- Updated `NewPlatform.Flexberry.ORM.PostgresDataService` up to 8.0.0.
- Changed constructor of `GisPostgresDataService` for Dependency Injection support (added `IBusinessServerProvider`).

## [2.1.1] - 2023-06-08

### Fixed
- Error with second extra sql replace.

## [2.1.0] - 2023-05-18
### Added
- Feature GeoDistance is implemented.

### Fixed
- Fix geography- and geometry-functions issues.

### Changed
- Updated `NewPlatform.Flexberry.ORM` up to `6.1.0`.
- Updated `NewPlatform.Flexberry.ORM.PostgresDataService` up to `6.1.0`.

## [2.0.0] - 2021-06-02

### Added

1. .NET Standard 2.0 implementation.

## [1.0.0] - 2021-06-02

### Added

* <README.md>
* <CHANGELOG.md>
* <LICENSE.md>
* Publish source code to GitHub public repository.
* Read and write support for geography type.
* Support geography type for LINQProvider.
* Constructor overrides with security manager.
* Geometry type support.

