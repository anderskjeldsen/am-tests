# am-tests changelog

The assertion library (`Am.Tests.Assert`) AmLang tests use. Redmine numbers are
issues in the private tracker.

## [Unreleased]

### Changed

- **The macos and linux-x64 build targets name `floatingPoint`** (2026-11-11, #247). amlc 0.16.0 no longer enables every feature for a target without `features:`, and Assert's Double overloads are `#require floatingPoint`.
- **`test-builds/` and `builds-v2/` are ignored**, as in am-lang-core (2026-11-08).
