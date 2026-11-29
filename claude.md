# Sequenzboard — Full System Context (ESP32 Firmware + Pi Game Logic)

> **Living document.** This file describes the CURRENT state of the whole
> Sequenzboard system so that an AI agent working on the ESP32 firmware has
> complete context: the firmware itself, the serial protocol, and the game
> logic on the Raspberry Pi that drives it.
>
> ⚠ **AUTO-UPDATE RULE (mandatory):** after implementing ANY change to the
> firmware — new commands, changed behavior, new config constants, timing
> changes, version bumps, bug fixes with protocol impact — update the relevant
> sections of this file **in the same commit**. This file must never lag
> behind the code.

---

# 1. System overview

The **Sequenzboard** is an interactive climbing training board:

- A climbing wall with **34 holds** (`H01`–`H34`), each touch-sensitive
  (capacitive) and illuminated by addressable LEDs.
- A **Raspberry Pi 5** runs the kiosk app (touchscreen UI + game logic).
- An **ESP32-S3** (this repository) is the **hardware executor**: it drives
  the LEDs and reads the touch sensors, connected to the Pi via USB serial.

```
┌────────────────────────────┐  USB serial, 115200 baud   ┌──────────────────────────┐
│ Raspberry Pi 5             │  ASCII lines + #id         │ ESP32-S3-DevKitC-1       │
│ • Svelte kiosk frontend    │ ◄────────────────────────► │ • 2× WS2812 strips (260) │
│ • FastAPI backend          │  SHOW/EXPECT/SUCCESS...    │ • 5× CAP1188 (I²C)       │
│ • ALL game logic           │  TOUCHED/ACK/DONE...       │ • NO game logic          │
└────────────────────────────┘                            └──────────────────────────┘
```

**Division of responsibility (never violate this):** the Pi decides *what*
happens (sequences, turns, timeouts, scoring); the ESP32 executes *how*
(light this hold, arm that sensor, report touches). Never add game state,
sequence logic, or gameplay timing decisions to the firmware.

This repo (`maiksteffan/hardware_abstraction_layer`) contains the firmware.
The Pi app lives in `RaspberryPI_Kiosk_App/sequenzboard/` (checkout of the
separate repo `FinnStf/sequenzboard`) — read it for context, do not modify it
from here.

Current versions ([include/Config.h](include/Config.h)):

| Constant | Value |
|---|---|
| `FIRMWARE_VERSION` | `1.10.1` |
| `PROTOCOL_VERSION` | `3` (H01..H{holdCount} 3-char position tokens, per active board profile) |
| `BOARD_TYPE` | `ESP32_S3_DEVKITC_1` (overridable per build env) |

---

# 2. The ESP32 firmware (this repository)

## 2.1 Hardware

| Component | Details |
|---|---|
| MCU | ESP32-S3-DevKitC-1-N8R8 (8 MB flash, 8 MB PSRAM), serial over native USB-CDC |
| LED strips | 2× WS2812/NeoPixel, 260 LEDs each, data on GPIO 18 / GPIO 17 |
| Touch | 5× CAP1188 (I²C addresses 0x28–0x2C), SDA=GPIO7, SCL=GPIO6, up to 8 channels per chip as selected by the profile (v2 H32 uses CS8) |
| Legacy board | classic ESP32 WROOM still buildable via `pio run -e esp32dev` (pins overridden by build flags) |

### Board profiles

One binary serves every physical board build. Everything that differs between
builds — hold count, sensor count and I²C addresses, `inputMappings[]`
(hold → chip+channel), `ledMappings[]` / `ledMirrors[]` (hold → strip position;
a mirror = second LED block for the same hold on the other strip), LED width
and strip lengths — lives in a `BoardProfile`.

Profiles are declared in [src/BoardProfiles.cpp](src/BoardProfiles.cpp), the
types and ceilings in [include/BoardProfile.h](include/BoardProfile.h). Read
the active one with `activeBoardProfile()`; **never** hard-code a hold or
sensor count. Per-hold arrays are sized `MAX_HOLDS` (99, the cap implied by the
4-byte position token) and per-sensor arrays `MAX_SENSORS`, while every loop
bound and range check uses the active profile's counts.

Adding a board version = one entry in `PROFILES[]`. Rewiring an existing board
is a **new slug**, not an edit: the Pi has no other way to tell two wirings of
`v1` apart.

The Pi names the profile during the startup handshake; until then the default
profile is active. See `docs/Board_Version_Firmware_Profiles.md` in the
Sequenzboard repo.

## 2.2 Dual-core FreeRTOS architecture

| Core | Runs | Owns |
|---|---|---|
| **Core 0** | `touchPollingTask` → `TouchController::tick()` every 5 ms (`vTaskDelayUntil`) | The sensor poll and what is read on its behalf (`TOUCH_STATE`, `SENSOR_DIAG`) |
| **Core 1** | Arduino `loop()` | Serial RX/TX, command execution, ALL NeoPixel writes; the register access of `VALUE`, `GET_SENSITIVITY`, `SET_SENSITIVITY`, `RECALIBRATE`, `RECALIBRATE_ALL` |

**Both cores talk to the sensor chips.** The Wire lock covers one bus
transaction, not a sequence of them, so a transaction of one core can land
between any two of the other's. Two rules keep that harmless (since 1.6.1):

- **A register read is one transaction.** `TouchController::readRegister()`
  sends the register pointer without a stop and reads with a repeated start;
  the ESP32 Wire library keeps the bus for that pair. With a stop in between,
  the other core could repoint the same chip before the read - a delta was
  then taken for the status byte, or `VALUE` answered with the status byte.
  Never read a register any other way.
- **Nothing read is written back where a constant will do.** Clearing INT
  writes `CAP1188_MAIN_CONTROL_ACTIVE` to `MAIN_CONTROL` instead of
  read-modify-write: a misread byte written back there switched a chip to
  standby, deep sleep or another gain. `SET_SENSITIVITY` still reads its
  register first (the base shift lives in the same byte), which is safe now
  that the read cannot return another register.

A read followed by a write of the same core is still two transactions. That
is fine as long as the other core never writes the same register - the poll
writes `MAIN_CONTROL` only, the command core never does.

Outgoing cross-core events use the **`EventQueue`** (FreeRTOS-mutex-protected,
64 slots). Command-side expectation registration shares a short
`m_expectationMux` critical section with the polling core; no I²C or event
enqueue operation may run inside that critical section. Touch code on Core 0
must never call `LedController` or write to `Serial` directly.

```
loop():                                        // Core 1
  commandController.pollSerial()               // UART bytes -> ring buffer
  commandController.processCompletedLines()    // parse + execute complete lines
  commandController.tick()                     // advance async commands -> DONE
  ledController.tick()                         // step LED animations
  eventQueue.flush(EVENTS_PER_FLUSH)           // drain outgoing events to Serial
```

## 2.3 Modules

| Class | Files | Role |
|---|---|---|
| `CommandController` | [include/CommandController.h](include/CommandController.h), [src/CommandController.cpp](src/CommandController.cpp) | Parses serial lines, executes commands, 32-slot queue for async commands. Owns canonical `parsePosition()`/`indexToPosition()` |
| `EventQueue` | [include/EventQueue.h](include/EventQueue.h), [src/EventQueue.cpp](src/EventQueue.cpp) | Thread-safe ring buffer for all outgoing messages; only writer to `Serial` after startup |
| `LedController` | [include/LedController.h](include/LedController.h), [src/LedController.cpp](src/LedController.cpp) | Hold→LED mapping, solid colors, all animations (non-blocking, stepped from `tick()`) |
| `TouchController` | [include/TouchController.h](include/TouchController.h), [src/TouchController.cpp](src/TouchController.cpp) | CAP1188 driver, debounce, expectation matching, EXPECT_ANY qualification, hands-off detection |
| `StartupController` | [include/StartupController.h](include/StartupController.h), [src/StartupController.cpp](src/StartupController.cpp) | Boot: LED sweep, sensor init + retries, DIAG lines, Pi handshake |
| `main.cpp` | [src/main.cpp](src/main.cpp) | Globals, `setup()`, task creation, main loop |

## 2.4 Startup sequence (blocks inside `setup()`)

0. **`ESP32 BOOT`** banner, then **profile negotiation** — see below. Must come
   before LED and sensor init, which read the per-profile wiring tables.
