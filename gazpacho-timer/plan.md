# Gazpacho Timer — Build Plan

Pomodoro timer for macOS. Tauri 2, SolidJS, Effect v4.

**Rules:**
- Small steps. Test each step before moving.
- Each step: build → why → test.
- Big step = split in half.

---

## Stack

| layer | choice |
|---|---|
| native shell | Tauri 2 (macOS only) |
| frontend | SolidJS + Vite |
| logic / async | Effect v4 (streams, schedules, services) |
| settings | tauri-plugin-store (JSON) |
| history DB | tauri-plugin-sql (SQLite) |
| notifications | tauri-plugin-notification |
| language | TypeScript (frontend) + Rust (Tauri commands) |

---

## Timer Model

Standard pomodoro:
- Work: 25 min
- Short break: 5 min
- Long break: 15 min (after every 4 work rounds)

Phase transitions: notify + wait for user to start next phase. No auto-start.

---

## Step 1 — Scaffold Tauri 2 + SolidJS + Vite

**Build:**
- `cargo tauri init` with SolidJS frontend template
- Install: `@tauri-apps/api`, `solid-js`, `vite-plugin-solid`
- Install Effect v4: `effect`, `@effect/platform`, `@effect/platform-browser`
- `src/` structure:
  - `main.tsx` — SolidJS root
  - `App.tsx` — top-level component
  - `timer/` — Effect timer logic (empty stubs)
  - `ui/` — SolidJS components (empty stubs)

**Why?** need the shell before writing any logic. get tools wired first.

**Test:** `cargo tauri dev` — blank window opens, no console errors.

---

## Step 2 — Effect Timer Core (State Machine)

**Build:**
- `timer/phases.ts` — union type: `Work | ShortBreak | LongBreak`
- `timer/state.ts` — `TimerState`: `{ phase, remainingMs, round, status: idle | running | paused }`
- `timer/service.ts` — `TimerService`:
  - `start()`, `pause()`, `skip()`, `reset()`
  - internal `Stream<TimerState>` driven by `Schedule.spaced(1000ms)`
  - phase transitions fire an `Effect.Deferred` that callers await before moving to next phase
  - all logic pure Effect, no `setInterval`, no mutation
- Unit tests with `vitest` — tick count, phase transition sequence, pause/resume

**Why?** timer is the core. isolate it completely. test it without Tauri or UI.

**Test:** vitest passes. manually drive `TimerService` in a script, see state changes logged.

---

## Step 3 — Tray Icon Shell

**Build:**
- `tauri.conf.json`: `systemTray` config, placeholder icon
- Tray menu items: Show Window, Pause/Resume, Skip, Quit
- Tray menu state reflects `TimerService` status (Running / Paused / Idle)
- Tauri commands: `tray_pause`, `tray_resume`, `tray_skip` → call into frontend Effect runtime via Tauri events

**Why?** timer must be usable without opening the window. tray is the always-on control.

**Test:** tray icon appears. menu shows correct state. Quit works.

---

## Step 4 — Floating Window UI (SolidJS)

**Build:**
- Small window (320×400), no standard titlebar, rounded corners
- `ui/TimerRing.tsx` — SVG ring shows remaining time, animates per tick
- `ui/PhaseLabel.tsx` — "Work", "Short Break", "Long Break"
- `ui/RoundDots.tsx` — 4 dots, filled = completed rounds
- `ui/Controls.tsx` — Start / Pause / Skip buttons
- Window: always on top, hides on blur (Tauri window config)

**Why?** user needs to see timer state at a glance. window is the visual anchor.

**Test:** open window. ring renders. phase label shows. buttons are visible.

---

## Step 5 — Bridge Effect ↔ SolidJS

**Build:**
- `timer/bridge.ts`:
  - run `TimerService` in an Effect runtime inside the SolidJS app
  - expose `createTimerStore()` — returns SolidJS signals derived from `TimerState` stream
  - `timerStore.remaining`, `timerStore.phase`, `timerStore.round`, `timerStore.status`
- Wire `TimerRing`, `PhaseLabel`, `RoundDots`, `Controls` to the store
- Tray menu state also reads from this store via Tauri events

**Why?** Effect and SolidJS need to talk. bridge is the seam. keep it thin.

**Test:** click Start in UI. ring counts down. phase label updates. pause works.

---

## Step 6 — Native Notifications

**Build:**
- Add `tauri-plugin-notification`
- `notifications/service.ts` — `NotificationService` Effect service:
  - `sendPhaseEnd(phase: Phase): Effect` — fires OS notification with appropriate message
  - messages: "Work session done. Take a break.", "Break over. Ready to focus?", "Long break done."
