# Ski Tester

Desktop app and firmware for the Onetwosix Ski Tester.

| Part | Latest | File |
|---|---|---|
| App (Windows) | **1.3.24** | [SkiTester.exe](SkiTester.exe) |
| Control board firmware | **1.0.102** | [firmware/ski-control.bin](firmware/ski-control.bin) |
| Daughter board firmware | **1.0.5** | [firmware/ski-daughter.bin](firmware/ski-daughter.bin) |

## Install and update

- **App:** download [`SkiTester.exe`](SkiTester.exe) and run it. Needs the .NET 8 Runtime (x64) and the Windows App Runtime 1.8. Results and settings are kept between versions.
- **Updates:** in the app, open **Settings → Updates → Check for updates**. The app reads [`updates.json`](updates.json) in this repository and offers a newer app, control firmware or daughter firmware, then downloads and installs it.
- **Firmware:** Device → Firmware update → *Control board from GitHub* / *Daughter boards from GitHub* installs the latest from this repository. To install a file by hand, choose the `.bin` (keep its `.manifest.json` beside it). `firmware/ski-control-full.hex` is a full flash image for first installation over USB.
- File names carry no revision: each update replaces `SkiTester.exe`, `firmware/ski-control.*` and `firmware/ski-daughter.*`. The revisions are in the table above and the change log below (and in `updates.json`, which the app reads to compare versions). Earlier revisions are in the repository history.

## Change log

### App 1.3.24 — 2026-12-10 — updates have moved
- From this version on, the app takes its updates from the private repository **XCPatrick/XC-Expertise**. Installing 1.3.24 (Settings → Updates) switches the app over; nothing else to do. This repository no longer receives updates.
- Firmware unchanged (control 1.0.102, daughter 1.0.5).

### App 1.3.23 — 2026-12-10
- Fix: when a test ended, reading its results sometimes failed with "Connection/acquisition failed: invalid result count" and the app disconnected. The app's check on the number of recorded steps was stricter than the tester (101, or 121 when the firmware version had not been read); it now accepts every count the tester can produce (up to 301).
- A failed result download no longer disconnects the tester: the app retries a few times and, if it still fails, keeps the connection and asks to run the test again.
- Control firmware unchanged (1.0.102).

### App 1.3.22 — 2026-12-10
- Test page: the body weight limit follows the main load cell — up to 120 kg with the 100 kg cell, up to 300 kg with the 200 kg cell (it was fixed at 150 kg). The full test loads up to the body weight. A saved result keeps its own body weight.
- Control firmware unchanged (1.0.102).

### App 1.3.21 and control firmware 1.0.102 — 2026-12-10
- Stepped tests can now record up to **300 steps** (120 before), so a test to 125 kgf — or up to 300 kgf — works in 1 kgf steps. The tester keeps each step's load cell forces more compactly to make room; the continuous-test buffer is 78 KB (96 KB before).
- Needs control firmware 1.0.102; with older firmware the app keeps the 120-step limit.

