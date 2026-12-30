# Changelog — `Pong-Android`

All notable changes to this project are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versioning follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Complete version control & release governance (`.gitignore`, `.gitattributes`, `VERSIONING.md`, `CONTRIBUTING.md`, `CHANGELOG.md`).

## [2.2.0] - 2026-12-30

### Changed & Fixed
- Restored the original clean matte 3D button styling (removed glossy top sheen).
- Added seamless slate court side rails with slim accent dividers around the centered `640x360` court (zero black bars).

## [2.1.0] - 2026-12-30

### Changed & Added
- Added glossy top sheen to `Button` class
- Added looping retro synth `bgm.ogg` synced to audio ducking
- Cached `_pause_overlay` surface

### Fixed (CI)
- Replaced missing `curl`/`unzip` with Python stdlib `urllib.request` + `zipfile` in `.github/workflows/build.yml` for reliable automated itch.io deploys inside `kivy/buildozer:latest`.

## [2.0.0] - 2026-12-29

### Added
- Bespoke arcade `itch.io` & `GitHub` badges
- Full publication assets & automated itch.io/GitHub releases

## [1.0.0]

- Initial Android port packaged with Buildozer + `pygame-ce`.
