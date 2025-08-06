# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] – 2025-08-06

### Added
- Centralized font metadata in a new `info.toml` (license, published year, foundry, family, summary and designer).
- New UFO source directory `font/Hangul.ufo/` with:
  - `fontinfo.plist` for UFO metadata  
  - `features.fea` defining kerning and GDEF lookups  
  - Complete set of `.glif` glyph files (uppercase, lowercase, symbols, punctuation).
- Updated `LICENSE.txt` to the SIL Open Font License 1.1, including reserved font name “Libre Baskerville” and refreshed copyright blocks.
- Updated README specimen to reference the local `./specimen.png`.

### Changed
- `fontform` changed from `"Display"` to `"Geometric Sans"`.
- `published` year updated from 2011 to 2017 and `foundry` changed from “Tyler Finck” to “Velvetyne” in `info.toml`.
- Repository reorganized to follow the Unified Font Repository layout.
- Removed legacy `COPYRIGHT.md` and `FONTLOG.md` in favor of consolidated metadata.

### Removed
- Embedded license preamble and boilerplate in source files (now fully centralized in `LICENSE.txt`).

---

[1.0.0]: https://github.com/REPO_OWNER/PROJECT_NAME/compare/...v1.0.0 (Comparing agaisnt the start of the project)
