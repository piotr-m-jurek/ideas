# BlinkBlink — v1 Plan

## Idea
A native macOS menu-bar app that watches your eyes through the camera and:
- Reminds you with a spoken voice line (configurable voice) to blink more often, for dry-eye relief — not just a system sound/notification.
- Notices when you've been staring at the screen too long and nudges you, out loud, to look at something in the distance (20-20-20 style), but only counts time while it can actually confirm you're present/looking at the screen.

## Non-goals for v1
- No LLM in the real-time detection loop. Blink detection and "time at screen" tracking are classical computer-vision + timer logic, not something an LLM should do frame-by-frame. LLM use is scoped narrowly to generating varied reminder phrasing (see "Voice reminders" below) — not behavioral analysis or summaries, which are still deferred.
- No App Store distribution, no sandboxing/notarization pipeline.
- No Intel Mac support.

## Reference
Modeled after [kitlangton/Hex](https://github.com/kitlangton/Hex) — a Swift/SwiftUI menu-bar utility using The Composable Architecture, on-device processing only, Apple Silicon only, distributed directly / via Homebrew.

## Stack

| Piece | Choice |
|---|---|
| Language / UI | Swift + SwiftUI |
| Architecture | The Composable Architecture (TCA) |
| Camera capture | AVFoundation |
| Blink / presence detection | Vision framework (`VNDetectFaceLandmarksRequest`) — eye-aspect-ratio calc for blinks, face presence for the attention timer |
| Break reminder logic | Presence-aware timer: accumulates only while a face is detected, resets on break/blink event, fires "look at the distance" nudge past a configurable threshold |
| Alerts | Spoken voice line via `AVSpeechSynthesizer`, configurable system voice; `UNUserNotificationCenter` as a silent/visual backup only |
| Storage | SwiftData (blink/break event log + cached reminder phrases) |
| AI / LLM | Anthropic API, used only to batch-generate a pool of varied reminder phrases (cached locally), never in the detection loop |
| Platform target | Apple Silicon only |
| App shell | Menu bar app, with a settings toggle to also show a dock icon / window |
| Distribution | Direct download / Homebrew, no App Store |
| Project layout | `BlinkBlink/` (app), `BlinkBlinkCore/` (detection, timer, storage logic), `BlinkBlinkTests/`; SwiftLint for consistency |

## Voice reminders
- **TTS engine:** `AVSpeechSynthesizer` (AVFoundation) — native, offline, no extra dependency. User picks from installed system voices (`AVSpeechSynthesisVoice.speechVoices()`) plus rate/pitch, exposed in settings.
- **Phrase generation:** an Anthropic API call generates a batch of ~20-30 varied, short reminder lines (blink prompts and "look at the distance" prompts, in your configured tone) in one shot. Stored in SwiftData. A reminder event picks a random unused phrase from the cache and speaks it instantly — no network call on the hot path.
- **Refresh:** re-generate the batch periodically (e.g. weekly, or once the cache is mostly exhausted), in the background, not blocking any reminder.
- **Offline / no API key fallback:** a small hardcoded phrase list ships with the app so voice reminders always work even without an API key or network.
- **API key storage:** stored in the macOS Keychain, never in SwiftData or plaintext config.

## Open items for later iterations
- Configurable thresholds (blink reminder frequency, staring-time limit) — surfaced in settings.
- Stats/history view (daily blink count, break compliance).
- Optional AI-based weekly summary (explicitly deferred, not v1).

## Next step
Scaffold the Xcode project: TCA dependency, camera permission entitlement (`NSCameraUsageDescription`), notification permission, and the `App/Core/Tests` folder layout.
