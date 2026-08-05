# Gazpacho Timer

Pomodoro timer for macOS. Lives in the tray. Built with Tauri 2, SolidJS, and Effect v4.

## What it does

- 25 min work / 5 min short break / 15 min long break (standard pomodoro)
- Tray icon — always accessible, shows current phase
- Small floating window — ring timer, phase label, round dots, controls
- Native macOS notifications when a phase ends
- Session history in SQLite — daily stats (completed, skipped, total focus time)
- Configurable durations via settings panel

## Status

Planning phase. See [plan.md](./plan.md) for the step-by-step build plan.

## Stack

| | |
|---|---|
| Native shell | Tauri 2 (macOS) |
| Frontend | SolidJS + Vite |
| Logic / async | Effect v4 |
| Settings | tauri-plugin-store |
| History | tauri-plugin-sql (SQLite) |
| Notifications | tauri-plugin-notification |

## Dev

```sh
cargo tauri dev
```

## Build

```sh
cargo tauri build
```

Produces `.app` + `.dmg` in `src-tauri/target/release/bundle/`.
