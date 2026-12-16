# Changelog

## [1.4.0] - 2026-12-08
### Changed
- Added .NET 10 alongside .NET 8 for the Task and tests.
- Updated project dependencies

## [1.3.0] - 2026-11-03
### Changed
- Added `Options` parameter to the Task.
- The Task result now includes `Success` and `Error` properties.
- Added `ThrowErrorOnFailure` and `ErrorMessageOnFailure` options for controlling error handling.
- Upgraded the Task to target .NET 8.

## [1.2.0] - 2026-07-14
### Changed
- Updated outdated repository URLs

## [1.1.0] - 2025-03-25
### Changed
- Update packages:
  System.ComponentModel.Annotations  4.7.0  -> 5.0.0
  coverlet.collector                 3.1.2  -> 6.0.4
  Microsoft.NET.Test.Sdk             16.6.1 -> 17.13.0
  nunit                              3.12.0 -> 4.3.2
  NUnit3TestAdapter                  3.17.0 -> 5.0.0

## [1.0.1] - 2024-02-20
### Changed
- Refactored code to enable simple json transformation.
- Added feature to add default xml declaration if it's not provided in the json input.
- Updated documentation.
- Added [DisplayFormat(DataFormatString = "Json")] annotation to the input json field.
- Added more tests for different situations.

### Updated
- Newtonsoft.Json to version 13.0.3.

## [1.0.0] - 2023-11-28
### Changed
- Initial implementation
