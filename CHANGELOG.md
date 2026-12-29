# Changelog

# 5.1.7 - 2026-12-29

### Changed
- Updated Microsoft.AspNetCore.Diagnostics to version 2.3.15.
- Updated System.Text.Encodings.Web to version 10.0.16.
- Updated Microsoft.Extensions.Logging to version 10.0.16.
- Updated Microsoft.Extensions.Logging.Abstractions to version 10.0.16.

# 5.1.6 - 2026-11-23

### Changed
- Updated Microsoft.AspNetCore.Diagnostics to version 2.3.14.
- Updated Microsoft.Extensions.Logging to version 10.0.15.
- Updated Microsoft.Extensions.Logging.Abstractions to version 10.0.15.
- Updated System.Text.Encodings.Web to version 10.0.15.

# 5.1.5 - 2026-11-09

### Changed

- Updated System.Text.Encodings.Web dependency to version 10.0.14 to address security vulnerability.

## 5.1.4 - 2026-11-02

### Added
- No new functionality added

### Removed
- No functionality removed

### Changed
- Updated System.Text.Encodings.Web dependency to version 10.0.13.
- Updated Microsoft.Extensions.Logging dependency to version 10.0.14.
- Updated Microsoft.Extensions.Logging.Abstractions dependency to version 10.0.14.
- Updated Microsoft.AspNetCore.Diagnostics dependency to version 2.3.13.
- Updated Microsoft.NET.Test.Sdk dependency to version 18.11.0.

## 5.1.3 - 2026-05-05
### Added
- No functionality changed

### Removed
- Consolidated indvidual CHANGELOG.md files into a solution-level one.
- Consolidated individual `.csproj` versioning into `Directory.Build.Props`

### Changed
- Upgraded test project to .NET 10.
- Upgraded all packages to the latest versions.
- Moved Audacia.ExceptionHandling.AspNetCore CHANGELOG.md content to solution level.
- Registered shared package `README.md`.

## 5.1.2 - 2024-12-10
### Added
- No new functionality added

### Removed
- No new functionality removed

### Changed
- Added a `Directory.Build.props` file with one version for the solution

## 5.1.1 - 2024-10-23
### Added
- CHANGELOG.md file added

### Changed
- README.md updated to include CHANGELOG.md reference

## 5.1.0 - 2023-07-12
### Added
- Added icons to packages

### Changed
- Upgraded Audacia.CodeAnalysis.Analyzers package

## 5.0.0 - 2022-01-28
### Added
- No new functionality added

### Removed
- Removed Newtonsoft.Json dependency

## 4.0.0 - 2021-11-25
### Added
- No new functionality added

### Changed
- BREAKING CHANGE: Consolidate error result types into a single type to improve swagger schema generation 

## 3.0.0 - 2021-08-20
### Added
- No new functionality added

### Changed
- Refactored code for readability
- Updated handlers to return a standardised exception class containing a collection of error classes
- Auto generated customer reference numbers and logged them to application insights
- Updated dependencies
- Updated documentation

## 2.0.0 - 2020-11-16
### Added
- No new functionality added

### Changed
- Rewrote exception handling

## 1.1.0.0 - 2020-04-30
### Added
- No new functionality added

### Changed
- Updated build pipeline name to data.version format
