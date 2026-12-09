# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-09

### Added
- **Old Screenshots**: a smart category for screenshots older than 1, 3, 6 or 12 months that were
  not opened again since (using the last-opened date macOS records for files, plus views inside
  the app), with one button to move them all to the Trash.
- Optional **automatic cleanup**: once a day, old screenshots are moved to the Trash
  (off by default; kept screenshots are never touched).
- **Permission check**: before macOS asks for access the app explains what will be asked and why;
  afterwards it warns when Photos access ("all photos") or folder
  access is missing, and Settings lists each permission with a button that opens the right
  System Settings list; the state is checked again when you return to the app.

### Changed
- **Quick Tidy** now clears everything the settings allow in one pass: all but the best shot of
  each similar group, old screenshots and (optionally) *Safe to Delete* ones. What it includes is
  chosen in Settings; a preview lists what goes and why before anything is deleted.

## [0.1.1] - 2026-11-25

### Changed
- Minimum macOS raised from 11 to **13 Ventura** (needed for Korean text recognition and the UI's
  WebKit features). Apple silicon only; Intel Macs are not supported.

### Documentation
- System requirements in the README.
- README screenshots (main window, search, Quick Tidy, settings) rendered from synthetic demo data.

## [0.1.0] - 2026-11-25

First release.

### Added
- Find screenshots across the Mac (Spotlight + name patterns), in folders of third-party capture
  apps (auto-detected), and in the Photos library via PhotoKit.
- Live updates: watches screenshot folders and analyzes new screenshots as they appear.
- On-device analysis: text recognition (Korean/English), barcodes/QR, Vision image classification,
  and picture descriptions with Apple's on-device foundation model (macOS 27+).
  Analysis runs once, is cached, and resumes after an interruption; a progress window covers the
  first run.
- Smart categories: *Safe to Delete* and *Personal Info*, with tag filters.
- Spotlight-style search (`⌘F`) by text, picture content, app, device or tag, in four languages.
- Similar screenshots grouped by Vision feature prints and capture time; side-by-side compare;
  **Quick Tidy** keeps the best shot per group.
- Organize into dated folders; Photos items are exported and then removed from Photos.
- Device detection (iPhone/iPad/Mac/Apple Watch) and app detection (Instagram, YouTube,
  web browser, messenger, code editor, …).
- Manual category corrections and *Keep* marks.
- Liquid Glass design (native sidebar on macOS 26+), light/dark theme, responsive toolbar,
  menu-bar icon and menu; the app stays in the menu bar when the window is closed.
- Settings: theme, language (English, 한국어, 日本語, Español), organize folder and layout,
  macOS screenshot location, search scope, analysis options, cache management.

[Unreleased]: https://github.com/hoyakdh/clear-screenshot/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/hoyakdh/clear-screenshot/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/hoyakdh/clear-screenshot/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/hoyakdh/clear-screenshot/releases/tag/v0.1.0
