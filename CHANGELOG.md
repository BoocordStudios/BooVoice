# Changelog

All notable changes to BooVoice are documented in this file.

The project follows [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-12-27

### Security

- Updated undici to 6.29.1 and ws to 8.23.2 to address high-severity vulnerabilities.

### Changed

- Updated discord.js to 14.28.0 and dotenv to 18.0.9.
- Updated actions/setup-node to 7.2.0 for CI.

## [1.0.0] - 2026-09-01

### Added

- Temporary personal voice channels created from a configurable lobby
- Automatic cleanup when a personal channel becomes empty
- Per-server lobby, destination category, and name-template configuration
- Owner-only `/limit` and `/rename` commands
- Persistent local configuration and ownership state
- Automated tests, dependency auditing, and CI for Node.js 22 and 24

[1.0.1]: https://github.com/BoocordStudios/BooVoice/releases/tag/v1.0.1
[1.0.0]: https://github.com/BoocordStudios/BooVoice/releases/tag/v1.0.0
