# Changelog

All notable changes to this protocol are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the protocol adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Pre-1.0 caveat.** Until v1.0.0, the protocol is considered unstable. Every
> `0.x.0` increment may contain breaking changes; patch versions (`0.x.y` →
> `0.x.z`) remain compatible. The reference implementation in
> `colmena-edge` and the cloud will continue to support the previous minor
> for at least one cycle so installers in the field have time to update.

## [Unreleased]

## [0.1.0-alpha] — 2026-05-24

### Added

- Initial scaffolding of the protocol repository.
- High-level architecture and design principles in `README.md`.
- Folder layout: `docs/`, `schemas/`, `examples/`, `conformance/`.
- First-cut spec in `docs/wire-protocol.md` covering the eight core message
  types (four edge → cloud, four cloud → edge).
- Plugin SDK gRPC contract in `schemas/proto/plugin.proto`.
- Offline-semantics contract in `docs/offline-semantics.md`.
- Glossary of terms in `docs/glossary.md`.
- Apache License 2.0.

### Notes

This release is an _alpha_. The wire formats and plugin SDK methods are
likely to change as we exercise them with the reference implementation. Do
not build production hardware against this version — wait for `0.1.0`.

[Unreleased]: https://github.com/colmenaresidencial-cmd/colmena-edge-protocol/compare/v0.1.0-alpha...HEAD
[0.1.0-alpha]: https://github.com/colmenaresidencial-cmd/colmena-edge-protocol/releases/tag/v0.1.0-alpha
