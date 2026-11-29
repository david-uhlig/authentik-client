# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-04-27

### Breaking Changes
See [Upgrade Instructions](UPGRADE.md#version-02x) for detailed upgrade instructions.

- Remove the `Authentik::ApiProxy` class. Call endpoints directly on the `Authentik::Client` instance instead, e.g. `client.core_users_list`.
- Shortened endpoint names on API groups are no longer supported. Use the full name, e.g. `client.core.core_users_list` instead of `client.core.users_list`.
- API group methods on `Authentik::Client` (e.g. `client.core`) now return an `Authentik::Api::<Group>Api` instance instead of an `Authentik::ApiProxy` instance.

## [0.1.1] - 2026-04-22

### Fixed
- Fix Railtie logger integration.

## [0.1.0] - 2026-04-08

### Added
- Initial release.

[Unreleased]: https://github.com/david-uhlig/authentik-client/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/david-uhlig/authentik-client/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/david-uhlig/authentik-client/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/david-uhlig/authentik-client/releases/tag/v0.1.0
