# OpenClaw Desktop

**Version 1.1.0**

OpenClaw Desktop is a cross-platform desktop application for installing, configuring, and managing the [OpenClaw](https://www.openclawdesktop.com) AI agent. It provides a graphical interface for the full agent lifecycle: environment setup, gateway service control, AI model configuration, messaging channels, MCP servers, and skills.

Website: [https://www.openclawdesktop.com](https://www.openclawdesktop.com)

## Overview

OpenClaw Desktop wraps OpenClaw's Docker-based agent runtime in a native shell. Use it to install prerequisites, start and stop the gateway, monitor service health, configure providers and channels, and manage agent capabilities without working from the terminal.

The gateway listens on port **18789** by default (`http://localhost:18789`).

## Tech Stack

| Layer | Technology |
|-------|------------|
| Desktop shell | Tauri 2 |
| Backend | Rust |
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS |
| State | Zustand |

## Prerequisites

To build and run from source:

| Tool | Purpose |
|------|---------|
| [Node.js](https://nodejs.org/) | Frontend tooling and npm scripts |
| [Rust](https://rustup.rs/) | Tauri backend compilation |
| [Docker](https://www.docker.com/) | OpenClaw agent runtime |

Platform-specific Tauri dependencies (WebView2 on Windows, Xcode CLI tools on macOS, webkit2gtk on Linux) are also required. See the [Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/).

## Development Setup

```bash
git clone https://github.com/JuanQRCode/openclawdesktop.git
cd openclawdesktop

npm install
npm run tauri:dev
```

The first build compiles Rust dependencies and may take several minutes. Subsequent runs are faster.

The Vite dev server runs on port 1420; Tauri loads it automatically during development.

## Build

```bash
npm run tauri:build
```

Release artifacts are written to `src-tauri/target/release/bundle/`:

| Platform | Formats |
|----------|---------|
| macOS | `.dmg`, `.app` |
| Windows | `.msi`, `.exe` |
| Linux | `.deb`, `.AppImage` |

## Project Structure

```
openclawdesktop/
├── src-tauri/                 # Rust backend (Tauri)
│   ├── src/
│   │   ├── main.rs            # Application entry point
│   │   ├── commands/          # IPC handlers (config, installer, service, etc.)
│   │   ├── models/            # Shared data types
│   │   └── utils/             # Shell, platform, and file helpers
│   ├── Cargo.toml
│   └── tauri.conf.json
│
├── src/                       # React frontend
│   ├── api/                   # Tauri invoke bindings
│   ├── components/            # UI pages (Dashboard, AIConfig, Channels, etc.)
│   ├── hooks/                 # React hooks
│   ├── lib/                   # Shared utilities
│   ├── stores/                # Zustand state
│   └── styles/                # Global CSS (Tailwind)
│
├── public/
├── package.json
└── vite.config.ts
```

## Features

- **Setup wizard** — Detects the environment and guides installation of dependencies and OpenClaw.
- **Service control** — Start, stop, and monitor the gateway with status, logs, and health checks.
- **AI configuration** — Configure model providers and agent defaults through the GUI.
- **Channels** — Connect messaging platforms (Telegram, Discord, Slack, and others).
- **MCP and skills** — Manage Model Context Protocol servers and ClawHub skills.
- **Settings** — Gateway port, logging, compaction, tools, and configuration import/export.
- **Auto-update** — Built-in updater for release builds.

## License

MIT License. See `package.json` for the license declaration.
