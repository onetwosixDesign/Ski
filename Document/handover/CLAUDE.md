# Ski Tester – project handover notes (read this first)

Instructions and context for anyone (person or Claude) maintaining the Ski Tester.
Written 2026-12-09 at handover. **Keep this file up to date: add to it at the end of every task.**

## 1. What the product is

A cross-country ski flex/camber tester. The ski lies on a bed of 120 load cells; an actuator presses at the
balance point; the app shows how the load spreads along the ski (wax pocket, tip/tail splay, front/rear pressure).

| Part | Hardware | Software | Current release |
| --- | --- | --- | --- |
| Desktop app | Windows 10/11 x64 PC | C# .NET 8, WinUI 3 (SkiTester.exe) | app 1.3.24 |
| Control board | ESP32-C6, TMI8140 H-bridge, main HX711, WS2812 strip (360 LEDs) | ESP-IDF 6.1, FreeRTOS, C | control 1.0.102 |
| Daughter boards (x8) | STM32G070CBT6 + 15 HX711 each | bare-metal C, own bootloader | daughter 1.0.5 |

Links: app <-> control board over USB (USB Serial/JTAG), Bluetooth LE or Wi-Fi (TCP 4010, UDP discovery 4011).
Control board <-> daughter chain: UART 1 Mbaud, framed protocol, boards numbered 1-8 automatically.

## 2. What the handover contains

| Item | Contents |
| --- | --- |
| App source | Projects SkiTester.Core, SkiTester.App, SkiTester.Launcher, SkiTester.Checks; the ski model catalog (ski-model-catalog.json); check fixtures; build scripts build.ps1, build-compact.ps1, smoke.ps1 |
| Control board firmware source | ESP-IDF project: main (main.c, bus.c, hardware.c, ble.c, wifi.c, updates.c), common, shared protocol, the bundled daughter image (daughter-v1.ski), packaging tools, partitions.csv, sdkconfig(.defaults), build.ps1 |
| Daughter board firmware source | app.c, platform.c, protocol.c, bootloader.c, boot_platform.c, startup.c, linker scripts, build-ota.ps1, tests |
| Shared firmware code and tools | image, sha256, update, control state machine; package_firmware.py, raw_manifest.py, host.py; core tests (run_core.py); PROTOCOL.md |
| Deployment key | deployment.key and deployment-key.h (secret, never in the repository) |
| Documents | Hardware, firmware and software design specs, user manual, update SOP, handover guide |

Older working copies of the app and control firmware may exist beside the masters; always confirm which copy is
the master before editing, and record it here. Build scripts expect the key in a git-ignored `private` folder of
the firmware project; copy it there for signing builds.

## 3. Documents to read for detail

- PROTOCOL.md – the wire protocol and every host command (0x40-0x67) and daughter command.
- Control Board / Daughter Board hardware and firmware specs (PDF), App software spec (PDF).
- `Ski-Tester-App-Requirements.md` – original app requirements.
- User manual, update SOP and handover guide (PDF).

## 4. Where the versions live (bump on every release)

| Part | Constant | File |
| --- | --- | --- |
| App | `AppInfo.Version = "1.3.24"` | Updates.cs (SkiTester.Core) |
| Control | `CONTROL_SOFTWARE_REVISION 0x00010066` (1.0.102) | main.c (bridge build under `#ifdef SKI_NO_WIFI` stays 0x1004F = 1.0.79) |
| Daughter | `SKI_APP_VERSION 0x00010005u` (1.0.5) | app.c |

Versions are compared numerically (1.3.10 > 1.3.9). **Never reuse a version number that is already on GitHub** –
check `https://raw.githubusercontent.com/onetwosixDesign/Ski/main/updates.json` first.

## 5. Build and test

App:
- `dotnet build` / `build.ps1` (full) or `build-compact.ps1` (single SkiTester.exe: launcher embedding the
  Brotli-compressed native app), `smoke.ps1` for a UI smoke run.
- Checks: `dotnet run -c Release --project SkiTester.Checks` – **all 717 checks must pass** before a release.

Control board:
- ESP-IDF 6.1: `idf.py -B build-idf61 build` (or build.ps1). Bridge (no Wi-Fi): `idf.py -B build-bridge -DSKI_NO_WIFI=1 build`.
- Full image for a first-time USB flash: `esptool merge-bin --format hex` of bootloader 0x0, partition table 0x8000,
  ota_data 0xF000, app 0x20000 -> `ski-control-full.hex`.
- Core logic tests: `run_core.py` and `run_core.py --control`.

Daughter boards:
- `build-ota.ps1` (arm-none-eabi-gcc, -Os -Werror) -> bootloader + daughter-ota .bin/.hex.
- Tests: `run_tests.py` and `run_tests.py --dma` (Unicorn emulator).
- After a daughter release, replace the bundled daughter-v1.ski in the control firmware project so the control
  board bundles it (the control board installs its reference image on any daughter with another version).

Signing (needs the deployment key, never published):
```
python raw_manifest.py --image <bin> --target control|daughter --version 0x1XXXX --key <key file> --output <name>.manifest.json
```

## 6. Release (GitHub, no GitHub Releases)