1. **LED init** + white pixel sweep (visual boot confirmation).
2. **Sensor init**, up to `SENSOR_INIT_MAX_RETRIES` (3) attempts.
3. **Diagnostics on the wire** (Pi logs, ignores unknown keywords):
   `DIAG I2C_SCAN count=... [0x28,...]`, then one
   `DIAG S<n>@0x<addr> OK/FAIL ...` line per sensor.
4. **Handshake loop:** broadcasts `SENSORS READY` or
   `SENSORS FAILED [H01,...]` every 500 ms until the Pi replies
   `ACK SENSORS READY` / `ACK SENSORS FAILED`.
   ⚠ The list inside `SENSORS FAILED [...]` contains the **active** inputs;
   the Pi computes the failed set as the complement.
5. Sends the resolved `INFO` line — now including `boardVersion=` / `holds=` —
   then `HARDWARE INITIALISED` → touch task is created, normal operation.
   (The Pi also still queries `INFO` after connecting.)

### Profile negotiation (step 0)

```
ESP32 -> ESP32 BOOT
ESP32 -> INFO firmware=1.1.0 protocol=3 board=ESP32_S3_DEVKITC_1 profiles=v1 default=v1
Pi    -> BOARD_VERSION v1
ESP32 -> ACK BOARD_VERSION v1 holds=34
```

- The Pi has up to `BOARD_VERSION_TIMEOUT_MS` (3 s) to answer. On timeout the
  **default profile** stays active and boot continues — that is the normal path
  for a dev flash with no Pi attached.
- Unknown slug → `ERR unknown_board_version <slug> [<available>]`, the default
  profile stays active, and the later `INFO` carries `requested=<slug>
  mismatch=1`. The board boots wrong-but-diagnosable rather than not at all.
- Any other line during the wait re-triggers the `INFO` banner, so a
  late-connecting Pi can still drive the exchange.
- `buildBoardInfoLine()` in [src/BoardProfiles.cpp](src/BoardProfiles.cpp) is the
  single source of the `INFO` format — the banner and the `INFO` command
  response must not drift, because the Pi parses both.

## 2.5 Touch pipeline (the tricky part — read before touching TouchController)

Runs on Core 0 every 5 ms:

1. Read each active CAP1188's status register **once** per cycle (cached in
   `PhysicalSensor::lastStatus`) — never per-input reads.
2. Update the profile's logical inputs via `inputMappings`.
3. Clear the INT bit on chips that reported a touch (keeps latching alive):
   one write of `CAP1188_MAIN_CONTROL_ACTIVE` per such chip, no read (see 2.2).
4. Debounce → expectation matching → EXPECT_ANY qualification → hands-off.

**Debounce (asymmetric):** press is instant (`TOUCH_DEBOUNCE_PRESS_MS` = 0);
release is latched `TOUCH_DEBOUNCE_RELEASE_MS` = 500 ms — transient
re-contacts keep the touch held. Release timers are per hold, so releasing
one hold never blocks another hold's press. Since 1.2.5, release uses
`releaseEvidenceMs`: a valid untouched poll contributes its actual sample
interval (only if ≤ `TOUCH_RELEASE_MAX_SAMPLE_GAP_MS`, 50 ms), a valid touched
poll resets the evidence, and a failed status read
pauses it without erasing progress. This avoids indefinite consumption lockout
under periodic I2C errors. Missing samples and long bus gaps cannot confirm a
release from stale cached state. A consumed
hold still needs the full release latch before re-grabbing it can count again.

**Single-consumption rule (`pressConsumed`, critical fix in v1.0.4):** each
debounced press edge may satisfy **exactly one** `EXPECT`/`EXPECT_ANY_EXCEPT`. Set
when a `TOUCHED` is reported, cleared only on genuine release + re-grab.
Without it, a continuously held hold satisfied every re-armed `EXPECT` within
the freshness window and alternating two-hold sequences ping-ponged instantly
(false double touches). **Preserve this invariant in any refactor.**
Both expectation types now use this same flag; there is no separate
queue-batch used mask to accidentally prevent reuse after a genuine release.

**Single-hold expectations (since 1.2.4):** `setExpectDown()` and
`setExpectUp()` atomically publish a request; `processPointExpectations()`
evaluates it on every sensor tick, not only on edges. An already-held EXPECT
fires within one poll only if its status read is valid,
`currentTouched && debouncedTouched && !pressConsumed` and the press is at most
`EXPECT_HELD_FRESH_MS` (2 s) old. A raw-untouched hold still inside the release
latch cannot satisfy a new EXPECT. EXPECT_RELEASE likewise handles an already
debounced-released input on the next valid poll. This removes the old
check-then-arm race between command registration and a press on the other core.

**Reliable touch reports:** a matched EXPECT/EXPECT_RELEASE is retained as a
pending report until `EventQueue` accepts it; a qualified EXPECT_ANY similarly
reserves its expectation and retains one pending report while further candidates
wait. Queue-full or queue-mutex timeouts do not silently consume/drop the event.
A claimed grab stays consumed to avoid duplicate reports, even if delivery is
delayed beyond release or freshness expiry. Per-request revision counters keep
completion of an old delivery from clearing a concurrently rearmed command,
including commands without ids. Replacing/clearing an expectation cancels its
undelivered point report; `CLEAN_QUEUE` also drops pending ANY reports.
Since 1.2.5, polling-core submissions use `MUTEX_TIMEOUT_TOUCH_QUEUE_MS = 0`:
event queue contention never adds 10 ms per pending report to the sensor tick.
Point/ANY reports retry without blocking, as do current occupancy transitions.
Command-side queue calls keep their existing timeout.

**EXPECT_ANY qualification (brush-by rejection):** `EXPECT <pos>` is instant
(only the armed hold can fire), but `EXPECT_ANY_EXCEPT` arms every hold but the listed ones, so a new
press must survive a 150 ms confirmation window (`AnyCandidate`):
persistence (≥3 consecutive untouched samples cancels), delta consistency
(≥70 % of samples with CAP1188 delta ≥ 48; degrades gracefully on I²C
failures), and sweep plausibility (≥3 press edges in 500 ms = arm sweeping
across the wall → all decisions deferred 400 ms). Every press opens a candidate,
even while no expectation is queued, so a new hold grabbed during a Pi rearm
gap is not lost. Fresh candidates stay pending when the queue is empty or the
current expectation excludes their hold, and can satisfy a later eligible
expectation within `EXPECT_HELD_FRESH_MS` (2 s from the original press).
After a raw dropout cancels qualification, re-contact during the release latch
restarts it only for fresh, unconsumed grabs; consumed grabs never fire twice.
`CLEAN_QUEUE` still discards all pending candidates. No event is emitted without
an eligible expectation, and status-read failures cannot qualify cached contact.
Raw candidate tracking continues during rearm gaps, but delta-register sampling
is skipped when the EXPECT_ANY queue is empty, keeping recording-only I2C work
out of ordinary single-hold sequence replay.

**On-demand diagnosis (since 1.2.5):** `TOUCH_STATE <pos> [#id]` gets ACK then
one polling-core snapshot of sensor-active/read-valid/raw/debounced/consumed
state, press age, observed release evidence, and single-hold expectation/pending
flags. It adds no I2C reads, never recalibrates or consumes a grab, and retries
delivery with zero mutex wait. Query before recalibrating a blocked hold to
distinguish sensor silence, invalid I2C reads, consumption and delivery gating.
Only one diagnostic request should be outstanding; a newer request replaces
an undelivered one. Existing protocol messages/ids are unchanged.

