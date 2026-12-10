# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres
to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- 2026-12-10: the bug report form is valid YAML. Its environment placeholder
  began with `@`, a character YAML reserves, so the form failed to parse.

### Security

- 2026-11-08: releases are published by the `publish` workflow through npm
  trusted publishing (OIDC). No npm token is stored anywhere, every release
  carries a provenance attestation, and only a `v*` tag on a commit already in
  `main` can publish. The release build runs without a dependency cache.
- 2026-11-08: installs refuse dependency versions younger than one day and
  versions whose publishing trust dropped (for example, provenance lost), and
  no dependency runs install scripts.
- 2026-11-08: Dependabot checks npm and GitHub Actions weekly; the repository
  has a code owner, and `main` and release tags cannot be force-pushed or
  deleted.
- 2026-11-08: Node 26 (current LTS) for CI, the lab and releases.
- 2026-12-10: releases are staged. The `publish` workflow runs
  `npm stage publish`, and a version goes live only after a maintainer approves
  it on npmjs.com with two-factor authentication. The package also refuses
  tokens that bypass two-factor authentication.

## [1.0.0] - 2026-10-15

First public release.

### Added

- `capsulePath` and `capsuleRingPath`: iOS-calibrated capsule outlines as SVG
  path data, available DOM-free from `@oubble/corners/geometry`.
- `roundedPath` and `roundedRingPath`: continuous corners for any radius, with
  Figma's corner smoothing (`IOS_SMOOTHING`, 0.6, by default).
- A partial `border-radius` on a mounted element becomes a continuous corner of
  that radius; `--corners-smoothing` sets how smooth.
- `mount`, `unmount` and `observe` in `@oubble/corners/core`, with no side effects.
- `@oubble/corners` entry that mounts every `[data-corners]` element on import.
- Strokes through `data-corners-stroke` and `--corners-stroke`; fill overrides
  through `--corners-fill`.
- Shadow DOM support, Content Security Policy compatibility and diagnostics
  `OUB001` to `OUB004`.
- IIFE build for `<script>` use from a CDN.

[Unreleased]: https://github.com/oubble/corners/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/oubble/corners/releases/tag/v1.0.0
