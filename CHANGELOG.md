# Changelog

All notable changes to this project will be documented in this file.

## [2026-12-14]
### Fixed
- **Sumbreaker:** Increased BFS expansion cap from `60k` (`2s`) to `300k` (`5s`) without sliding over empty cells, fixing `Keine Lösung gefunden!` on complex 4x4 boards.

## [2026-12-03]
### Fixed
- **Sumbreaker:** Added support for addition tiles (`+2`, `+4`, etc.) in SVG text parsing and BFS merge evaluation.

## [2026-12-02]
### Fixed
- **Sumbreaker:** Scroll the board `<svg>` into view before reading tile coordinates.

## [2026-11-28]
### Fixed
- **Sumbreaker:** Replaced unguided `Array.shift()` BFS with a bucketed best-first search (`O(1)` head index) and a `250k` expansion cap to prevent browser tab freezes on 4x4 boards.
- **Sumbreaker:** Disallowed invalid moves onto empty (`null`) tiles so every planned step is a valid merge.

## [2026-11-27]
### Fixed
- **Sumbreaker:** Added support for multiplier tiles (`×2`, `×4`, etc.) in DOM parsing and BFS state-space search.
- **Sumbreaker:** Stabilized synthetic pointer drags by dispatching `pointermove` and `pointerup` on the initial `pointerdown` target, adding a midpoint move, and increasing the post-drop delay to `350ms` for merge animations.

## [2026-11-23]
### Changed
- Formatted all bookmarklets with readable line breaks in `README.md`.

### Added
- Initial release of LinkedIn game bookmarklets: `Queen Solver`, `Sumbreaker`, `Sudokill`, `Patchwork` (Beta), and `Zipextract` (Beta).