**Chip-register diagnosis (since 1.6.0):** `TOUCH_STATE` shows the firmware's
own view, and that view is clean when a CAP1188 blocks a channel itself: the
status read is valid, the hold is simply never reported as touched, and `VALUE`
reads 0 even under a hand. The chip forces a channel's delta to 0 while its
noise detector flags it (signal outside the analog block's operating region,
low-frequency or RF noise - both filters are on by default and the firmware
does not touch them), and its automatic recalibration is digital only, so such
a channel stays dead until `RECALIBRATE` redoes the analog calibration too.
`SENSOR_DIAG <pos> [#id]` reads the registers that tell these states apart
(`SensorDiag` in TouchController.h): noise flags, status, delta, base count,
the 10-bit analog calibration value, threshold, main control (standby / deep
sleep / gain), general status, input enable, both configuration registers,
recalibration configuration, calibration-activate and the multiple-touch
register - the last one is written 0x00 by `initSensor()`, so its power-on
value 0x80 means the chip restarted after the firmware configured it.
Like `TOUCH_STATE` it is requested by the command core and served by the
polling core, so its sixteen reads cannot interleave with a status poll; they
take longer than one poll interval (one late poll per request), are done once
per request, and a reply the event queue refuses is offered again from the
stored copy. It reads only - no INT clear, no recalibration - because the
state it shows is exactly what a recalibration erases. Every register is read
on its own and tried `SENSOR_DIAG_READ_ATTEMPTS` (2) times; one that still
does not answer leaves its key out of the reply and is listed by its address
in `miss=` (since 1.6.2 - before, one refused register made the whole reply
`valid=0`, which looked like a dead chip on a hold whose `VALUE` read fine).
`valid=0` now means the chip answered none of the sixteen. The firmware interprets
nothing; the Pi names the findings (`backend/app/services/sensor_diagnostics.py`).
One outstanding request; a newer one replaces an undelivered one.

**Hands-off detection:** while enabled, emits `HANDS_ON`/`HANDS_OFF` on
board-occupancy transitions; enabling reports the current state immediately.
The 500 ms release latch means `HANDS_OFF` lags the last release by ~0.5 s.
Disabled by `HANDSOFF_DETECTION_OFF` and by `CLEAN_QUEUE`.

## 2.6 LED system

- Each hold lights a block of `LED_POSITION_WIDTH` = 5 LEDs (center ± 2);
  mirrored positions light on both strips.
- Colors (Config.h §8): **SHOW = dark purple (80,0,205)**, SUCCESS/BLINK = green,
  FAIL = red, RECORD glow = dim white (30,30,30).
- Animations (all non-blocking, stepped in `tick()` on Core 1): success
  expansion, blink, sequence-completed pulses, defeat pulses. Async commands
  report `DONE` via
  `CommandController::tickCommand()` polling `is...Complete()`.
- `HIDE_ALL` ends every full-board animation (sequence-completed, defeat),
  and its command reports `DONE` on the next tick. A full-board
  animation repaints every LED each step and blanks the board at its end, so
  one left running would wipe whatever the Pi lights after the `HIDE_ALL` -
  the Pi starts every run with one.

### Hold-time gauge

A hold's core and its success rings form one unbroken run of physical LEDs
around the mapped index, so `HOLD_GAUGE <pos> <percent>` can light that run
from the center outward: 100 % is the full green block, 0 % the center LED
alone. The geometry lives in the pure, host-tested
[include/HoldGauge.h](include/HoldGauge.h) — with a 5-LED core and 4 rings a
hold has 7 levels (1/3/5/7/9/11/13 LEDs).

Workouts can require a hold to stay gripped for a minimum time; the Pi ticks
the remaining percentage down and the block shrinks with it. The value is
**absolute**, not a step up or down, so a dropped command is
corrected by the next one, and the firmware keeps no timer: it never decides
when the hold time is over. `PositionState::GAUGE` is a static state — `SHOW`,
`SUCCESS`, `FAIL`, `BLINK`, `HIDE` and `HIDE_ALL` clear it like an expanded block, and
the snake repaints over it as usual.

`SHOW_GAUGE <pos> <percent>` (since 1.7.0) is the same gauge in the SHOW
color: the next hold as a fuse that burns down while the Pi's time to grab it
runs out (the timed game "Countdown-Jagd"; green stays "done"). Both commands
share `LedController::gauge()` and the `GAUGE` state; the color is kept as the
position's core color, which `paintGauge()` draws in and the snake's repaint
restores. `paintGauge()` always draws the whole span, lit or dark, so
`HOLD_GAUGE` on a blue fuse (or `SHOW_GAUGE` on a green gauge) recolors the
whole block in one command — the Pi paints a grabbed hold green with
`HOLD_GAUGE <pos> 100`. The firmware keeps no timer here either.

### Smooth bars: SHOW_BAR and HOLD_BAR

`SHOW_BAR <pos> <0-1000>` and `HOLD_BAR <pos> <0-1000>` (since 1.9.0) are the
two gauges without steps: the `SHOW_GAUGE` block in blue (the next hold of the
game Fuse, its time to be grabbed running out) and the `HOLD_GAUGE` block in
green (how much longer a workout hold must stay gripped). Same run of LEDs,
but per mille (geometry in the pure, host-tested
[include/BarGauge.h](include/BarGauge.h)): the LED at the end of the bar is
only partly lit, so the bar shrinks continuously instead of in seven steps.
The cover is squared before it dims the LED (LEDs look brighter than their
share of light), so the end fades out evenly. At 0 the center LED alone stays
on, like a gauge at 0: the Pi decides when the time is over. The Pi sends a
bar about every 40 ms.

Both share `LedController::bar()` and `PositionState::BAR`, a static state
like `GAUGE`: the color is kept as the core color (so switching between blue
and green, or to a gauge, repaints the whole block), it is cleared by `SHOW`,
`SUCCESS`, `FAIL`, `BLINK`, `HIDE` and `HIDE_ALL`, and covers the full block for the
snake. The firmware keeps no timer. The Pi uses `SHOW_BAR` when `INFO` lists
`features=showbar` and `HOLD_BAR` when it lists `features=holdbar`, else the
stepped gauges.

### LED offset (per-board correction)

A profile says which LED lights a hold on every board of that build. On one
wall a block may still sit a few LEDs off — the strip glued a little further
along, a hold bolted next to its mark. That is a property of a single board,
so it is **not** a profile and not a new slug: the Pi keeps one small
correction per hold and sends it after every boot
(`LED_OFFSET <pos> <n>`). The firmware keeps it in RAM only
(`LedOffsets`, [include/LedOffset.h](include/LedOffset.h), pure and
host-tested), `LedController::begin()` clears it, and offset 0 is exactly the
profile.

- **Counted along the track**, not along the strip: +1 is index+1 on strip 1
  and index-1 on strip 2 (`shiftAlongTrack()` in SnakeTrack.h). A mirrored
  hold has one block on each strip and the strips run in opposite directions
  past it; along the track both blocks move the same way on the wall.
- **One lookup:** every place that needs a position's LED goes through
  `LedController::ledIndex()` — `paint()`, the gauge, the snake's repaint
  spans. Do not read `mapping->index` directly anywhere else.
- **Bounded:** `-LED_OFFSET_MAX..LED_OFFSET_MAX` (5), and refused when the
  center LED of the block or of its mirror would leave its strip. Anything
  larger is a wrong mapping and belongs in the profile.
- **Live:** changing the offset of a lit position releases the LEDs it was on
  (repainting an overlapped neighbour, like a passing snake does) and repaints
  it at the new place; a running expansion carries on from there. The Pi's
  calibration screen relies on this: it shows the hold and nudges the offset.
  The dim-white `INDICATE_RECORDING` glow is not a position state and only
  moves with the next command that paints the position.
- **`TRACK`** reports every hold's index with its offset applied, so the Pi's
  snake runs where the blocks really are. The Pi asks for the track again
  after changing an offset.

### Track & snake overlay

For the Snake game both strips are chained into one line, the **track**
([include/SnakeTrack.h](include/SnakeTrack.h), pure and host-tested): strip 2
backwards, then strip 1, so with `L1`/`L2` the active profile's strip
lengths, track index `t < L2` is `(STRIP2, L2-1-t)` and `t >= L2` is
`(STRIP1, t-L2)`; the track is `L1+L2` long. A profile without strip 2
(`dev-5hold`) is just strip 1.

`SNAKE` paints a span of it as an **overlay** on top of the positions — the
backend owns the snake, the firmware only paints where it is told. The
backend moves it up to ~40×/s, so a move is cheap: LEDs the snake leaves go
dark, the positions whose block (core, expansion rings, mirror) touches them
are repainted from their state (`repaintPosition()`; `PositionData` keeps
the core color because `SHOWN` may be purple or red after `FAIL`), and
`update()` repaints the snake before every `show()`, so
running animations (success expansion, blink, full-board pulses) never draw
over it. `HIDE_ALL` drops the overlay too.

