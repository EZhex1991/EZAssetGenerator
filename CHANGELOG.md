# Changelog

## [Unreleased]

### Fixed

- Fixed nested property drawers keeping a stale target after Undo, prefab revert or script assignment, which could apply edits to the previously referenced object.

## [1.0.2] - 2026-11-24

### Changed

- Synchronized the shared nested editor drawer implementation.

## [1.0.1] - 2026-11-19

### Removed

- Removed Unity 2018.2 and earlier compatibility branches for TGA texture encoding.

## [1.0.0] - 2026-11-19

### Added

- Initial Unity Package Manager release.
- Added package metadata and sample registration.
- Added English documentation.

### Changed

- Moved documentation images to `Documentation~/Images`.
- Moved example assets to `Samples~/Demo`.
- Updated assembly definition root namespaces.
