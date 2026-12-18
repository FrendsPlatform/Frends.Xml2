# Changelog

## [2.5.0] - 2026-12-17

### Changed

- The task now uses a different SaxonCS version depending on the .NET target framework of the Frends Process:
  - Processes targeting .NET 8 use SaxonCS 12.5.0.
  - Processes targeting .NET 10 use SaxonCS 12.10.0.
- Updated dependencies to address security vulnerabilities

## [2.4.0] - 2026-12-08

### Important

- This package adds migration file (migration.json) for automatic migration. At the time of writing, this Frends feature
  is not available and will be added in a future Frends release.

### Changed

- Added .NET 10 alongside .NET 8 for the Task and tests.
- Updated Frends.Saxon.Activation from 1.1.4 to 1.2.0 and SaxonCS from 12.5.0 to 12.10.0.
- Updated other project dependencies to maintain up-to-date versions.

## [2.3.0] - 2026-11-03

### Added

- Added `ThrowErrorOnFailure` and `ErrorMessageOnFailure` options. By default the Task still throws on failure as
  before; when `ThrowErrorOnFailure` is disabled, the Task returns the failure details in the `Error` property instead.
- Added `Success` and `Error` properties to the Task result.

### Changed

- Upgraded the Task to target .NET 8.

## [2.2.0] - 2026-07-14

### Changed

- Updated outdated repository URLs

## [2.1.0] - 2026-02-12

### Fixed

- Prevent XML External Entity (XXE) attack, by adding option to disable External Entities

## [2.0.0] - 2025-04-08

### Added

- Upgrade dependencies
    - Saxon 12.0.0 -> 12.5.0
    - Newtonsoft.Json 12.0.3 -> 13.0.3
- Adding option `SchemaAware`, with default value `false`
    - The default value the same as was before, so this will not break existing task usage.
- [Breaking] Adding option `SchemaValidationMode`, with default value `None`
    - The default value `None` is different from the previously used `Lax` mode.
    - To maintain the same behavior as before, set `SchemaValidationMode` to `Lax`.

## [1.1.0] - 2023-08-14

### Added

- Added option to return raw xml data instead of JToken.

## [1.0.1] - 2023-01-20

### Fixed

- Fixed `text()` query handling, so task no longer crashes (issue #13)

## [1.0.0] - 2023-01-19

### Added

- Initial implementation