## 2.7 Build, flash, debug

PlatformIO ([platformio.ini](platformio.ini)); default env
`esp32-s3-devkitc-1`, legacy `esp32dev`.

```bash
pio run                      # build (default env)
pio run -t upload            # flash over USB
pio device monitor           # 115200 baud serial monitor
pio run -e esp32dev          # legacy WROOM board
pio test -e native           # host tests: profiles, INFO, track math, touch transitions
```

`pio` may not be on PATH → use `~/.platformio/penv/bin/pio`.
Manual smoke test in the monitor: `PING`, `INFO`, `SCAN`, `SHOW H05`,
`EXPECT H05`, `RECALIBRATE_ALL`.

---

# 3. Serial protocol (PROTOCOL_VERSION 3) — DO NOT BREAK

## 3.1 Transport & grammar

- 115200 baud, ASCII, line-based, `\n` terminated (`\r` tolerated on RX).
- Max command line: `SERIAL_LINE_MAX_LENGTH` = 64 chars.
- Positions: 3-char tokens `H01`–`H34` (case-insensitive RX, uppercase TX).
- Grammar: `<ACTION> [<args>] [#<id>]`. `#<id>` is a 32-bit correlation id
  chosen by the Pi; the firmware **echoes the same id** on every
  `ACK`/`DONE`/`ERR`/`BUSY`/event answering that command. Commands without
  `#id` are answered without one (`COMMAND_ID_NONE` = 0xFFFFFFFF internally).

## 3.2 Commands (Pi → ESP32)

### LED

| Command | Reply | Behavior |
|---|---|---|
| `SHOW <pos> [#id]` | `ACK` | Hold on in SHOW color (purple) |
| `HIDE <pos> [#id]` | `ACK` | Hold off |
| `HIDE_ALL [#id]` | `ACK` | Whole board off (also clears recording glow, the snake overlay and a running full-board animation, whose `DONE` follows at once; the defeat pulses only since 1.7.1) |
| `FAIL <pos> [#id]` | `ACK` | Hold red |
| `BLINK <pos> [#id]` / `STOP_BLINK <pos> [#id]` | `ACK` | Green blink on/off |
| `HOLD_GAUGE <pos> <0-100> [#id]` | `ACK` | Green block scaled to that share of its full width (hold-time gauge, see 2.6). Absolute; 0 leaves the center LED on. Out of range → `ERR invalid_level`, missing value → `ERR bad_format`. Firmware with `features=holdgauge` only |
| `SHOW_GAUGE <pos> <0-100> [#id]` | `ACK` | Like `HOLD_GAUGE`, in the SHOW color: the next hold as a fuse burning down (see 2.6). Either gauge command on a gauge of the other color recolors the whole block. Same errors as `HOLD_GAUGE`. Firmware with `features=showgauge` only |
| `SHOW_BAR <pos> <0-1000> [#id]` | `ACK` | The next hold as a blue bar that shrinks without steps (see 2.6, Smooth bars): the `SHOW_GAUGE` block per mille, the LED at its end dimmed by how much of it is left. Absolute; 0 leaves the center LED on. Out of range → `ERR invalid_level`, missing value → `ERR bad_format`. Firmware with `features=showbar` only |
| `HOLD_BAR <pos> <0-1000> [#id]` | `ACK` | The same bar in green: the `HOLD_GAUGE` block per mille without steps, how much longer a hold must stay gripped (see 2.6, Smooth bars). Same values and errors as `SHOW_BAR`. Firmware with `features=holdbar` only |
| `LED_OFFSET <pos> <n> [#id]` | `ACK` | Move the hold's block `n` LEDs along the track, `-5..5`, sign optional (`-2`, `3`, `+3`); 0 = the profile's place (per-board correction, see 2.6). RAM only, cleared on boot. Missing or malformed value → `ERR bad_format`, beyond the bound → `ERR invalid_level` (both without id, like every parse error), block center off its strip → `ERR invalid_level #id`. Firmware with `features=ledoffset` only |
| `INDICATE_RECORDING [#id]` | `ACK` | All holds static dim white |
| `SUCCESS <pos> [#id]` | `ACK` → `DONE` | **Async**: green expansion animation |
| `SEQUENCE_COMPLETED [#id]` | `ACK` → `DONE` | **Async**: full-board victory pulses |
| `DEFEAT_ANIMATION [#id]` | `ACK` → `DONE` | **Async**: red full-board pulses |
| `SNAKE <start> <len> [r,g,b] [#id]` | `ACK SNAKE [#id]` | Overlay track span `[start, start+len)` (see 2.6), default red `255,0,0`; clamped to the track, `start` may be negative. Moves the existing overlay. Malformed → `ERR bad_format` |
| `SNAKE_OFF [#id]` | `ACK SNAKE_OFF [#id]` | Remove the overlay, restoring what it covered |

Async commands (`SUCCESS`, `SEQUENCE_COMPLETED`, `DEFEAT_ANIMATION`) get an
immediate `ACK`, run via
`CommandController::tick()`, and emit `DONE` when finished. If the 32-slot
queue is full the firmware answers `BUSY [#id]` and the Pi retries (3×).

### Touch

| Command | Reply | Behavior |
|---|---|---|
| `EXPECT <pos> [#id]` | `ACK`, later `TOUCHED <pos> [#id]` | One-shot press detection. Evaluated each poll; an already-held input must have valid raw contact, be fresh (≤2 s) AND not yet consumed (§2.5). Matched reports retry on outgoing queue pressure |
| `EXPECT_RELEASE <pos> [#id]` | `ACK`, later `TOUCH_RELEASED <pos> [#id]` | One-shot release; an already-released input reports on the next valid poll. Matched reports retry on outgoing queue pressure |
| `EXPECT_ANY_EXCEPT [<pos> ...] [#id]` | `ACK`, later `TOUCHED <pos> [#id]` | First *qualified* new touch on any hold but the listed ones (none listed: any hold); queued (max 8 concurrent) |
| `CLEAN_QUEUE [#id]` | `ACK` | Clears ALL expectations + EXPECT_ANY queue, disables hands-off detection |
| `RECALIBRATE <pos> [#id]` | `ACK`, then `RECALIBRATED <pos> [#id]` | Recalibrate one channel |
| `RECALIBRATE_ALL [#id]` | `ACK`, then `RECALIBRATED ALL [#id]` | Recalibrate all enabled channels |
| `VALUE <pos> [#id]` | `VALUE <pos> <delta> [#id]` | Signed delta register (-128..127) |
| `TOUCH_STATE <pos> [#id]` | `ACK`, then `TOUCH_STATE <pos> active=<0/1> valid=<0/1> raw=<0/1> held=<0/1> used=<0/1> age_ms=<n> release_ms=<n> expect=<0/1> pending=<0/1> [#id]` | Non-mutating polling-core diagnostic; `raw` is cached when `valid=0`; `expect`/`pending` refer to single-hold EXPECT. One outstanding request, newest replaces undelivered request |
| `SENSOR_DIAG <pos> [#id]` | `ACK`, then `SENSOR_DIAG <pos> valid=1 chip=<hex> cs=<1-8> main=<hex> gen=<hex> stat=<hex> noise=<hex> delta=<n> base=<n> cal=<n> thr=<n> sens=<hex> cfg=<hex> cfg2=<hex> en=<hex> mt=<hex> recal=<hex> calact=<hex> [miss=<hex>,...] [#id]` | The CAP1188 registers behind the position, read on the polling core without changing anything (see 2.5). Bit fields are two hex digits without prefix, quantities (`delta` signed, `base`, `cal` 0-1023, `thr`) decimal; chip-wide registers are reported whole, per-channel ones for the position's channel `cs`. A register that does not answer on a second try is left out and listed by its address (two hex digits, read order) in a trailing `miss=<hex>,<hex>...` (`cal` needs both of its registers); a chip that answers none replies `valid=0 chip=<hex> cs=<1-8>` only. `ERR sensor_inactive` instead of the `ACK` when the sensor failed init. One outstanding request, newest replaces an undelivered one. Announced as `features=sensordiag` |
| `SET_SENSITIVITY <pos> <0-7> [#id]` | `ACK` | 0 = most sensitive. ⚠ Global per CAP1188 chip |
| `GET_SENSITIVITY <pos> [#id]` | `SENSITIVITY <pos> <0-7> [#id]` | The level the position's chip runs at, read back from the chip — so also what a neighbour on the same chip last set. No `ACK`, like `VALUE`. `ERR sensor_inactive` when the sensor failed init or does not answer. Announced as `features=sensitivity` |
| `HANDSOFF_DETECTION_ON [#id]` | `ACK` + immediate `HANDS_ON`/`HANDS_OFF` | Enable occupancy events, report current state once |
| `HANDSOFF_DETECTION_OFF [#id]` | `ACK` | Disable occupancy events |

