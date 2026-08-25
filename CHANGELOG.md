# Changelog

All notable changes will be documented in this file following the [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) 
format. This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0]

### Changed

- **Breaking:** `validatorjs` is now an optional peer dependency rather than a direct dependency, and
  the ESM/CommonJS builds no longer register it for you. If you use the `.rules` modifier, install
  `validatorjs` yourself and call `wizard.setValidator(Validator)` before `Alpine.plugin(wizard)`.
  The CDN build is unaffected — it still picks up `window.Validator` automatically.

  As a direct dependency, `validatorjs` was resolved against this package's own version range, so
  consumers pinning a different 3.x release ended up with a second copy nested under the wizard.
  A peer dependency always uses the consumer's copy.

- Bundles no longer include `validatorjs` for consumers who don't use the `.rules` modifier.

## [1.2.0]

### Added

- Added new `current`, `percentage_int`, and `percentage_float` values to progress object

## [1.1.0]

### Added

- Added `progress()` helper
- Added `isIncomplete()` helper

## [1.0.0]

Initial release

[Unreleased]: https://github.com/glhd/alpine-wizard
[2.0.0]: https://www.npmjs.com/package/@glhd/alpine-wizard/v/2.0.0
[1.2.0]: https://www.npmjs.com/package/@glhd/alpine-wizard/v/1.2.0
[1.1.0]: https://www.npmjs.com/package/@glhd/alpine-wizard/v/1.1.0
[1.0.0]: https://www.npmjs.com/package/@glhd/alpine-wizard/v/1.0.0
