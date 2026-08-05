# BlinkBlink — v2 Plan (TypeScript / Tauri alternative)

A background macOS utility that watches your eyes via camera and:
- Reminds you with a spoken voice line (configurable voice) to blink more often, for dry-eye relief.
- Notices when you've been staring at the screen too long and nudges you, out loud, to look at something in the distance (20-20-20 style), but only counts time while it can actually confirm you're present/looking at the screen.

This is an alternate stack exploration using TypeScript/Tauri instead of Swift, evaluated independently below.

## Why not Swift here
Exploring whether the same app can be built well outside Swift. Evaluated Rust, Go, OCaml, Elixir, Gleam, and TypeScript against the actual technical requirement: a real-time camera/ML loop (15-30fps face landmark detection), a lightweight native menu bar presence, local storage, and system alerts.

- **OCaml / Elixir / Gleam — ruled out.** No existing camera/Vision/tray-binding ecosystem for OCaml (would mean building FFI to Objective-C frameworks from scratch). Elixir/Gleam (BEAM) are built for concurrent/distributed backend systems, not a single-machine tight native frame-processing loop — no camera/Vision bindings exist, and BEAM's strengths aren't relevant to this app's shape.
- **Go — workable but more friction.** No `objc2`-equivalent bindings project for Vision/AVFoundation; would require hand-written cgo/Objective-C shims. `systray` covers tray UI fine, but the vision side is more manual work than Rust or TS/Tauri.
- **Rust — strong, most "native."** The `objc2` ecosystem has generated bindings for Apple's Vision framework itself, so Rust can call the exact same on-device face-landmark model Swift would use. Lightest footprint of the non-Swift options.
- **TypeScript + Tauri — chosen for this v2 plan.** Fastest path to a working MVP: MediaPipe's `@mediapipe/tasks-vision` gives blink detection almost for free via blendshape scores (`eyeBlinkLeft`/`eyeBlinkRight`), no hand-rolled eye-aspect-ratio math needed. Ships as a real native `.app` via Tauri (system WebView, not Electron/Chromium), keeping the footprint reasonable.

## Non-goals for v2
- No LLM in the real-time detection loop. Blink detection and "time at screen" tracking are classical computer-vision + timer logic, not something an LLM should do frame-by-frame. LLM use is scoped narrowly to generating varied reminder phrasing (see "Voice reminders" below) — not behavioral analysis or summaries, which are deferred.
- No App Store distribution, no sandboxing/notarization pipeline.
- No Windows/Linux support, even though Tauri is technically cross-platform — scoping to macOS only.

## Stack

| Piece | Choice |
|---|---|
| App shell | Tauri (Rust core + system WebView) — not Electron |
| Frontend language | TypeScript |
| Application logic / concurrency | **Effect** (effect-ts), used on the TS/WebView side only |
| Camera capture | Browser `getUserMedia` inside the Tauri WebView |
| Face / eye landmark + blink detection | MediaPipe Tasks Vision (`@mediapipe/tasks-vision`), WASM, in-browser. Blendshape scores (`eyeBlinkLeft`/`eyeBlinkRight`) give blink state directly |
| Break / "staring too long" timer | Presence-aware: accumulates only while a face is detected, resets on blink/break, modeled as an Effect `Stream` combining presence + timer ticks, threshold triggers the "look at the distance" nudge |
| Storage | SQLite via Tauri's SQL plugin (or a `rusqlite`-backed Tauri command); `@effect/schema` for typed row validation on the TS side, also stores cached reminder phrases |
| Alerts | Rust-side Tauri command shells out to macOS's built-in `say -v <voice>` for the spoken reminder (same system voices as `AVSpeechSynthesizer`, no extra FFI needed); `UNUserNotificationCenter` as a silent/visual backup only; invoked from the TS/Effect layer via `invoke()` |
| AI / LLM | Anthropic API, called from the Effect layer only to batch-generate a pool of varied reminder phrases (cached locally), never in the detection loop |
| Platform target | macOS (Apple Silicon), via Tauri |
| Distribution | Direct download / Homebrew cask, no App Store |
| Project layout | `src/` (TypeScript + Effect frontend), `src-tauri/` (Rust shell: tray icon, native commands, notifications, packaging) |

## Effect's role and boundary
Effect covers the TypeScript/WebView-side application logic only:
- `Stream` for the continuous camera frame feed and derived blink/presence events.
- `Scope` for camera resource acquisition/release (correct cleanup on error, permission revocation, or app quit).
- Typed errors for camera-permission-denied, camera-unavailable, model-load-failure.
- `Schedule` for the reminder/timer logic.

The Rust/Tauri shell (tray icon, `invoke()` commands, actually firing OS notifications/sound, app packaging) stays plain Rust — Effect has no role there.

## Voice reminders
- **TTS engine:** the Rust shell shells out to macOS's built-in `say -v <voice>` binary — native system voices, offline, no extra dependency or FFI binding. Available voices enumerated via `say -v '?'` and exposed in settings for the user to pick, along with rate.
- **Phrase generation:** an Effect-driven flow calls the Anthropic API (via Effect's `HttpClient`) to generate a batch of ~20-30 varied, short reminder lines in one shot, with a typed error channel for API-key-missing/network-failure. Stored in SQLite. A reminder event picks a random unused cached phrase and passes it to the `say` Tauri command instantly — no network call on the hot path.
- **Refresh:** re-generate the batch periodically (e.g. weekly, or once the cache is mostly exhausted), as a background Effect fiber, not blocking any reminder.
- **Offline / no API key fallback:** a small hardcoded phrase list ships with the app so voice reminders always work even without an API key or network.
- **API key storage:** stored via Tauri's secret-storage plugin (Stronghold), not in SQLite or plaintext config.

## Open items / risks
- Verify MediaPipe WASM's CPU/battery cost running continuously in a WebView, versus a native Vision-framework loop (the Rust-native alternative). Worth a quick spike before fully committing to this plan over the Rust+objc2 option.
- Confirm Tauri's notification/sound plugin coverage is sufficient, or whether custom Rust commands are needed.

## Next step
Spike a minimal Tauri + MediaPipe camera loop (no Effect yet) to validate blink-detection accuracy and battery/CPU cost, before layering in Effect and committing this over the Rust-native alternative.
