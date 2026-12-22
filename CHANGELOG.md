# Changelog

Dates are in ISO format. App versions follow the Windows and Android builds. The website is updated continuously.

## 0.3.1 (preview), 2026-12-22

### Changed

- The product is called Terraform Hub everywhere: website, Windows app, installer, shortcuts and Android app.
- Updating on Windows replaces the old "Terraform" shortcuts and startup entry.

### Added

- [Privacy policy](https://terraform-board-hub.vercel.app/privacidade) and [terms of use](https://terraform-board-hub.vercel.app/termos) on the website, in Portuguese.

## 0.3.0 (preview), 2026-12-22

First public release.

### Added

- Everything you create follows your account across the web, Windows and Android: projects, chats, notes, spreadsheets, images and document text.
- Changes made offline are sent when the connection returns.
- A Windows installer of our own, with shortcuts, terms and an uninstaller that asks before removing local data.
- An Android app that opens on Mind and works offline.
- MCP connections with one key per tool, read-only or allowed to suggest changes.
- The `terraform-hub` skill for AI tools.

### Fixed

- Android sign-in returns to the app and goes straight to the Google account picker.

### Known limits

- The Windows installer is unsigned, and SmartScreen warns about it.
- The APK has a test signature. The final version will need a reinstall, so make sure your notes have synced first.