### Utility

| Command | Reply |
|---|---|
| `PING [#id]` | `ACK PING [#id]` |
| `INFO [#id]` | `INFO firmware=1.10.1 protocol=3 board=ESP32_S3_DEVKITC_1 profiles=v1,v2,dev-5hold default=v1 features=snake,holdgauge,ledoffset,sensitivity,sensordiag,showgauge,showbar,holdbar boardVersion=v1 holds=34 [#id]` (also emitted unsolicited at boot: once as a banner without `boardVersion`/`holds`, once resolved before `HARDWARE INITIALISED`) |
| `BOARD_VERSION <slug>` | `ACK BOARD_VERSION <slug> holds=<n>` — **boot only**, see 2.4. Unknown slug → `ERR unknown_board_version <slug> [<available>]`; missing slug → `ERR bad_format` |
| `SCAN [#id]` | `SCANNED [H01,H02,...] [#id]` — comma-separated, no spaces, only inputs whose parent sensor initialized |
| `TRACK [#id]` | `ACK TRACK [#id]`, `TRACK length=<L1+L2> width=<ledPositionWidth>`, one `TRACK_HOLD <pos> <t>` per hold (`<t>,<t_mirror>` for a mirrored hold, primary first; with the hold's `LED_OFFSET` applied), `DONE TRACK [#id]`. Written straight to serial after draining the event queue (too long for one event, too many lines for the queue); touch events may interleave between lines |

## 3.3 Responses & events (ESP32 → Pi)

| Message | Format |
|---|---|
| `ACK` | `ACK <ACTION> [<pos>] [#id]` |
| `DONE` | `DONE <ACTION> [<pos>] [#id]` |
| `ERR` | `ERR <reason> [#id]` — reasons: `unknown_action`, `unknown_position`, `bad_format`, `invalid_level`, `command_failed`, `sensor_inactive` (`VALUE` / `GET_SENSITIVITY` on a sensor that does not answer, `SENSOR_DIAG` on one that failed init), `unknown_board_version` (boot only) |
| `BUSY` | `BUSY [#id]` (queue full — Pi retries) |
| `TOUCHED` / `TOUCH_RELEASED` | `TOUCHED <pos> [#id]` |
| `SCANNED` | `SCANNED [<pos>,...] [#id]` |
| `RECALIBRATED` | `RECALIBRATED <pos>\|ALL [#id]` (Pi treats it as the DONE) |
| `VALUE` | `VALUE <pos> <delta> [#id]` |
| `SENSITIVITY` | `SENSITIVITY <pos> <level> [#id]` — reply to `GET_SENSITIVITY` only |
| `TOUCH_STATE` | `TOUCH_STATE <pos> active=<0/1> valid=<0/1> raw=<0/1> held=<0/1> used=<0/1> age_ms=<n> release_ms=<n> expect=<0/1> pending=<0/1> [#id]` — requested diagnostics only |
| `SENSOR_DIAG` | `SENSOR_DIAG <pos> valid=1 chip=<hex> cs=<1-8> main=<hex> gen=<hex> stat=<hex> noise=<hex> delta=<n> base=<n> cal=<n> thr=<n> sens=<hex> cfg=<hex> cfg2=<hex> en=<hex> mt=<hex> recal=<hex> calact=<hex> [miss=<hex>,...] [#id]` — reply to `SENSOR_DIAG` only, after its `ACK`; keys of registers that did not answer are left out and listed in `miss`; `valid=0 chip=<hex> cs=<1-8>` when the chip answered none |
| `INFO` | `INFO firmware=X protocol=Y board=Z profiles=<csv> default=<slug> features=<csv> [boardVersion=<slug> holds=<n>] [requested=<slug> mismatch=1] [#id]` — `features` lists optional command families (`snake` = TRACK/SNAKE/SNAKE_OFF, since 1.2.0; `holdgauge` = HOLD_GAUGE, since 1.3.0; `ledoffset` = LED_OFFSET, since 1.4.0; `sensitivity` = GET_SENSITIVITY, since 1.5.0; `sensordiag` = SENSOR_DIAG, since 1.6.0; `showgauge` = SHOW_GAUGE, since 1.7.0; `showbar` = SHOW_BAR and `holdbar` = HOLD_BAR, since 1.9.0; test releases 1.8.x announced `fuse` = FUSE, which is gone) |
| `TRACK` / `TRACK_HOLD` | reply lines of `TRACK` only, between its `ACK` and `DONE` |
| `HANDS_ON` / `HANDS_OFF` | occupancy transitions (no position) |
| `SENSORS READY` / `SENSORS FAILED [...]` / `HARDWARE INITIALISED` | startup handshake only |
| `DIAG ...` | boot diagnostics; Pi logs and ignores |

## 3.4 Quirks the Pi compensates for

- **Action-name truncation:** `Event::action` is `char[16]`, so
  `HANDSOFF_DETECTION_ON` echoes as `ACK HANDSOFF_DETECT`. The Pi matches by
  action-name prefix. Don't rely on it — keep new command names ≤ 15 chars.
- **Id-less responses** are matched to the oldest pending command by action.

## 3.5 Sensitivity is per chip, and RAM only

- A CAP1188 has one sensitivity register for all of its channels, so
  `SET_SENSITIVITY` on one hold moves every hold on that chip, and
  `GET_SENSITIVITY` reports the chip's level for whichever of its holds is
  asked. The Pi sets and reads "all holds" by looping over the positions; no
  bulk command exists.
- The firmware stores nothing: every boot puts each chip back on
  `CAP1188_DEFAULT_SENSITIVITY`. The Pi keeps the levels (SQLite, per profile
  and hold) and sends them after every boot, like `LED_OFFSET` - in the order
  they were set, so the hold set last decides its chip again.
- Firmware before 1.5.0 answers `GET_SENSITIVITY` with an id-less
  `ERR unknown_action`; the Pi therefore asks only when `INFO` lists
  `features=sensitivity`.

## 3.6 Compatibility rules

- **Never change existing keywords, grammar, ordering or `#id` semantics.**
- Bump `FIRMWARE_VERSION` (semver) on every released change; bump
  `PROTOCOL_VERSION` only when message syntax/semantics change.
- New functionality = new keywords (additive), never repurposed ones. New
  `INFO` fields are additive too: the Pi ignores keys it does not know, and
  firmware older than 1.1.0 simply omits the profile keys.
- The Pi pins `REQUIRED_FIRMWARE_VERSION` and verifies `INFO` after flashing.
  This is being replaced by a profile-membership check — see
  `docs/Board_Version_Firmware_Profiles.md` in the Sequenzboard repo.

---

# 4. The Pi kiosk app & game logic (the counterpart)

Lives in `RaspberryPI_Kiosk_App/sequenzboard/`. The firmware agent does not
modify it, but must understand it — every firmware behavior exists to serve
this game logic.

## 4.1 Architecture

- **Frontend:** Svelte/TypeScript kiosk SPA (`frontend/`), fullscreen on the
  Pi touchscreen, real-time updates via WebSocket.
- **Backend:** FastAPI (`backend/app/main.py`), SQLite storage. Key services
  (`backend/app/services/`):

| Service | Role |
|---|---|
| `esp32_protocol.py` | Serial layer: port discovery (`/dev/ttyUSB*`, `/dev/ttyACM*`, env `SEQUENZBOARD_PORT`), reader thread, `#id` correlation, ACK/DONE futures. `MockProtocol` simulates the ESP32 for dev. `dsrdtr=False, rtscts=False` — no DTR reset |
| `hardware_bridge.py` | Connection façade; background reconnect loop (5 s) |
| `led_service.py` | Typed wrapper per LED command |
| `touch_service.py` | One-shot EXPECT registration, touch callbacks |
| `sequence_runner.py` | Sequence replay state machine (single/double steps, timeouts) |
| `recording_session.py` | Recording/add phase (EXPECT_ANY_EXCEPT loop, chord grouping) |
| `presence_monitor.py` | HANDS_ON/HANDS_OFF lifecycle → turn defeat |
| `firmware_update_service.py` | Flashes this firmware (§5) |

- **Pi-side protocol timeouts:** ACK 5 s; DONE 10 s; INFO 2 s; boot handshake
  15 s (non-fatal). `BUSY` → up to 3 retries, 0.1 s apart.

## 4.2 Game modes

| Mode | Description |
|---|---|
| **Kofferpacken** ("pack the suitcase", memory game) | 2–4 players, 1–3 lives. Player 1 records 2 moves; each next player replays the full sequence, then adds 2 new moves. Failure (timeout / hands off) costs a life. Last player standing wins |
| **Creative mode** | Solo: record a custom sequence, replay it, outcome screen |
| **Workouts** | Pre-authored multi-sequence training sessions with difficulty, pause and per-step timeout settings, optional video guides |
| **Highscores** | Leaderboard of workout completions |

**Sequence data format:** comma-separated steps; a step is 1 or 2 holds
joined by `+`. Example: `"H01,H02,H03+H04,H05"` = three single steps with one
double (two-hold) step in between.

## 4.3 Turn lifecycle (`sequence_runner.py`) — what the firmware sees

**Single step:**
```
HIDE <trailing holds>      (previous holds go dark, one may stay lit as rest hold)
SHOW H01 #12               (purple = next hold)
EXPECT H01 #13             (arm one-shot sensor)
  ← TOUCHED H01 #13        (player grabs)
SUCCESS H01 #14            (async green pulse; ACK → DONE)
→ next step
```

**Double step (`H03+H04`):** `SHOW`+`EXPECT` for both holds, waits for
**both** `TOUCHED` events in any order (250 ms grouping tolerance), then
`SUCCESS` for both.

**Timeouts (Pi-side):** step timeout 30 s default (workout-configurable
0–300 s); idle timeout ~2 s after first press of a step. On timeout: `FAIL`
on the missed hold(s), `DEFEAT_ANIMATION`, `sequence_aborted` broadcast.

**Minimum hold time (Pi-side, workouts only):** a workout step may require its
hold(s) to stay gripped for a whole number of seconds. The step's holds carry
it in the sequence text (`H05@3`), so only the Pi ever knows about it. After
the touch the Pi plays `SUCCESS`, then ticks `HOLD_BAR <pos> <permille>`
down about every 40 ms (`HOLD_GAUGE <pos> <percent>` every 150 ms on firmware
without `features=holdbar`) while watching `EXPECT_RELEASE`; letting go restarts the time, and the next
hold is only shown once it is served. Steps without a hold time behave exactly
as before — no gauge is sent at all.

**Victory:** all steps done → `SEQUENCE_COMPLETED` (full-board pulses) +
`sequence_complete` broadcast.

**Turn boundaries:** `CLEAN_QUEUE` (drops stale expectations, disables
hands-off detection — the presence monitor re-arms afterwards), `HIDE_ALL`.

## 4.4 Recording / add phase (`recording_session.py`)

1. `INDICATE_RECORDING` → dim-white glow over the whole board (first touch
   clears it with `HIDE_ALL`).
2. Loop: `EXPECT_ANY_EXCEPT <last two holds>` → `TOUCHED <pos>` →
   `SUCCESS <pos>` → re-arm with updated exclusion list.
3. **Chord window 350 ms:** touches close together are grouped into one
   double step; validation rejects 3+ hold chords, consecutive duplicates,
   and occupied-hold reuse (broadcasts `step_rejected`).
4. In Kofferpacken exactly 2 moves are added per turn; persisted only if the
   whole turn succeeds.

The firmware-side EXPECT_ANY qualification (§2.5) exists precisely for this
mode: every hold is armed, so brush-bys during reaching must be filtered.

## 4.5 Presence monitor (`presence_monitor.py`)

- Arms `HANDSOFF_DETECTION_ON` after the **second** `TOUCHED` of a turn.
- On `HANDS_OFF`: starts a ~1.2 s Pi-side grace timer (+ the firmware's
  500 ms release latch ≈ 1.7 s total). If no `HANDS_ON` arrives in time, the
  turn is failed (`turn_failed {reason: "hands_off"}`).
- After `CLEAN_QUEUE` (which disables detection firmware-side) the monitor
  re-asserts `HANDSOFF_DETECTION_ON`.

## 4.6 Frontend ↔ backend events (for context)

- Client → server (WebSocket): `start_game_turn {sequence}`,
  `start_sequence`, `start_recording`/`stop_recording`, `stop_game_turn`.
- Server → clients: `sequence_state`, `sequence_complete`,
  `sequence_aborted`, `step_recorded {holds}`, `step_rejected`,
  `turn_complete`, `turn_failed {reason}`, plus raw `sensor_down`/`sensor_up`.

## 4.7 Admin panel hardware features (all map to firmware commands)

| Admin feature | REST endpoint | Firmware command |
|---|---|---|
| Sensor list | `GET /api/hardware/sensors` | `SCAN` |
| Read sensor delta | `GET /api/hardware/sensor/{pos}/value` | `VALUE <pos>` |
| Diagnose a dead hold | `GET /api/hardware/sensor/{pos}/diagnostics` | `SENSOR_DIAG <pos>` (the Pi turns the registers into findings) |
| Recalibrate one/all | `POST .../recalibrate`, `/api/hardware/calibrate` | `RECALIBRATE`, `RECALIBRATE_ALL` |
| Sensitivity get/set | `GET/POST .../sensor/{pos}/sensitivity`, all holds: `GET/POST /api/hardware/sensitivity` | `GET_SENSITIVITY`, `SET_SENSITIVITY` (all holds = one command per hold) |
| LED tests | `/api/hardware/led/*` | `SHOW`, `HIDE_ALL`, `SUCCESS`, `FAIL`, `BLINK`, `SEQUENCE_COMPLETED`, `DEFEAT_ANIMATION` |
| Connection check | `GET /api/hardware/ping` | `PING` |
| Firmware update | admin UI trigger | esptool flash (§5) |

---

# 5. Firmware update flow (how releases reach the board)

The Pi's `firmware_update_service.py` flashes over USB serial with esptool
(no OTA):

1. Checks the latest GitHub release of `maiksteffan/hardware_abstraction_layer`
   and compares `tag_name` (e.g. `v1.0.4`) with the running version from `INFO`.
2. Downloads the release asset **`firmware-merged.bin`**.
3. Releases the serial port and runs
   `python -m esptool --chip auto --port <port> --baud 460800 write_flash 0x0 firmware-merged.bin`.
4. Reconnects, waits for the handshake, sends `INFO`, and **verifies the
   reported version matches the release tag** — mismatch fails verification.

**Release checklist:** bump `FIRMWARE_VERSION` in Config.h to match the git
tag, build, publish `firmware-merged.bin` (merged bootloader + partitions +
app) as the release asset.

---

# 6. Coding standards (follow strictly)

## 6.1 Memory & language

- **No heap allocation after `setup()`.** No `new`/`malloc` in steady state,
  no `String` — fixed-size `char` buffers with `snprintf` and explicit
  null-termination.
- Board-independent configuration lives in [include/Config.h](include/Config.h)
  as `constexpr` (or `#define` with `#ifndef` guards where build-flag overrides
  are needed); board-specific wiring lives in a `BoardProfile`. Never hard-code
  magic numbers in .cpp files.
- Fixed-size arrays sized by the `MAX_*` ceilings in
  [include/BoardProfile.h](include/BoardProfile.h); guard every index against
  the *active profile* (`if (i >= activeBoardProfile().holdCount) return;`).
- Explicit `uint8_t`/`uint16_t`/`uint32_t`. Positions are input indices
  `0..holdCount-1` internally, `"H01".."H99"` strings on the wire — convert
  only via `CommandController::parsePosition()` / `indexToPosition()`.

## 6.2 Concurrency

- Core 0 = touch polling; Core 1 = serial/LED and the register access of the
  sensor commands. Both use the I²C bus: read registers only through
  `readRegister()` (one transaction) and do not read-modify-write a register
  the other core writes (see 2.2). Outgoing events cross via
  `EventQueue`; expectation requests share `m_expectationMux`. Never hold that
  critical section across I²C or EventQueue calls. Never call `LedController`
  or `Serial` from the touch task.
- Never block: no `delay()` outside `setup()`/startup. Animations advance via
  overflow-safe `millis()` checks (`now - last >= interval`).

## 6.3 Style

- `PascalCase` classes, `camelCase` methods, `m_camelCase` members,
  `UPPER_SNAKE_CASE` constants, `enum class` enums.
- `@file`/`@brief` Doxygen block at the top of every file; *why*-comments for
  non-obvious logic (the debounce/EXPECT_ANY sections show the expected bar).
- One class per .h/.cpp pair; headers in `include/`, sources in `src/`.

## 6.4 Protocol discipline

- Every command answers with exactly one of `ACK`/`ERR`/`BUSY` (+ `DONE` for
  async). No silent failures.
- Echo `#id` faithfully; `COMMAND_ID_NONE` (0xFFFFFFFF) means "no id".
- All output goes through `EventQueue::queueXxx()` — never `Serial.print`
  directly (exception: `StartupController` before tasks exist).

## 6.5 Definition of done for any change

1. `pio run` compiles clean (no new warnings).
2. Protocol-adjacent changes sanity-checked against
   `RaspberryPI_Kiosk_App/sequenzboard/backend/app/services/esp32_protocol.py`
   and `backend/tests/test_esp32_protocol_*.py`.
3. `FIRMWARE_VERSION` bumped.
4. **This file (claude.md) updated** — and README.md if user-facing.
5. `CommandController.h`'s command-list comment kept in sync.

---

# 7. Repository layout

```
hardware_abstraction_layer/
├── platformio.ini            # build envs (esp32-s3-devkitc-1 default, esp32dev legacy)
├── claude.md                 # THIS FILE — update after every change
├── README.md                 # brief project overview
├── include/
│   ├── Config.h              # board-independent config: pins, timing, colors
│   ├── BoardProfile.h        # per-board wiring types, ceilings, profile registry API
│   ├── SnakeTrack.h          # both strips as one track (TRACK/SNAKE), pure, host-tested
│   ├── LedOffset.h           # per-board LED corrections (LED_OFFSET), pure, host-tested
│   ├── BarGauge.h            # bar geometry for SHOW_BAR / HOLD_BAR (how far each LED is lit), pure, host-tested
│   ├── CommandController.h
│   ├── EventQueue.h
│   ├── LedController.h
│   ├── StartupController.h
│   └── TouchController.h
├── src/
│   ├── main.cpp              # setup(), loop(), FreeRTOS task creation
│   ├── BoardProfiles.cpp     # the board profiles this firmware ships
│   ├── CommandController.cpp
│   ├── EventQueue.cpp
│   ├── LedController.cpp
│   ├── StartupController.cpp
│   └── TouchController.cpp
└── RaspberryPI_Kiosk_App/    # checkout of the Pi counterpart (FinnStf/sequenzboard)
    └── sequenzboard/         # read for context — do not modify from here
```

---

# 8. Changelog (append entries here when you change the firmware)

| Version | Change |
|---|---|
| 1.10.1 | `BLINK` clears a gauge or a bar like `SHOW` and `FAIL` do. `blink()` cleared only a success expansion, so on a hold showing `HOLD_GAUGE`, `SHOW_GAUGE`, `SHOW_BAR` or `HOLD_BAR` only the core blinked, the outer LEDs stayed lit, and after `STOP_BLINK` they stood there with the hold already off. `SHOW`, `SUCCESS`, `FAIL` and `BLINK` now ask one `coversRings()` which states reach past the core. The Pi sends no `BLINK` on a gauge today; protocol unchanged |
| 1.10.0 | Removes five commands no Pi version sends any more: `EXPAND_STEP`, `CONTRACT_STEP` (never sent), `CONTRACT` (last sent before the first versioned Pi release), `MENUE_CHANGE` (last sent by Pi software before 1.4.20, in its LED test only) and `EXPECT_ANY` (never sent; `EXPECT_ANY_EXCEPT` with an empty list does the same). They answer `ERR unknown_action` now. Gone with them: `PositionState::CONTRACTING`, the expansion radius of `SHOWN` (only `EXPAND_STEP` set it), the menu-change sweep and `LED_MENU_CHANGE_STEP_MS`. `TouchController::setExpectAny()` stays as the internal any-hold expectation. Every other command is unchanged |
| 1.9.0 | Gauges without steps, under names that say what they are: `SHOW_BAR <pos> <0-1000>` (the blue bar, what 1.8.x called `FUSE`) and new `HOLD_BAR <pos> <0-1000>`, the same bar in green for the hold-time gauge - the `HOLD_GAUGE` block per mille, the LED at its end dimmed. Both go through `LedController::bar()` and `PositionState::BAR`, keeping the bar's color as the core color like `gauge()` does; geometry in `BarGauge.h` (was `FuseGauge.h`). `INFO` announces `features=showbar,holdbar`; `FUSE` and `features=fuse` are gone - they only ever shipped in the test releases 1.8.0/1.8.1 from an unmerged branch, and the Pi falls back to `SHOW_GAUGE` on those. Every other command is unchanged |
| 1.8.1 | `FUSE` draws a plain blue bar: the spark and its flicker are gone, the bar still shrinks without steps (the LED at its end dimmed, its cover squared). On the wall the spark read as a fuse animation where a shrinking bar was wanted. `FUSE` is a static state again - no timer, no frames of its own; `LED_FUSE_FLICKER_*` and `COLOR_FUSE_SPARK_*` are gone. Command, values and `features=fuse` unchanged |
| 1.8.0 | Fuse with a spark: new `FUSE <pos> <0-1000>` draws Fuse's next hold as a burning fuse - the `SHOW_GAUGE` block, but per mille and without steps (the LED at the burning end is partly lit, its cover squared so it fades out evenly), and with a warm amber spark at the burning end that slides inward with it and flickers per LED (`LED_FUSE_FLICKER_MIN`, every `LED_FUSE_FLICKER_MS` without a new `FUSE`). Geometry and mixing in the pure, host-tested `FuseGauge.h`. New `PositionState::FUSE`, cleared and covered like a gauge. `INFO` gains `features=fuse`; the Pi keeps `SHOW_GAUGE` on older firmware. Every existing command is unchanged. Colors and flicker are starting values, not yet seen on a wall |
| 1.7.1 | `HIDE_ALL` ends the defeat pulses, like it already ended the celebration pulses and the menu sweep. `hideAll()` left `m_defeatAnimActive` set, so `DEFEAT_ANIMATION` kept painting the whole board red every step and blanked it at its end - including every hold the Pi lit after its `HIDE_ALL`. Seen in Fuse: "play again" tapped while the wall still pulsed red started the run with both start holds dark, the screen asking to grab them. The Pi sends the result first and the defeat after, and it stops waiting for `DONE` when a new run starts, so any game restarted within the ~2 s of pulses hit it. The defeat's `DONE` now follows the `HIDE_ALL` on the next tick. Protocol unchanged; the Pi also waits for that `DONE` after a `HIDE_ALL`, so it copes with 1.7.0 and older too |
| 1.7.0 | Countdown fuse: new `SHOW_GAUGE <pos> <0-100>` draws the hold-time gauge in the SHOW color, so the Pi can show the next hold of a timed game as a fuse that burns down while the time to grab it runs out - green stays "done". Same geometry, errors and `GAUGE` state as `HOLD_GAUGE`; both go through `LedController::gauge()`, and the gauge keeps its color as the position's core color, which `paintGauge()` (before: always green) and the snake's repaint use. Switching a hold between the two colors repaints the whole block. `INFO` gains `features=showgauge`. Every existing command is unchanged. Not yet checked on a wall |
| 1.6.2 | `SENSOR_DIAG` names a register the chip refuses instead of calling the chip silent. Its sixteen reads were one `&&` chain, so a single refused register made the whole reply `valid=0 chip=.. cs=..`, which the Pi shows as "the chip stopped answering". Seen on the `dev-5hold` wall: H04's chip (0x1F, a CT188-1 clone with the same product id as its neighbours) failed the diagnosis every time while `VALUE` read it fine. Each register is now read on its own and tried twice (`SENSOR_DIAG_READ_ATTEMPTS`); one that still fails leaves its key out and is listed by address in a trailing `miss=`, and `valid=0` is left for a chip that answers none. Additive: a Pi that does not know `miss` ignores it and reads what is there. Which register H04 refuses is not known yet - that is what this release reports |
| 1.6.1 | Two cores on one I²C bus no longer read each other's registers. A register read was a pointer write with a stop, then a read; the Wire lock is held per transaction, so `VALUE`, `GET_SENSITIVITY`, `SET_SENSITIVITY` or `RECALIBRATE` on the command core could repoint a chip between the two halves of a poll read, and the poll between the halves of theirs. The poll then took a delta for the status byte of one sample (enough for a false touch, since a press counts at once) or for `MAIN_CONTROL`, which it wrote back with INT cleared - standby, deep sleep or another gain, holds dead until a recalibration or reboot; `VALUE` could answer with the status byte and `SET_SENSITIVITY` wipe the base shift. `readRegister()` now sends pointer and read as one transaction (repeated start), and INT is cleared by writing `CAP1188_MAIN_CONTROL_ACTIVE` instead of read-modify-write, which also saves one read per touched chip and poll and puts a chip with a changed gain right again. Only reachable while the Pi sends one of those commands, i.e. from the calibration screen and the sensitivity replay after boot, not during a game. Protocol unchanged. Found by reading the code; not observed on a wall, and the repeated-start read is untested on hardware - check `SCAN`, a touch and `SENSOR_DIAG` after flashing |
| 1.6.0 | Diagnosis for a hold that stops registering touches until it is recalibrated: new `SENSOR_DIAG <pos>` replies `ACK`, then one line with the CAP1188 registers behind the position (noise flags, status, delta, base count, 10-bit calibration value, threshold, main control, general status, input enable, configuration 1/2, recalibration configuration, calibration-activate, multiple-touch configuration). Read on the polling core, once per request, without writing anything to the chip; `ERR sensor_inactive` for a sensor that failed init, `valid=0` for a chip that stops answering. The firmware interprets nothing - the Pi names what the values mean. `INFO` gains `features=sensordiag`. Every existing command is unchanged; the cause of the reported dead holds is not fixed by this release, only made visible |
| 1.5.0 | Sensitivity can be read back: new `GET_SENSITIVITY <pos>` answers `SENSITIVITY <pos> <0-7>` with the level the position's CAP1188 runs at (bits 6:4 of its sensitivity register), `ERR sensor_inactive` for a sensor that failed init or does not answer. The Pi already spoke the command; the firmware answered `ERR unknown_action` until now. `INFO` gains `features=sensitivity`. Every existing command is unchanged |
| 1.4.0 | Per-board LED offset: new `LED_OFFSET <pos> <n>` moves a hold's LED block up to 5 LEDs either way along the track, for a wall whose strip or hold sits slightly off the profile's index. The Pi stores the correction and sends it after every boot; the firmware keeps it in RAM (`LedOffsets`, pure and host-tested in `LedOffset.h`) and applies it in the one lookup every paint path uses (`LedController::ledIndex()`), mirror included. A lit position moves at once. `TRACK` reports the moved indices; `INFO` gains `features=ledoffset`. Profiles and every existing command are unchanged, offset 0 is exactly the profile |
| 1.3.19 | Automated release; see Git history and GitHub release notes for changes. |
| 1.3.18 | Automated release; see Git history and GitHub release notes for changes. |
| 1.3.17 | Automated release; see Git history and GitHub release notes for changes. |
| 1.3.0 | Hold-time gauge: new `HOLD_GAUGE <pos> <0-100>` lights a hold's green block from the center outward (core + success rings as one run of LEDs, 7 levels on a 5-LED core), so the Pi can show how much longer a hold must stay gripped during a workout step. Absolute value, no firmware-side timer; new static `PositionState::GAUGE` that SHOW/SUCCESS/FAIL/HIDE/HIDE_ALL clear and the snake repaints over. Geometry in the pure, host-tested `HoldGauge.h`; `INFO` gains `features=holdgauge` |
| 1.2.5 | Address replay lockout paths missed by zero-latency host mocks: periodic I2C failures now pause rather than restart observed release evidence, while valid re-contact still resets it; polling-core touch/release/occupancy delivery uses zero-wait mutex acquisition and retries; skip EXPECT_ANY delta reads while no ANY request is queued. Add non-mutating `TOUCH_STATE <pos>` diagnostic to expose the actual sensor/consumption/expectation gate before recalibration. Add periodic-error, mutex-time, replay-I2C, release-evidence and diagnostic regressions. Preserve 500 ms evidence threshold, single-consumption and existing protocol messages. Physical cause on the reported board remains unverified |
| 1.2.4 | Fix missed single-hold touches at sequence start/mid-sequence: evaluate EXPECT/EXPECT_RELEASE on every sensor tick with synchronized registration instead of a command-side check-then-arm race; do not accept raw-untouched release-latched holds. Retain matched touch/release and qualified EXPECT_ANY reports across event queue rejection, with revision-safe completion and CLEAN_QUEUE cancellation. Preserve single-consumption, 2 s freshness, 500 ms release latch, protocol grammar and ids. Add event-delivery and expectation lifecycle regressions |
| 1.2.3 | Fix missed touches during hold handoffs: qualify fresh grabs across EXPECT_ANY rearm gaps, recover unconsumed candidates after raw dropouts, retain fresh excluded candidates for later expectations, and share `pressConsumed` between EXPECT and EXPECT_ANY instead of a batch-wide used mask. Missing I²C status reads no longer confirm releases. Preserve the working-tree 500 ms release latch. Correct CAP1188 channel ceiling to 8 so v2 H32/CS8 is enabled. Native touch-controller regression tests; protocol grammar and ids unchanged |
| 1.2.0 | Snake support. New `TRACK` (reports the LED track: both strips chained, strip 2 backwards then strip 1, plus every hold's track index), `SNAKE <start> <len> [r,g,b]` (free track span as an overlay on top of the positions) and `SNAKE_OFF`; `HIDE_ALL` also clears the overlay. `INFO` gains `features=snake`. Track math in the pure `SnakeTrack.h`, host-tested |
| 1.1.3 | Default CAP1188 sensitivity changed 3 → 2 (`CAP1188_DEFAULT_SENSITIVITY`, more sensitive) |
| 1.1.2 | LED data pins moved into the board profile (`ledPin1`/`ledPin2`). Two board builds on the same MCU do not share their LED wiring, so the pin could not stay in the per-MCU build flags: `dev-5hold` drives its single strip from GPIO25, and driving the WROOM default 19 left it dark, boot sweep included. That profile's holds now sit on STRIP1 — the strip that exists — with STRIP2 length 0 |
| 1.1.1 | Release builds one merged binary per MCU: `firmware-merged.bin` (ESP32-S3) and `firmware-merged-esp32.bin` (classic ESP32 WROOM), each verified in CI against the `chip_id` in its image header. The `esp32dev` env now overrides the S3 pin defaults (I2C 21/22, LED 18/19) — GPIO 6/7 are SPI-flash pins on the WROOM, so the sensor scan came back empty |
| 1.1.0 | Board profiles: one binary serves several board builds. New `BOARD_VERSION <slug>` boot command, `INFO` gains `profiles=`/`default=`/`boardVersion=`/`holds=`/`requested=`/`mismatch=`, wiring tables moved from `Config.h` + `LedController.cpp` into `PROFILES[]`. `excludeMask` is now a `HoldMask` bitset (a `uint64_t` would have capped the board at 64 holds). Fixes `m_statusMsg` truncating the `SENSORS FAILED [...]` list at 64 bytes |
| 1.0.5 | Startup now emits an unsolicited `INFO` line before `HARDWARE INITIALISED`; SHOW color tuned to dark purple (80,0,205) |
| 1.0.4 | `pressConsumed` single-consumption rule fixes false double touches on re-armed `EXPECT`; SHOW color changed blue → purple |
| 1.0.3 | Prior baseline (S3 board support, EXPECT_ANY qualification, hands-off detection, DIAG boot output) |
