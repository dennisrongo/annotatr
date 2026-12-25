# Development

[Back to the README](../README.md)

## Prerequisites

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **Rust** - [Install via rustup](https://rustup.rs/)
- **Platform-specific build tools**:
  - **macOS**: Xcode Command Line Tools (`xcode-select --install`)
  - **Windows**: Microsoft C++ Build Tools
  - **Linux**: Refer to your distro's documentation for WebKit2GTK dependencies

## Run it

1. Clone the repository:
   ```bash
   git clone https://github.com/dennisrongo/annotatr.git
   cd annotatr
   ```

2. Run the initialization script:
   ```bash
   ./init.sh
   ```

   This checks prerequisites, installs dependencies, and starts the development server.

   Or manually:

   ```bash
   npm install
   npm run tauri:dev
   ```

## Project Structure

```
annotatr/
├── src/                  # Frontend (React + TypeScript)
│   ├── main.tsx          # Settings window entry
│   ├── panel-main.tsx    # Floating toolbar entry
│   ├── overlay-entry.tsx # Drawing overlay entry
│   ├── App.tsx           # Settings window UI
│   ├── components/       # Overlay and Toolbar components
│   ├── lib/              # Drawing, storage, and shape-editing utilities
│   └── types/            # Shared shape/type definitions
├── src-tauri/            # Backend (Rust, Tauri 2)
│   ├── src/              # Window management, hotkeys, persistence
│   └── Cargo.toml        # Rust dependencies
├── init.sh               # Development setup script
└── README.md             # This file
```

The app runs as three Tauri windows: the **settings window**, the **floating toolbar**, and a transparent fullscreen **overlay** where shapes are drawn.

## Available Scripts

- `npm run tauri:dev` - Start the app in development mode
- `npm run tauri:build` - Build production binaries
- `npm run dev` / `npm run build` - Frontend-only Vite dev server / build

## Building for Production

```bash
npm run tauri:build
```

Built binaries land in `src-tauri/target/release/bundle/`. This is an **unsigned** build for local testing — Gatekeeper will warn other users it's from an unidentified developer.

> Auto-update artifacts are enabled (`bundle.createUpdaterArtifacts`), so `tauri build` needs the updater signing key in the environment (`TAURI_SIGNING_PRIVATE_KEY`). The release script ([RELEASE.md](RELEASE.md)) sets this for you; for a quick local build without it, temporarily set `createUpdaterArtifacts` to `false`.

## Release

[RELEASE.md](RELEASE.md) is the full runbook: certificates, notarization, the signed macOS and Windows builds, and auto-updates.

> **Note:** Annotatr uses macOS private APIs for its transparent overlay (`macOSPrivateApi`), so it is distributed via Developer ID + notarization rather than the Mac App Store.

## Technology Stack

- **Frontend**: React 18 with TypeScript (Vite)
- **Sketchy rendering**: [rough.js](https://roughjs.com/)
- **Backend**: Tauri 2 (Rust)
- **Storage**: Tauri persistent storage (settings survive restarts)