- Wire into `TimerService`: when phase ends, call `NotificationService.sendPhaseEnd` before awaiting user start

**Why?** user may not be watching the window. notification is the nudge.

**Test:** let work timer run to 0 (lower to 5s for test). notification appears with correct text.

---

## Step 7 — Settings (tauri-plugin-store)

**Build:**
- Add `tauri-plugin-store`
- `settings/schema.ts` — `Settings` type:
  ```ts
  {
    workMinutes: number       // default 25
    shortBreakMinutes: number // default 5
    longBreakMinutes: number  // default 15
    roundsUntilLongBreak: number // default 4
  }
  ```
- `settings/service.ts` — `SettingsService` Effect service: `load()`, `save(settings)`
- `TimerService` reads settings on init
- Default values applied if store is empty (first launch)

**Why?** hardcoded 25/5/15 is fine to start, but settings wire in everything cleanly for later UI.

**Test:** manually edit store JSON. restart app. timer uses new durations.

---

## Step 8 — SQLite Session History

**Build:**
- Add `tauri-plugin-sql`
- DB schema (single migration):
  ```sql
  CREATE TABLE sessions (
    id INTEGER PRIMARY KEY,
    phase TEXT NOT NULL,      -- 'work' | 'short_break' | 'long_break'
    started_at TEXT NOT NULL, -- ISO8601
    completed_at TEXT,        -- NULL if skipped
    skipped INTEGER DEFAULT 0
  );
  ```
- `history/service.ts` — `HistoryService` Effect service:
  - `recordStart(phase)` — insert row
  - `recordEnd(id, skipped)` — update row
  - `todayStats()` — returns `{ workCompleted, workSkipped, totalFocusMs }`
- Wire into `TimerService`: record on phase start/end

**Why?** history gives feedback loop. today's stats reinforce the habit.

**Test:** complete 2 work sessions. query DB. see 2 rows. `todayStats()` returns correct counts.

---

## Step 9 — Settings + Stats UI Panel

**Build:**
- Floating window gets two tabs: Timer (existing) and Stats
- `ui/StatsPanel.tsx`:
  - today's completed work sessions
  - today's total focus time (formatted)
  - small bar for work vs skipped ratio
- `ui/SettingsPanel.tsx`:
  - number inputs for work / short break / long break durations
  - round count selector
  - save button → calls `SettingsService.save`, restarts timer service with new config

**Why?** user needs visibility into history and control over settings — both live in the same small window.

**Test:** open Stats tab. numbers match DB. change work duration to 1 min in Settings. save. timer now counts from 1:00.

---

## Step 10 — Polish

**Build:**
- App icon (`.icns`) — simple tomato or hourglass, 1024×1024 source
- Tray icon states: idle (grey), running (red/orange), paused (grey + pause badge)
- Window: close button hides window (does not quit), Cmd+W hides, clicking tray shows/hides
- `NSUserNotificationUsageDescription` in `Info.plist`
- Handle macOS "do not disturb" — detect via Tauri or skip silently
- Keyboard shortcut: Cmd+Shift+Space to pause/resume (global hotkey via `tauri-plugin-global-shortcut`)

**Why?** rough edges kill daily use. polish makes it a real tool.

**Test:** quit app via tray. close button hides window but app still runs. hotkey pauses/resumes.

---

## Step 11 — Package + Release

**Build:**
- Code signing config in `tauri.conf.json` for direct distribution (no App Store)
- `cargo tauri build` → produces `.app` + `.dmg`
- GitHub Actions workflow: build on push to `main`, attach `.dmg` to GitHub release
- `CHANGELOG.md` with v1.0.0 entry

**Why?** it's a real app — must run on a clean machine without Xcode or dev tools.

**Test:** copy `.dmg` to clean user account. install. app launches. notification permission prompt appears. full pomodoro cycle works.

---

## Directory Layout (target)

```
gazpacho-timer/
  src-tauri/           Rust / Tauri config
    src/
      main.rs
      commands.rs      tray commands, window management
    tauri.conf.json
    Cargo.toml
  src/                 SolidJS + Effect frontend
    main.tsx
    App.tsx
    timer/
      phases.ts        phase union types
      state.ts         TimerState type
      service.ts       TimerService (Effect)
      bridge.ts        Effect → SolidJS signals
    notifications/
      service.ts       NotificationService (Effect)
    settings/
      schema.ts
      service.ts       SettingsService (Effect)
    history/
      service.ts       HistoryService (Effect)
    ui/
      TimerRing.tsx
      PhaseLabel.tsx
      RoundDots.tsx
      Controls.tsx
      StatsPanel.tsx
      SettingsPanel.tsx
  plan.md
  README.md
```