### App 1.3.20 and control firmware 1.0.101 — 2026-12-10
- With the **200 kg main load cell**, tests now go up to **300 kgf** (150 % of the cell's rating; 200 kgf before). The 100 kg cell stays at 120 kgf. Set the force limit in Settings → Test procedure; check that the load cell's safe overload, the actuator, the frame and the supply are rated for the force.
- Fix: the Test page refused single tests above 120 kgf ("Use a whole force from 1 to 120 kgf") even with the 200 kg cell; the limit now follows the load cell.

### App 1.3.19 and control firmware 1.0.100 — 2026-12-10
- **Force factor** for the main load cell on the Calibration page (main load cell calibration card): a coefficient from 0.5000 to 2.0000 (default 1.0000) that multiplies every calibrated main force, for fine tuning against a reference. To tune: load a known reference, then factor = reference ÷ reading × current factor, and press *Apply factor*.
- The factor is stored on the tester and applies to tests, limits and the continuous test data (the app converts recorded readings with it). Changing the load cell capacity resets it to 1.0.
- Needs control firmware 1.0.100.

### App 1.3.18 and control firmware 1.0.99 — 2026-12-10
- Main load cell calibration card: new method **Zero + span (previous method)**, now the default. It is a straight line through the measured zero and the heaviest reference weight, calculated exactly like the Zero / Span buttons.
- **Best-fit straight line** now always passes through the measured zero, so an empty load cell reads 0 g (in 1.0.96–1.0.98 the line could miss the zero by a few hundred grams). A best-fit calibration saved with 1.0.96–1.0.98 is re-fitted through the zero when the tester starts.
- The point table shows the error of each weight for all three methods; any method can be applied to the saved points without measuring again.
- The calibration card needs control firmware 1.0.99; the Zero / Span buttons work with any firmware.

### App 1.3.17 and control firmware 1.0.98 — 2026-12-09
- Removed the service Up/Down buttons from Settings → Actuator (added in 1.3.16 / 1.0.97); the firmware no longer accepts the service command. Use the Up / Down buttons on the Test page.
- Calibration page: the main load cell's live reading no longer jumps up and down (the text is updated in one go, in short lines of fixed count).

### App 1.3.16 and control firmware 1.0.97 — 2026-12-09
- **Service Up/Down** on Settings → Actuator: hold-to-run buttons to test the actuator, with an adjustable drive (default 30 %).
  - They bypass every limit: force limit, load cell overload, calibration, sensor checks, arming and timeouts. Use them with no ski on the bed.
  - Still stopped by the E-stop, by releasing the button and by losing the PC connection (2 s). Not available during a test, calibration or firmware update.
- Requires app 1.3.16 and control firmware 1.0.97 for the service buttons; everything else is unchanged.

### App 1.3.15 and control firmware 1.0.96 — 2026-12-09
- **Main load cell 100 / 200 kg:** Calibration page → *Main load cell · capacity and multi-point calibration* sets the capacity of the fitted main load cell. With 100 kg, tests go up to 120 kgf as before; with 200 kg, up to 200 kgf (force limit and slow-drive settings follow). Changing the capacity clears the main calibration.
- **Multi-point calibration with dead weights:** measure the zero, then up to 10 reference weights (up to 110 % of capacity), and save with either method:
  - *Best-fit straight line* through all points (averages small reference errors), or
  - *Piecewise linear* (exact at every weight, corrects non-linearity of the load cell).
  The app shows the error of each point for both methods; the method can be switched later without measuring again. The classic Zero / Span remains as a one-point calibration.
- **Re-zero (keep span):** shifts the saved main calibration to a new zero. Auto zero of the main load cell now uses it (Zero + Save used to fail because Zero cleared the span).
- The continuous test stream carries the calibration table so the app converts main readings exactly as the tester.
- Requires app 1.3.15 for the new calibration screen; older apps keep working with 1.0.96 (classic Zero / Span, 120 kgf).

### App 1.3.14 — 2026-12-07
- Fix: during a test over Wi-Fi (or slow Bluetooth) the live load distribution showed red blocks of 15 load cells ("no valid reading"). The app read one daughter board per poll, so each board was refreshed only every 8 polls; on a slow link (one poll a second) that took longer than the 5 s after which a reading counts as stale. The app now reads all boards in one round trip each poll. Saved test results were not affected (the tester records them itself).

### Control firmware 1.0.95 — 2026-12-07
- LED strip: the LEDs at the edges of the pressure area no longer flicker during tests.
  - A load cell's LEDs light only after it has read 150 g or more for 0.3 s, and go back only after it has read less than 50 g for 1 s. Readings in between keep the current state.
  - A lit cell starts at 10 % of the way from the zero colour to the maximum colour, so lightly loaded cells are clearly lit instead of sitting at the lowest LED levels, where WS2812 LEDs visibly flicker.
- App unchanged (1.3.13).

### Control firmware 1.0.94 — 2026-12-07
- LED strip during tests: LEDs no longer flash now and then.
  - The 360 LEDs are sent by the RMT peripheral, whose small memory is refilled by an interrupt while sending. Wi-Fi and Bluetooth interrupts could delay the refill, and the strip then received garbage for one frame. The strip now has twice the RMT memory and the highest interrupt priority.
  - A frame is sent only when it changed (and once a second anyway), so there are far fewer chances for a disturbed frame.
  - Load cells at the edge of the pressure area no longer flip between the zero colour and lit: a cell lights from 100 g and goes dark again below 60 g (was a single 80 g limit).
- App unchanged (1.3.13).

### App 1.3.13 and control firmware 1.0.93 — 2026-12-07
- **Wi-Fi firmware updates:** with Wi-Fi running the tester had only about 30 KB of memory free (lowest 28 KB), too little for the network buffers and for unpacking a compressed update, so uploads stalled ("Uploading firmware at byte 18,048 failed"). 1.0.93 frees its 96 KB continuous-test buffer while a firmware upload runs and takes it back afterwards.
- An upload that receives no block for 10 s is cancelled, so the tester does not stay in maintenance after a dropped link (commands rejected with status 3, "speed test needs 1.0.87").
- A full network send buffer no longer blocks the tester for a long time (1.0.89 could retry a reply for minutes).
- App 1.3.13: the tester ↔ app speed test over USB keeps 8 commands in flight (24 overflowed the tester's 4 KB USB receive buffer: "no reply to command 0x67").

### App 1.3.12 and control firmware 1.0.92 — 2026-12-07
- **Fix:** a firmware update over Wi-Fi stalled during the upload and ended with "An existing connection was forcibly closed by the remote host". The app no longer streams over Wi-Fi; it sends bursts of 24 blocks and waits for them, as over Bluetooth (still compressed with control 1.0.91+).
- Control 1.0.92: an upload interrupted by a dropped connection no longer blocks the next attempt ("0x49 rejected, status 3") until the tester is restarted.
- Control 1.0.92 records why it restarted (power on, software, crash, watchdog, low supply voltage); the app shows it on the Log page.

### App 1.3.11 and control firmware 1.0.91 — 2026-12-07
- **Fix:** a firmware update over Wi-Fi stopped at "Opening firmware upload failed. Command 0x49 rejected (status 3)". The control firmware accepted compressed uploads only over Bluetooth, and the app (1.3.7 and later) sent them compressed over Wi-Fi too.
  - Control 1.0.91 accepts compressed uploads over Wi-Fi, and refuses cleanly if it lacks the memory to unpack one.
  - App 1.3.11 sends testers on older firmware the plain image over Wi-Fi, and falls back to the plain image whenever a compressed upload is refused.

### App 1.3.10 and control firmware 1.0.90 — 2026-12-07
- **Fix:** firmware updates over Wi-Fi failed. The app streams the firmware over Wi-Fi without pauses, so the tester's command task never waited, the idle task never ran and the 2-second watchdog restarted the tester in the middle of the upload. Control 1.0.90 gives way briefly at least every 0.1 s.
- App 1.3.10 streams only to control 1.0.90 or later; to older firmware it sends bursts of 24 blocks and waits for them (as over Bluetooth), so the update to 1.0.90 itself also works over Wi-Fi.

### App 1.3.9 and control firmware 1.0.89 — 2026-12-07
- **Fix:** with control 1.0.88 the Wi-Fi speed test and firmware updates over Wi-Fi failed ("no reply to command 0x67"). 1.0.88's larger Wi-Fi buffers and 48 commands in flight used more memory than the tester has to spare. 1.0.89 returns to the 1.0.87 Wi-Fi buffer sizes and keeps a TCP window twice the 1.0.87 size (11.5 KB); the app keeps 24 commands in flight.
- A reply that cannot be sent at once (network buffers full) now waits briefly instead of being lost.
- The Wi-Fi card shows the tester's free memory, the lowest since start and any lost Wi-Fi replies; a failed speed test shows them too.
- **Install 1.0.89 over USB** (Device → Connection: USB → Firmware update → Control board from GitHub) if an update over Wi-Fi fails.

### App 1.3.8 and control firmware 1.0.88 — 2026-12-07
- Faster Wi-Fi. The tester's TCP window was 5.7 KB, which limits a connection to about 50 KB/s at a typical Wi-Fi round trip; it is now 23 KB, with more Wi-Fi buffers and a larger block-ack window. If the tester lacks memory for the larger buffers it starts Wi-Fi with the old sizes.
- Bluetooth advertises every 100–150 ms instead of 30–60 ms: the ESP32-C6 has one radio for both, so Wi-Fi gets more air time. The tester is still found within a second.
- The tester queues 64 commands (was 32); the app keeps 48 firmware blocks in flight over Wi-Fi, and the speed test uses the same sliding window. The speed test also shows the signal strength and the tester's free memory.

### App 1.3.7 and control firmware 1.0.87 — 2026-12-07
- **Wi-Fi speed test** (Device page → Wi-Fi speed test, needs control 1.0.87):
  - *Tester ↔ app*: round-trip time and throughput in both directions over the link in use (connect over Wi-Fi to test Wi-Fi).
  - *Tester → internet*: the tester downloads a test file (plain http) over its own Wi-Fi for up to 10 s and reports the speed, name lookup and connection time — or why it has no internet access.
- **Faster firmware updates over Wi-Fi:** the app compresses the firmware and streams it with 24 blocks in flight instead of sending 128 bytes and waiting for each reply (about 3 KB/s before). Works with any control firmware that has Wi-Fi (1.0.77+); only the app needs updating.

### App 1.3.6 and control firmware 1.0.86 — 2026-12-07
- Wi-Fi: the compatibility modes (Wi-Fi 4, no PMF, 802.11b/g) are removed. They made joining slow and could leave the tester on a slow link. The tester always uses the normal mode and retries after 1, 2 and 4 s, then every 8 s.
- Firmware updates work over USB, Bluetooth and Wi-Fi (Wi-Fi is the fastest wireless option).

### App 1.3.5 — 2026-12-07
- While connected by USB, the app reads the tester's Wi-Fi state every 3 seconds and shows it in the header (e.g. "Wi-Fi 192.168.1.20") and on the Device page (network, state, IP address, signal); the Wi-Fi network card stays current. The address is remembered for connecting over Wi-Fi.
- Wi-Fi search: when no tester answers, the app pings the tester's last known address. If it answers, the network only blocks the search (press Connect to use the address); if not, the PC cannot reach the tester (client/AP isolation or another network). Otherwise it lists what to check.

### App 1.3.4 and control firmware 1.0.85 — 2026-12-07
- Wi-Fi: a fourth compatibility mode (802.11b/g only, no PMF or fast roaming) for access points that drop newer devices. The tester retries quickly until it has tried every mode, then slows down.
- The Wi-Fi card on the Device page shows the tester's MAC address (for a network allow list), the access point and channel of the last attempt, how long the tester stayed joined before it was dropped, and how many tries failed. When every mode has failed it says so: the cause is then a router setting, not the password.

### App 1.3.3 and control firmware 1.0.84 — 2026-12-07
- LED strip: at the end of a test the strip keeps the picture of the compressed area still until the next action (new test, Release load, Up/Down, STOP). Before, LEDs on lightly loaded or noisy load cells flashed while the ski stayed loaded. During a test a load cell that misses readings keeps its colour for up to 1.5 s (was 0.5 s).
- Wi-Fi (from 1.0.83, not published separately): when an access point accepts the tester and then disconnects it before it gets an address (reason code 36 "station leaving", and similar), the tester now counts that as a failed attempt and tries the compatibility modes (Wi-Fi 4 only, then Wi-Fi 4 without PMF/fast roaming). In 1.0.82 only outright refusals did.
- The Wi-Fi card explains these codes in plain words (band steering to 5 GHz, minimum-signal rules, MAC filters or device limits) instead of showing only the number.

### App 1.3.2 and control firmware 1.0.82 — 2026-12-07
- Wi-Fi works with more office networks. When an access point refuses the tester twice, it tries compatibility modes in turn: Wi-Fi 4 only (some office access points refuse Wi-Fi 6 devices), then Wi-Fi 4 without protected management frames and fast roaming (older WPA2 access points). The mode that works is kept.
- Fast roaming, radio measurement and BSS transition (802.11r/k/v) are supported, as used by many office Wi-Fi systems.
- The Wi-Fi card shows the reason code and the compatibility mode in use, and waits up to a minute while the tester tries the modes.

### App 1.3.1 and control firmware 1.0.81 — 2026-12-07
- Wi-Fi set-up: **Scan** on the Device page (Wi-Fi network card) lists the networks the tester itself can see, with signal strength and security; pick yours to fill in the name. A network that is not listed is out of reach (5 GHz only, or too far).
- When the tester cannot join, the app now says why: network not found, wrong password, security type not supported, weak signal, or refused by the router (instead of one combined message).
- The tester now also joins WPA3 networks that need the newer handshake (common on Wi-Fi 6 routers) and picks the strongest access point of the network (mesh systems).

### Control firmware 1.0.80 (and bridge 1.0.79) — 2026-12-04
- Fix: installing the larger Wi-Fi firmware (1.0.77 and later, about 1.3 MB) failed at "Verifying uploaded firmware". The tester checks the uploaded file in one go; for a file this size the check took over 2 s and the watchdog restarted the tester. From 1.0.79 the check pauses briefly while it runs.
- **If your tester runs 1.0.76 or older** (or the update fails at "Verifying uploaded firmware"), install the bridge first: Device → Firmware update → choose a file → [`firmware/ski-control-bridge.bin`](firmware/ski-control-bridge.bin) (download it together with `ski-control-bridge.manifest.json` into the same folder). The bridge (1.0.79) has everything except Wi-Fi and is small enough for the old check. Then install 1.0.80 as usual (*Control board from GitHub*).
- Includes everything in 1.0.78 (E-stop release, Wi-Fi).

### App 1.3.0 and control firmware 1.0.78 — 2026-12-04
- New **Settings → Data handling**:
  - Smoothing: a load cell reading above 0.1 kgf (adjustable) shows the average of itself and the two load cells next to it.
  - A load cell disabled on the Calibration page shows the average of the nearest working load cells on each side.
  - Applies to the load distribution, statistics, comparisons and the LED strip review. Recorded data and CSV exports stay as measured.
- Test page: the ski ID can be typed (up to 32 letters or digits). An existing ID opens that ski; a new one creates a ski with that ID. Empty gives the next automatic ID.
- Test page: the body weight and single kgf boxes line up at the bottom with the buttons. The sum of all load cells is no longer shown (here or on the Compare page).
- Compare page: a slider steps through every applied force both results recorded.
- Calibration page: the board selectors always show the board number; Disable/Enable for the selected sensor is now beside Zero, Span, Save and Discard.
- Top bar: Full screen is an icon (F11 still works).
- Control firmware 1.0.78: releasing (resetting) the E-stop releases the load — if the ski may be loaded, the actuator moves up for the retract time.

### App 1.2.9 and control firmware 1.0.77 — 2026-12-04
- New: Wi-Fi connection. Connect the tester by USB, then on the Device page under **Wi-Fi network** enter the network name and password and press **Save to tester** (this works over USB only). Any PC on the same Wi-Fi can then choose **Wi-Fi** under Connection, press **Search** and connect. One PC at a time; a new connection replaces the old one. The tester needs a 2.4 GHz network.
- The app remembers the last link: if it was Wi-Fi, it connects to the same tester address at start-up.
- The control firmware is larger with Wi-Fi (about 1.3 MB), so a firmware update over Bluetooth takes longer.

### App 1.2.8 and control firmware 1.0.76 — 2026-12-04
- Faster on older Bluetooth adapters (for example the Marvell AVASTAR in Surface laptops):
  - The tester offers a wider range of connection timing (7.5–30 ms), so older adapters can accept a fast setting instead of falling back to a slow default.
  - The tester remembers each daughter board's identity, and the app reads all eight in one exchange instead of one request per board.
  - On a slow link (status reply over 0.4 s) the app reads the tester once a second instead of every 0.4 s, so the link is not kept full. The Log page notes when this switches.

### App 1.2.7 and control firmware 1.0.75 — 2026-12-04
- Bluetooth: no more repeated "no reply to command 0x40" on some PCs. The tester always sends a reply in full, waiting briefly when its Bluetooth buffers are full instead of dropping the rest, and has twice the buffers. The app allows 3 s for a status reply, retries one missed reply quietly, and logs the Bluetooth packet size (ATT MTU) on connect.

### App 1.2.6 and control firmware 1.0.74 — 2026-12-04
- Fix: a newly paired PC connected but got no answer ("Waiting for the controller status reply… no reply to command 0x40"). The tester now answers every connected PC with an encrypted link, and the app renews its Bluetooth subscription on each connect (this also helps with older control firmware).

### Control firmware 1.0.73 — 2026-12-04
- Bluetooth pairing with another PC works: a PC that removed the tester and pairs again replaces its old pairing (before, it was refused and never connected), and when the pairing memory is full the oldest pairing makes room. Up to 8 PCs are remembered (was 3).

### App 1.2.5 and control firmware 1.0.72 — 2026-12-04
- Force limit up to 120 kgf (was 100), and stepped tests up to 120 steps. Set it on Settings → Test procedure → Force limit. Control firmware before 1.0.72 keeps a 100 kgf maximum.
- Piano page: keyboard 1 is load cells 120 → 72 and keyboard 2 is load cells 49 → 1, each C2 to C6 from left to right. Every key shows its note name.
- Piano page: clicking a key plays the note and lights that key's LEDs in its note colour (control firmware 1.0.72).

### App 1.2.4 and control firmware 1.0.71 — 2026-12-03
- Test page: moving the slider under the load distribution diagram shows the same step on the LED strip, in the force-light colours (needs control firmware 1.0.71). The strip returns to the live force lights when you leave the Test page or start a test.
- Test page: **Export CSV** saves the recorded data of the shown result. A continuous full test gives every reading: one row per main load cell reading (80/s) with each load cell's nearest reading in grams and in raw counts. Other results give one row per step.

### Control firmware 1.0.70 — 2026-12-03
- No more false "daughter board stopped replying / replies again" warnings right after the tester starts or the boards are switched on: the boards take a few seconds to start one after another, and a board is only reported when it has not answered for 10 s.

### App 1.2.3 — 2026-12-03
- Bluetooth connecting no longer freezes the app or stops a Bluetooth mouse: the app first listens (passively) for the tester and only connects when it is found, every connection step has a time limit, and the stored Bluetooth service list is used instead of asking the tester each time.
- Search nearby stops after 10 s, and automatic reconnects wait longer between attempts.

### Control firmware 1.0.69 and daughter firmware 1.0.5 — 2026-12-03
- LED force lights are steadier: the colour follows a smoothed force (about 0.25 s), forces below 80 g show the zero colour, and the colour only changes when the force moves by 30 g or more. The lightly loaded cells around the centre no longer jump between colours.
- Daughter boards ignore a single bad reading: each load cell reports the median of its last three readings, so one spike from a load cell no longer reaches the app, the tests or the LEDs. Recorded full-rate data stays unfiltered.
- The control board includes daughter firmware 1.0.5 and updates the daughter boards automatically when the tester is idle.

### Control firmware 1.0.68 — 2026-12-03
- The load cells always read at 80 readings per second. Each daughter board is switched once (while no test runs) and keeps that setting. Tests no longer switch the rate at their start and end, which caused about a second of "no fresh reading" on whole boards, dark LEDs in the pressure zone and a dropout at the start of a continuous test.
- LED force lights keep a load cell's last good force for 0.5 s, so a short gap does not blink.

### App 1.2.2 — 2026-12-03
- The Piano page no longer switches the load cell rate with control firmware 1.0.68 (they are always at 80/s).

### Control firmware 1.0.67 — 2026-12-03
- LED strip: each load cell lights its own LEDs, coloured by the force on it (zero colour → maximum colour). A load cell without a valid reading stays dark; the rest keep working.
- The force lights are on as soon as the tester starts, and the LED settings from the app are kept on the tester.

### App 1.2.1 — 2026-12-03
- Statistics card: a progress bar shows while a test runs, while the recorded data is read and while the statistics are calculated.
- The LED strip settings are applied every time the app connects.

### Control firmware 1.0.66 and daughter firmware 1.0.4 — 2026-12-03
- New continuous full test (default): the actuator moves at full speed until it touches the ski, then presses so the force rises at a constant 2 kgf/s, with the drive kept between 10 % and 20 %, up to the target.
- Every reading is recorded: each daughter board keeps all readings of its 15 load cells (80 per second) in one-second blocks, and the control board collects them once a second together with every main load cell reading and passes them to the app.
- All boards close their one-second block at the same moment, so the readings line up in time.
- Overload and sensor checks keep running in real time during the test.
- The control board includes daughter firmware 1.0.4 and updates the daughter boards automatically when the tester is idle.
- New settings on Settings → Test procedure: full test movement (continuous / run-stop / hold), loading rate, drive range.

### App 1.2.0 — 2026-12-03
- Continuous full test: the app reads the recorded data during the test (USB or Bluetooth), keeps it with the result (streams folder beside the library) and takes the step snapshots from the full-rate data. The Log page reports the amount of data, the link speed and any block that was lost.

### Control firmware 1.0.65 — 2026-12-03
- Keeps the app's settings (bed geometry, off-zero highlight, auto zero, LED strip) so every PC connecting to the tester gets the same settings.
- Keeps an event log of warnings and errors: each load cell that becomes invalid (with the cause: not calibrated, stale, ADC clipped) or valid again, a daughter board that stops replying, the main load cell, test faults and recovered dropouts.

### App 1.1.9 — 2026-12-03
- All settings are saved on the tester and read back every time the app connects (needs control firmware 1.0.65).
- New Log page: warnings and errors from the app and the tester, with a filter for load cells; kept between app starts.
- Test page: the load distribution is drawn as bars from load cell 120 (tip, left) to load cell 1 (tail, right).
- New installs assume the ski tip at load cell 120 (Settings → Bed geometry).

### Control firmware 1.0.64 — 2026-12-03
- All daughter boards are read at the same moment: one broadcast request, all 120 load cells sampled within about 1–2 ms, a full read in about 15–20 ms instead of about 60 ms.
- New run/stop full test (default): the load cells switch to 80 readings/s, the actuator runs 10 ms and stops at least 40 ms, and the main load cell and all 120 cells are measured while it is still. A reading is recorded each time the force passes the next step. From 50 kgf each run is at 10 % drive.
- New settings on Settings → Test procedure: full test movement, run time, stop time, slow drive from, slow drive.

### App 1.1.8 — 2026-12-03
- Settings → Test procedure: run/stop full test settings (needs control firmware 1.0.64).

### Control firmware 1.0.63 — 2026-12-03
- The actuator no longer releases after a test: the test ends at its last step with the ski still loaded and the actuator braked. Press Release load (or Up) to lift it.
- After a fault the actuator also stays where it stopped (the 1.0.62 automatic unload is now off by default).
- New setting on Settings → Test procedure: after the test — stay at the test load (default) or release.

### App 1.1.7 — 2026-12-03
- Settings → Test procedure: after the test (needs control firmware 1.0.63). The test log reminds you to press Release load.

### Control firmware 1.0.62 — 2026-12-03
- After a fault during a test (sensor, overload, timeout, lost PC link) the actuator now moves up and unloads the ski, instead of stopping where it was and leaving the ski pressed. The fault is still shown. E-stop never moves the actuator; STOP cancels the unloading.
- New setting on Settings → Test procedure: after a fault — move up (default) or stay.

### App 1.1.6 — 2026-12-03
- Settings → Test procedure: after a fault (needs control firmware 1.0.62). The test log says when the actuator is unloading after a fault.

### Control firmware 1.0.61 — 2026-12-03
- A test no longer stops at the first invalid sensor reading. The actuator stops and the test waits up to 2 s for valid readings (a daughter board missing replies or reporting a bad cell, or the main load cell going stale), then continues after a short settle pause. Only if they don't come back does it stop with a sensor fault. Overload still stops at once.
- A daughter board that stops replying is reported as a communication dropout instead of "invalid readings".
- New setting on Settings → Test procedure: sensor dropout recovery (2 s, 0 = off).

### App 1.1.5 — 2026-12-03
- Settings → Test procedure: sensor dropout recovery time (needs control firmware 1.0.61).
- The test log says how many sensor dropouts a test recovered from, and explains a board that stopped replying.

### Control firmware 1.0.60 — 2026-12-03
- Single test slows down gradually as the force approaches the target:
  - Slowing starts 20 % of the target before the fine zone (14 kgf for a 70 kgf test) instead of only the last 2 kgf.
  - The drive is lowered by at most 50 % per second, so going from the full-speed approach to pressing is smooth, not a jump.
  - Short tests still slow down in time (no extra overshoot).
- New settings on Settings → Actuator: slow-down range (% of target) and slow-down rate (% per second).

### App 1.1.4 — 2026-12-03
- Settings → Actuator: slow-down range (% of target) and slow-down rate for the single test (needs control firmware 1.0.60).

### Control firmware 1.0.59 — 2026-12-03
- Single test no longer oscillates when it approaches the target force:
  - The drive slows down to the minimum drive before it reaches the last 2 kgf.
  - In the last 2 kgf the actuator moves in short pulses at the minimum drive and stops for 0.5 s after each, so the main load cell settles before the force is judged again.
  - Each pulse is adapted to cover about half of the remaining force, so it neither creeps nor overshoots. If a pulse does not move the ski, the next one is longer and slightly stronger (stall boost).
- Stepped tests are unchanged.
- New settings on Settings → Actuator: fine approach range (2 kgf, 0 = off), pulse (150 ms), settle wait (500 ms).

### App 1.1.3 — 2026-12-03
- Settings → Actuator: fine approach range, pulse and settle wait for the single test (needs control firmware 1.0.59).
- Fix: Settings → Test procedure fields were greyed out (with a wrong "install 1.0.49" note) on control firmware 1.0.55 and later.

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
