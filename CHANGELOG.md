# Changelog

All notable changes to **ComfyUI-PersianText** are documented in this file.

## [2.0.2] - 2026-11-23

### Fixed
- Forced Pillow's `BASIC` layout engine to prevent double-bidi reversal of Persian/Farsi and Arabic text when Pillow is built with Raqm/FriBidi support (#4).

### Added
- Python syntax check CI workflow (`.github/workflows/ci.yml`).
- Structured GitHub issue templates for bug reports and feature requests.
