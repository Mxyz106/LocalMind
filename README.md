
# LocalMind

A minimal, futuristic, **offline-only** notes app for Windows. Built with **Tauri v2 (Rust)** + **React/TypeScript**. No accounts, no telemetry, no network calls — everything is stored locally next to the app.

[![Tauri v2](https://img.shields.io/badge/Tauri-v2-000000?logo=tauri&logoColor=white)](https://tauri.app/)
[![Rust](https://img.shields.io/badge/Rust-stable-000000?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![SQLite](https://img.shields.io/badge/SQLite-FTS5-07405E?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Windows](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)](https://www.microsoft.com/windows/)

---

## Table of Contents

- [Features](#features)
- [Privacy](#privacy)
- [Tech Stack](#tech-stack)
- [Development](#development)
  - [Prerequisites](#prerequisites)
  - [Frontend only](#frontend-only)
  - [Build the executable](#build-the-executable)
  - [Building in this environment](#building-in-this-environment)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Roadmap / Known Limitations](#roadmap--known-limitations)

---

## Features

- **Notes with Markdown** — preview-first editing (`Ctrl+E` to edit)
- **Folders, pinning, archive** — organize your notes your way
- **Manual-only trash** — nothing deleted accidentally
- **Full-text search** — SQLite FTS5 for instant note search
- **Local attachments** — file picker or drag-and-drop (files copied into app data, no size limit)
- **In-app reminders** — Windows notifications
- **Export & backup** — export notes/folders to .md, full JSON backup/restore
- **8 theme templates** — Light/Dark/System modes with accent override
- **App-level password lock** — Argon2 hash protection
- **Global quick capture** — `Ctrl+N`
- **Command palette** — `Ctrl+K`

## Privacy

LocalMind has no HTTP client and no analytics. All data lives in a LocalMind-data folder next to the executable (or %APPDATA%\LocalMind if that folder is read-only).

> The password is an **app lock, not disk encryption** — the database file itself is plain SQLite.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Shell | Tauri v2 + Rust (MSVC) |
| Frontend | React 18 + TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS v3 + PostCSS |
| Editor | @uiw/react-md-editor |
| State | Zustand |
| Animations | Framer Motion |
| Database | SQLite (FTS5) |
| Icons | Lucide React |

## Development

### Prerequisites

- Node 18+
- Rust (stable) with the **MSVC toolchain** on Windows

### Frontend only

```bash
npm install
npm run dev
```

### Typecheck + build frontend

```bash
npm run build
```

### Build the standalone (portable) executable

```bash
npm run tauri build
```

Tauri v2 has no dedicated "portable" bundle target, so bundling is disabled. The build produces a single standalone executable at src-tauri\target\release\localmind.exe. Copy that .exe anywhere (including a USB drive) and run it — LocalMind creates its LocalMind-data folder next to it. No installer, no registry entries.

### Building in this environment

The Windows SDK headers/libs were not installed system-wide, so the MSVC linker could not find kernel32.lib. The needed SDK packages were downloaded from NuGet and extracted to %TEMP%\winsdk-extract. Use the included batch scripts, which wire up the compiler, SDK INCLUDE/LIB paths, rc.exe, and cargo automatically:

- build-native.bat check --manifest-path src-tauri\Cargo.toml — Rust typecheck
- build-native.bat test --manifest-path src-tauri\Cargo.toml --bin localmind — Rust unit tests
- build-release.bat — frontend + release .exe

These scripts depend on the extracted SDK in %TEMP%. If that folder is cleaned up, either re-extract the SDK packages there or install the Windows SDK normally via the Visual Studio Installer, after which plain npm run tauri build will work.

> If you later want an installer, set bundle.active to true and bundle.targets to ["nsis"] in src-tauri/tauri.conf.json.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | Quick capture (global) |
| `Ctrl+Shift+N` | New note |
| `Ctrl+E` | Toggle edit / preview |
| `Ctrl+K` | Command palette |
| `Ctrl+F` | Focus search |
| `Ctrl+Shift+F` | Toggle focus mode |

## Roadmap / Known Limitations

- Reminders show only while the app is running (in-app only, by design).
- The app icon is a placeholder and will be replaced later.
- Attachments are listed under each note; inline Markdown image rendering of copied attachments is not wired up yet.
- No auto-update (offline by design).

---

Built with ❤️ by [Mxyz106](https://github.com/Mxyz106)
