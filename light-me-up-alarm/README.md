# Light Me Up Alarm

Gradually fades your bedroom lamp on before your actual wake-up time — a sunrise simulation driven by your real sleep schedule, not a hardcoded timer.

## What it does

- Reads your iPhone's Sleep/Wake Alarm time (Health app sleep schedule, synced to the Clock app's "Wake Up" alarm)
- Computes `wake_time − 10 minutes`, every day, automatically — no manual re-entry when your schedule changes
- Fades your IKEA Matter-enabled bedroom lamp(s) from 0% to full brightness over those 10 minutes, landing at full brightness right at your alarm

## Why not just a HomeKit automation

Apple doesn't expose a public API to read "what time is my wake-up alarm" — no HomeKit trigger, no HealthKit field, no Shortcuts action for it. The closest official hook ("Sleep → When I Wake Up") only fires *at* wake time, with no lead-time option. Getting a true, auto-updating 10-minutes-early trigger requires reading the alarm value out of iOS via Shortcuts + a Home Assistant companion integration and doing the offset math there — see [plan.md](./plan.md) for the research behind this.

## Status

Planning phase. See [plan.md](./plan.md) for the full build plan, hardware purchase list, and build order.

## Stack

| | |
|---|---|
| Hub | Home Assistant (Home Assistant Green appliance) |
| Lamps | IKEA Matter-enabled lamp(s), bedroom — shared Matter fabric with Apple Home |
| Schedule source | iOS Shortcuts automation + HA Companion App (reads the Sleep Alarm time) |
| Logic | Home Assistant automation — daily `wake_time − 10min` calc + date resolution, drives the Matter brightness transition |
