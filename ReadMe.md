# Timer Clock

A lightweight count-up (stopwatch) and count-down timer app for Flipper Zero with a full-screen scaled 3×5 bitmap focus mode.

## Features

- **Dual Modes:** Switch between Count Down and Count Up (stopwatch) with `Left` / `Right` while stopped.
- **Full-Screen Focus Mode:** While running, the UI clears away and renders large, custom-scaled 3×5 bitmap digits sized for readability (`scale = 8` for lead-in, `6` for `MM:SS`, `4` for `H:MM:SS`).
- **Backlight Lock:** Automatically keeps the display backlight on while the timer is running and restores auto behavior when paused, reset, or finished.
- **Configurable Lead-In (0–99s):** Optional pre-start countdown with a beep and vibration cue when the main timer begins.
- **On-Device Editing:** Adjust countdown `HH:MM:SS` and lead-in seconds directly on the Flipper with highlighted field selection.
- **Finish Alert:** Visual blink, vibration, and audiovisual alert when a countdown reaches `00:00:00`.

## Controls

| Action | Idle / Stopped | Editing | Running |
| :--- | :--- | :--- | :--- |
| **OK** | Start timer (or clear alert) | Done editing | Pause |
| **Up** | Enter edit mode (`HH:MM:SS` / `Lead`) | Increase value | — |
| **Down** | Reset timer / clear alert | Decrease value | Stop & reset |
| **Left / Right** | Switch Count Down / Count Up | Change selected field | — |
| **Back** | Exit app | Exit edit mode | Exit app |

## Build with `ufbt`

```powershell
Set-Location C:\Project\timer_clock
$env:UFBT_STATE_DIR = "$env:USERPROFILE\.ufbt"
py -m ufbt fap_timer_clock