From app 1.3.24 the update repository is **`github.com/XCPatrick/XC-Expertise` (private)**, files at its top level
(onetwosixDesign/Ski, public, until 1.3.23; it got a last switch-over release 1.3.24). The app reads it through the
GitHub contents API with a fine-grained read-only token built in: `tools/make_update_access.py <token file>` writes
`private/update-access.bin` (git-ignored, scrambled), embedded by SkiTester.Core.csproj; the app checks
`UpdateAccess.Token`. The token is in `handover/update-token/update-token.txt` (secret). **When the token expires,
updates stop**: create a new one, rebuild with it and install that app by hand on each PC. Without the .bin the app
builds for a public repo (no token). Files have fixed names and are overwritten each release:
- `SkiTester.exe` (top folder)
- `firmware/ski-control.bin` + `ski-control.manifest.json` + `ski-control-full.hex`
- `firmware/ski-control-bridge.bin` + manifest (bridge 1.0.79 for testers on control <= 1.0.76)
- `firmware/ski-daughter.bin` + `ski-daughter.hex` + `ski-daughter.manifest.json`
- `README.md`: versions table + change log, newest first
- `updates.json`: `{ "app": {version, file, notes}, "control": {version, bin, manifest, notes}, "daughter": {...} }`
  – the app reads it to offer updates; **update it every release**.

The tester never downloads firmware: the app downloads it and uploads it (USB / BLE / Wi-Fi).
Field procedure: see the update SOP PDF.

## 7. Design rules and pitfalls (learned the hard way)

- **Backward compatibility.** Testers in the field run older firmware. The app checks the firmware revision
  before using a newer command; keep doing that. Payload max 192 bytes per frame.
- **Control board memory is tight**: about 30 KB free, lowest about 28 KB with Wi-Fi + BLE + the 96 KB
  continuous-test ring. Raising Wi-Fi/lwIP buffers (1.0.88) broke speed tests and updates. Measure heap
  (Wi-Fi status reports it) before adding RAM users. The stream ring is released during firmware uploads.
- **Task watchdog 2 s with panic**; the host loop in app_main must yield at least every 100 ms.
- **Host queue 32 frames; USB RX buffer 4 KB** – the app sends at most 8 frames in flight over USB, 24 over BLE/Wi-Fi.
- **Upload state**: a stale upload is cancelled after 3 s on a new UPLOAD_BEGIN or 10 s without data; status 3
  on 0x49 means "upload already open / wrong length".
- **LED strip**: RMT driver, 96-symbol memory block, frames only sent on change; lit state debounced
  (on >= 150 g for 0.3 s, off < 50 g for 1 s). If flicker returns, the next step is an SPI+DMA WS2812 driver.
- **Daughter flash**: never erase 0x0801F000-0x0801FFFF (calibration). SAVE pauses UART RX DMA; the control board
  leaves an 80 ms quiet window. Record layout is 208 bytes (static_assert).
- **Main load cell (1.0.96 / app 1.3.15)**: capacity 100 or 200 kg (NVS `main_kg`) sets the highest test force
  (120 kgf; 200 kg cell: 300 kgf = 150 % from 1.0.101, 200 kgf before). Multi-point calibration (MAIN_MP 0x68): zero + up to 10 dead weights, method 2 zero + span
  (default, = classic Zero/Span), 0 best-fit line through the zero (1.0.99; free intercept before) or 1 piecewise linear, NVS `force_mp` paired with `force_cal` by generation. The maths in main.c (`main_grams`,
  `mp_fit`, `mp_valid`) and MainCalibration.cs must stay identical (cross-checked on 3000 random cases at release).
  Force factor (1.0.100, MAIN_MP [9], NVS `main_factor`, ppm 0.5-2.0) multiplies every calibrated main force after
  the method (main_grams = main_grams_raw x ppm / 1e6); the stream type-6 record carries it after the points.
  The read reply is exactly 191 bytes at the maximum (23 + 21 x 8) - do not add fields without splitting it.
  The continuous stream carries the table as record type 6. Stepped tests: up to 300 steps from 1.0.102
  (SKI_MAX_STEPS 300; TestResult cells are int16 grams so 301 results fit; stream ring cut from 96 KB to 78 KB
  to keep the heap unchanged; READ_RESULT takes a 3rd byte for indexes above 255).
- **Service Up/Down** existed only in control 1.0.97 / app 1.3.16 (FACTORY action 8) and was removed in 1.0.98 /
  1.3.17 at the user's request (it did not work for them). Action 8 is refused again.
- **Security**: the deployment key (HMAC-SHA256, symmetric) is in every daughter bootloader and the control board's
  factory_key partition / NVS. Never commit it, paste it into chats, or upload it. Losing it means testers in the
  field can no longer be updated over the app (only by cable flashing).
- **Safety**: motion stops if the controlling link is silent for 2 s; E-stop overrides everything; never make
  motion resume automatically after link loss.

## 8. Open items at handover

- Not verified on hardware by the developer: control 1.0.49-1.0.102, daughter 1.0.4-1.0.5, app 1.1.x-1.3.24
  (Wi-Fi firmware update with 1.0.93+, LED edge flicker fix 1.0.95). Test on one tester first.
- SkiTester.exe is not code-signed: Windows Smart App Control blocks it. Needs a code-signing certificate.
- Wi-Fi discovery fails on networks with client isolation (type the IP address instead).
- Production security hardening not done: ESP32 secure boot / flash encryption, STM32 read-out protection, anti-rollback.
- onetwosixDesign/Ski has app 1.3.23, control 1.0.102, daughter 1.0.5. App 1.3.24 (updates from XCPatrick/XC-Expertise)
  built; to upload to XC-Expertise (all files) and to onetwosixDesign/Ski (switch-over). Not tested on hardware.

## 9. How to work on a task (for Claude)

1. Read this file and the relevant spec; read the code before changing it.
2. One task at a time. Reproduce the bug from the reported versions, steps, error text and Log page.
3. Change the master copies only (section 2). Keep older firmware working with the app.
4. Bump the version(s), build, run all tests/checks, and report results honestly (what was and was not tested on hardware).
5. Prepare the release files (section 6), README change log and updates.json; never include the key.
6. Update this CLAUDE.md (versions, pitfalls, open items).
