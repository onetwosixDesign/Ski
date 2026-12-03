# Ski Tester

Desktop app and firmware for the Onetwosix Ski Tester.

| Part | Latest | File |
|---|---|---|
| App (Windows) | **1.1.2** | [SkiTester.exe](SkiTester.exe) |
| Control board firmware | **1.0.58** | [firmware/ski-control.bin](firmware/ski-control.bin) |
| Daughter board firmware | **1.0.3** | [firmware/ski-daughter.bin](firmware/ski-daughter.bin) |

## Install and update

- **App:** download [`SkiTester.exe`](SkiTester.exe) and run it. Needs the .NET 8 Runtime (x64) and the Windows App Runtime 1.8. Results and settings are kept between versions.
- **Updates:** in the app, open **Settings → Updates → Check for updates**. The app reads [`updates.json`](updates.json) in this repository and offers a newer app, control firmware or daughter firmware, then downloads and installs it.
- **Firmware:** Device → Firmware update → *Control board from GitHub* / *Daughter boards from GitHub* installs the latest from this repository. To install a file by hand, choose the `.bin` (keep its `.manifest.json` beside it). `firmware/ski-control-full.hex` is a full flash image for first installation over USB.
- File names carry no revision: each update replaces `SkiTester.exe`, `firmware/ski-control.*` and `firmware/ski-daughter.*`. The revisions are in the table above and the change log below (and in `updates.json`, which the app reads to compare versions). Earlier revisions are in the repository history.

## Change log

### Control firmware 1.0.58 — 2026-12-03
- Fast and stable main load cell reading:
  - Spike filter: the middle of the last 3 readings, removing single spikes with almost no delay. The actuator control uses this fast reading.
  - Smooth reading for the display and the recorded steps; it follows at once when the force really changes (more than the follow threshold).
  - Each recorded step is the average of the force and of every load cell over its hold time.
  - A step is recorded only when the main force has also settled (within the settled band for 0.32 s).
  - Noise readout of the last 2 s (std, peak-to-peak, drift).
- New settings on Settings → Main load cell: spike filter (on), smoothing (200 ms), follow above (30 g), settled band (50 g).

### App 1.1.2 — 2026-12-03
- Settings → Main load cell: spike filter, smoothing, follow threshold and settled band.
- Calibration → Main load cell shows the noise of the last 2 s, to choose these settings from measurements.

### App 1.1.1 — 2026-12-03
- Device → Firmware update: **Control board from GitHub** and **Daughter boards from GitHub** download the latest firmware listed in `updates.json` and install it, without choosing a local file.

### App 1.1.0 — 2026-12-03
- Settings page with every tunable parameter: actuator, test procedure, main load cell, load cells, auto zero, bed geometry, LED strip.
- Settings → Updates checks this repository for a new app and firmware and installs them.
- App revision shown in the top-right corner; app and firmware revisions are now separate.
- Touch-friendly sizes; big red STOP button on every page.
- Calibration: auto zero for all load cells, compact load cell tiles, board buttons highlighted when a load cell is off zero.
- Test page: full test runs up to the body weight (no max load box); load map removed; sensor/overload fault causes shown.
- Device page: one-button daughter power, firmware versions shown before installing.
- Factory and Lights pages merged into Settings.

### Control firmware 1.0.57 — 2026-12-03
- Main load cell auto tare and per-cell auto tare are off by default.

### Control firmware 1.0.49 – 1.0.56 — 2026-12-01 to 2026-12-03
- 1.0.56: per-cell auto tare for the 120 bed load cells.
- 1.0.55: main load cell sample rate (80/10 per s), moving average, auto tare on/off and limit.
- 1.0.54: release and retract at full speed by default.
- 1.0.53: full-speed approach until the main load cell reads 500 g.
- 1.0.52: start tare for the main load cell; approach drive before contact.
- 1.0.51: sensor/overload faults record their cause (which load cell, board or main load cell, and why).
- 1.0.50: TMI8140 brake (slow decay) mode, stall boost, PWM up to 25 kHz.
- 1.0.49: tunable test procedure (step size, tolerance, hold time, step timeout, force limit, release-done force, stability band, cell overload).

### Daughter firmware 1.0.3
- Calibration restore (CAL_SET) so a replacement board can take the zero/span backed up on the control board.
