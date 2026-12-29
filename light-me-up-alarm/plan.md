# Light Me Up Alarm — Build Plan

## Overview

Home automation that turns your bedroom lamp(s) into a sunrise-simulation alarm: it reads your real iPhone wake-up time and fades the lights on over the 10 minutes before it, every day, automatically following whatever schedule is set in the Health app — no manual timer upkeep.

**Rules:** small steps, test each one before moving on. No silent scope creep into multi-room scenes or day-of-week exception UI until v1 works end to end.

---

## Why This Needs Home Assistant, Not Just Apple Home

Apple does not expose a public, documented way to read "what time is my wake-up alarm" from outside the Health/Clock apps:

- No HomeKit automation trigger for it.
- No public HealthKit field for the sleep schedule itself.
- The Shortcuts "Sleep → When I Wake Up" automation trigger only fires **at** the scheduled wake time — there's no lead-time option, and Apple has at times changed what the Shortcuts "Sleep Alarm" action can read (it's a fragile, version-sensitive surface).

The actual working mechanism — confirmed via active community projects (`iphone-alarms-sync`, Home Assistant Companion App 2026.7+ sleep-alarm sync) — is:

1. A Shortcuts automation on the phone reads the Sleep Alarm value and pushes it into Home Assistant as a sensor whenever it changes.
2. Home Assistant can then do real math on that value (`alarm_time − 10min`), which plain Apple Home automations cannot do at all.

**Known wrinkle:** the Sleep Alarm value Shortcuts returns is time-only, no date (e.g. "7:00 AM", not "Dec 30, 7:00 AM"). The HA automation has to infer whether that means "today" or "tomorrow" based on current time — this is the trickiest piece of logic in the whole project, not the lamp control.

Apple Home and Home Assistant are not mutually exclusive here: Matter supports multi-fabric commissioning, so the IKEA lamps stay in Apple Home *and* get added to Home Assistant without disrupting the existing setup.

---

## Tech Stack

| Concern | Choice |
|---|---|
| Hub OS | Home Assistant OS (HAOS) |
| Hub hardware | Home Assistant Green (turnkey appliance) — see Purchases |
| Lamps | IKEA Matter-enabled lamp(s), already paired to Apple Home |
| Lamp control | HA's native Matter integration (shared fabric with Apple Home) |
| Schedule input | iOS Shortcuts automation + Home Assistant Companion App |
| Automation logic | HA automation (YAML or UI editor) — offset calc, date resolution, brightness transition |
| Radio (conditional) | Home Assistant Connect ZBT-2 — only if the lamps turn out to be Thread-based rather than Wi-Fi-based Matter |

---

## Hardware / Purchases

Raspberry Pi prices spiked heavily in 2026 (memory shortage), closing most of the usual DIY-vs-appliance price gap. Given this automation is tied to actually waking up, the turnkey option trades a modest cost premium for fewer failure points.

### Option A — Home Assistant Green (recommended)

| Item | Price | Needed? |
|---|---|---|
| Home Assistant Green | $199 (Nabu Casa store / Amazon) | Core hub |
| Home Assistant Connect ZBT-2 (Zigbee/Thread/Matter dongle) | $49 | Conditional — only if lamps are Thread-based, not Wi-Fi Matter |
| Ethernet cable to router | ~$8 | Recommended over Wi-Fi |
| **Total** | **$199–$256** | |

### Option B — DIY Raspberry Pi 5 (cheaper, more setup work)

| Item | Price |
|---|---|
| Raspberry Pi 5 (4GB) | $110 |
| Official 27W USB-C power supply | ~$12 |
| Case with fan | ~$15 |
| 128GB USB SSD (boot from this, not microSD — avoids wear/corruption) | ~$20 |
| Connect ZBT-2 dongle (conditional) | $49 |
| Ethernet cable | ~$8 |
| **Total** | **$157–$214**, plus manual HAOS flash/setup |

Decision: **Option A**, unless there's a specific reason to prefer the DIY route (cost sensitivity, wanting the tinkering).

The dongle is the one open variable: need to confirm whether the IKEA lamps are Wi-Fi-based or Thread-based Matter devices before buying it. If Wi-Fi, HA commissions them straight over the LAN and the dongle isn't needed.

---

## Architecture

```
iPhone
  Health app sleep schedule  →  syncs to  →  Clock app "Wake Up" alarm
  Shortcuts automation reads the Sleep Alarm value
  HA Companion App pushes it to Home Assistant as a sensor (on change)

Home Assistant (Green)
  automation: resolve today-vs-tomorrow for the raw time value
  automation: compute wake_time − 10min
  automation: trigger Matter light transition at that computed time

IKEA lamp(s)
  Matter, multi-fabric (Apple Home + Home Assistant)
  0% → 100% brightness transition over 10 minutes, ending at wake_time
```

---

## Build Order

1. **Hardware**: buy + set up Home Assistant Green (or Pi 5 route); confirm it's reachable on the LAN over Ethernet.
2. **Confirm lamp connectivity type** (Wi-Fi vs Thread Matter) — buy the ZBT-2 dongle now if Thread-based.
3. **Add lamps to Home Assistant** via Matter, sharing the existing Apple Home fabric (multi-admin commissioning) — verify both ecosystems can control them independently without conflict.
4. **Phone-side Shortcuts automation**: install/configure the Sleep Alarm → HA Companion App sync (via `iphone-alarms-sync` or the native Sleep Alarm Shortcuts action), confirm the sensor value shows up correctly in HA's Developer Tools.
5. **HA automation — date resolution**: write the logic that takes the raw time-only alarm value and decides whether it refers to today or tomorrow, based on current time.
6. **HA automation — offset + trigger**: compute `wake_time − 10min` from the resolved datetime, schedule the lamp transition to fire at that moment.
7. **Lamp transition**: configure the Matter light service call with a 10-minute `transition` to full brightness.
8. **End-to-end test**: set a near-term test alarm (e.g. 5 minutes out), confirm the lamp starts fading at the right offset and lands at full brightness exactly at the alarm time.
9. **Real-world test**: let it run against an actual night's sleep schedule, confirm it behaves correctly across a schedule change (e.g. move the alarm to a different day/time) with zero manual HA edits.

---

## Verification

- Changing the wake-up time in the Health app (no HA edits) results in the lamp fade time shifting automatically the next day.
- The date-inference logic is correct both when the automation re-evaluates late at night (alarm is "tomorrow") and in the morning after the alarm already fired (alarm is "tomorrow" again, not "today, already past").
- Apple Home still shows and controls the lamps normally — adding them to HA doesn't break the existing Apple Home automations/scenes.
- Lamp visibly ramps from off to full over ~10 minutes, not an instant snap-on.
- If the phone's Shortcuts automation fails to run (phone off, Shortcuts permission revoked, etc.), HA falls back gracefully (e.g. keeps using the last known alarm time) rather than erroring the whole automation.

---

## Future Work

- Manual day-skip / "sleeping in" override, independent of the Health schedule.
- Extend the fade to additional rooms (e.g. hallway) as a full wake-up scene.
- Sunrise color temperature ramp (warm → neutral) alongside the brightness ramp, if the IKEA lamps support tunable white.
- Dashboard card in HA showing tonight's computed wake time and fade start time, for visibility/debugging.
