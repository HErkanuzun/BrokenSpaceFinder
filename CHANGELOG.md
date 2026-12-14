# Changelog

All notable changes to Broken Space Finder. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.2] - 2026-12-14

### Added
- Opens inside Broken Hub 1.4 as a page of its window. It still works on its own as before; "Run as administrator" reopens it in its own window.

### Fixed
- The window got 31 pixels taller every time it was minimized or maximized and restored.

## [1.1] - 2026-11-06

### Changed
- Logo, name and the language / About buttons sit in a fixed header at the top, in the same place in every Broken app. They no longer move when you switch pages, and content always starts at the top instead of being centred vertically.
- New design, the same across the whole Broken family: a soft colour background, glass cards and buttons, and the window frame in the same style (no white Windows title bar; minimize / maximize / close are drawn by the app). Snapping, resizing from the edges, shadow and rounded corners still work. Dialogs use the same frame.

## [1.0] - 2026-11-05

First release.

### Added
- **Disk map**: scans a whole drive with `FindFirstFileEx` (a 500 GB SSD with 1.2 million files in about 15 seconds when warm, under 80 MB of memory), shows folders largest first with a coloured breakdown bar, lets you walk into folders (double-click / Backspace) and lists the 300 largest files on the drive. Shows how much space didn't appear in any folder (protected folders, System Restore).
- **Clean up**: temporary files, Windows Temp, crash dumps and error reports, Windows Update downloads, browser caches (Chrome, Edge, Brave, Opera, Firefox), Electron app caches, pip/uv/npm/NuGet/Yarn caches, old NeoStack versions, Unreal crash reports and logs, Recycle Bin, GPU shader caches, Unreal shared and project caches, hibernation file, NVIDIA recordings and old downloads. Each item has a risk label; safe ones come selected. Items whose program is running are skipped. "What will be deleted?" lists every path first.
- **App data**: size and last-change date of every AppData and home dot-folder; folders unchanged for 90+ days are flagged. Windows folders are shown but can't be deleted.
- **Programs**: installed programs with size and last use (UserAssist + Prefetch), sorting by size, last use or name, and "Uninstall…" through the program's own uninstaller.
- Protections against deleting Windows, Program Files, system areas, system files and main user folders. Permanent deletes ask you to type `SİL` / `DELETE`.
- Runs as a normal user; "Run as administrator" restarts the app elevated when needed.
- Turkish and English, dark theme, taskbar progress during scans, one running copy, installer and portable ZIP — same as the rest of the Broken family.
