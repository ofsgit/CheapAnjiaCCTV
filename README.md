# CheapAnjiaCCTV

> Reproducible research notes for a camera platform reported to use the **FullHisi FH8626V100** SoC and an **ANJIA** board. This repository deliberately separates observed facts from hypotheses. Update this document when evidence changes.

## Evidence labels

- **CONFIRMED** — directly observed on this exact device, or supported by an artifact captured from it.
- **EXPERIMENTAL** — a test or interpretation that has not yet been independently verified.
- **UNKNOWN** — not yet established. Do not infer a value from another camera model or a similarly named product.

Every device-specific claim should include its evidence source (photo, chip marking, command output, UART log, firmware hash, packet capture, or test record).

## Project status

| Area | Current status | Evidence |
|---|---|---|
| Brand / app ecosystem | **EXPERIMENTAL** — project target described as Yoosee / CareCam | User-provided project description; exact retail model not recorded |
| SoC | **EXPERIMENTAL** — FullHisi FH8626V100 | User-provided project description; chip marking / boot log not yet attached |
| Board | **EXPERIMENTAL** — marked ANJIA | User-provided project description; board photo / PCB revision not yet attached |
| Image sensor | **UNKNOWN** | Not identified |
| Flash model / capacity | **UNKNOWN** | Not identified |
| RAM capacity | **UNKNOWN** | Not measured |
| Wi-Fi chipset | **UNKNOWN** | Not identified |
| UART pinout / voltage / baud | **UNKNOWN** | Must be measured; do not assume |
| Original firmware version | **UNKNOWN** | No verified firmware image or version string supplied |
| Linux kernel / bootloader | **UNKNOWN** | No boot log supplied |
| TCP 1300 / ANJIA SYSTEM API | **EXPERIMENTAL** — protocol is a research target | No raw request/response evidence supplied |
| `/ipc/audio` built-in player | **UNKNOWN** — exact interface and invocation not yet established | No binary, help output, strings, or runtime trace supplied |
| Verified original firmware backup | **UNKNOWN / NOT VERIFIED** | No backup artifact or checksum supplied |

**Important:** The SoC and board identifiers above are currently user-reported leads, not independently verified hardware observations. Promote them to CONFIRMED only after recording direct evidence.

## Hardware

| Component | Finding | Status | Evidence / next action |
|---|---|---|---|
| Brand / platform | Yoosee / CareCam | EXPERIMENTAL | Record exact camera model, app listing, labels, and OEM identifiers |
| SoC | FullHisi FH8626V100 | EXPERIMENTAL | Photograph package marking; capture boot log and `/proc/cpuinfo` |
| Board ID | ANJIA | EXPERIMENTAL | Photograph both PCB sides and revision markings |
| Image sensor | Not identified | UNKNOWN | Record sensor package marking; inspect I²C probe / driver logs |
| SPI-NOR / NAND / eMMC | Not identified | UNKNOWN | Record chip markings and `/proc/mtd`, `dmesg`, or sysfs data |
| RAM | Not measured | UNKNOWN | Capture `/proc/meminfo` and boot memory map |
| Wi-Fi | Not identified | UNKNOWN | Capture `ip link`, `iw dev`, driver messages, module list, and chip marking |
| UART | Pinout, voltage, baud unknown | UNKNOWN | Identify GND/VCC/TX/RX with meter and logic analyzer; begin receive-only |
| Other peripherals | Not identified | UNKNOWN | Record markings and trace GPIO / bus activity carefully |

### UART safety

Do not connect a USB-UART adapter's VCC pin to the board. Establish ground and signal voltage first with a meter. Use a 3.3 V TTL adapter only after confirming the board's UART logic level; never connect RS-232 voltage levels directly. Start with receive-only capture. Baud rate is unknown until observed or tested.

## Original firmware

No original firmware image, version, source URL, bootloader dump, partition map, or verified backup has been supplied for this project.

| Item | Status | Value |
|---|---|---|
| Firmware version | UNKNOWN | — |
| Source / acquisition method | UNKNOWN | — |
| Bootloader | UNKNOWN | — |
| Linux kernel | UNKNOWN | — |
| Kernel command line | UNKNOWN | — |
| Partition layout | UNKNOWN | — |
| Filesystems | UNKNOWN | — |
| Firmware backup | NOT VERIFIED | No backup is claimed |
| SHA-256 | UNKNOWN | Calculate after obtaining an image |

When an image is obtained, preserve the untouched original under `firmware/original/` (or an external archival location), make it read-only, and record acquisition date, method, device identity, byte size, and SHA-256. Never overwrite the only original copy.

Useful read-only inventory commands, where supported:

```sh
uname -a
cat /proc/version
cat /proc/cmdline
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/mtd
mount
df -h
cat /proc/filesystems
dmesg
```

Do not assume every command or procfs node exists on the target.

## Boot logs and system analysis

Preserve raw UART output without editing it:

```text
logs/
└── boot.log
```

Record the capture setup alongside the log (adapter model, measured signal voltage, baud, data bits, parity, stop bits, flow control, timestamp, and whether the log begins at power-on).

| Observation | Status | Evidence |
|---|---|---|
| Bootloader name / version | UNKNOWN | No UART log |
| Kernel version | UNKNOWN | No UART log |
| Kernel command line | UNKNOWN | No UART log |
| Detected sensor | UNKNOWN | No driver log |
| Flash / partition discovery | UNKNOWN | No kernel log |
| Wi-Fi driver initialization | UNKNOWN | No kernel log |
| Network services | UNKNOWN | No socket inventory |
| Errors / warnings | UNKNOWN | No raw log |

Suggested host-side capture (adapt device path and baud only after measuring):

```sh
# Example only; baud is intentionally not specified here.
# Use a terminal program configured with the verified serial settings.
```

## Network protocol research

### Service inventory

| Port / service | Transport | Finding | Status | Evidence |
|---|---|---|---|---|
| TCP 1300 | TCP | ANJIA SYSTEM API is a research target; service behavior not yet documented | EXPERIMENTAL | No packet capture or raw transcript supplied |
| Other ports | Unknown | Not inventoried | UNKNOWN | Capture a baseline socket / port scan on an isolated lab network |

Only test devices you own or are authorized to examine. Prefer passive capture and read-only requests first.

### ANJIA SYSTEM API — TCP 1300

No payload format, framing, encoding, command set, timeout, or connection lifecycle is confirmed yet. Do not publish guessed payloads as working commands.

For each test, append a record using this template:

| Field | Value |
|---|---|
| Test ID / date | |
| Camera model / firmware | |
| Destination IP:port | |
| Transport | TCP |
| Exact payload (hex and escaped text) | |
| Payload length | |
| Expected behavior | |
| Actual raw response (hex and escaped text) | |
| Connection result / timeout | |
| Side effect observed | |
| Execution confirmed? | YES / NO / UNKNOWN |
| Evidence file | |
| Notes | |

Keep raw byte streams in separate files under `logs/` or `docs/evidence/`. Redact credentials, tokens, serial numbers, and public IP addresses before sharing.

### `/ipc/audio` built-in audio player

**Status: UNKNOWN.** The project target is the camera firmware's built-in audio player associated with `/ipc/audio`; no executable type, API signature, command syntax, accepted audio format, or playback result has yet been evidenced.

Do not conflate this with microphone capture or RTSP two-way intercom. Establish what `/ipc/audio` is before invoking it:

```sh
ls -la /ipc
ls -la /ipc/audio
file /ipc/audio
```

If it is a directory, inspect its contents. If it is an executable, collect non-destructive metadata and help output if supported. Preserve exact stdout, stderr, exit status, and a hash of any copied binary. Do not run unknown commands with destructive arguments.

Record playback experiments with: file path, codec/container, sample rate, channels, bit depth, duration, exact invocation or IPC request, return code, speaker behavior, and logs. A successful return code alone does not prove audible playback.

## API testing tool

The planned utility is `tools/anjia_api_tester.py`. **It has not yet been implemented or tested.** Do not treat this placeholder as a working tool.

Planned requirements:

- Python 3; standard library `socket` is sufficient unless later evidence requires a dependency.
- Prompt for camera IP and TCP port (default candidate 1300, clearly labeled unverified).
- Allow a user-configurable predefined payload, with explicit text/hex mode.
- Set a finite connection and read timeout.
- Capture and display sent bytes, received bytes in hex, printable escaped text, elapsed time, and connection errors.
- Never silently append terminators or alter payload bytes.
- Include a dry-run / payload preview before sending.
- Do not send a payload automatically on startup.

Until implemented, there is no valid run command or example terminal output to document.

## Firmware modification experiments

No successful firmware modification or flash operation is currently documented.

| Experiment | Status | Result / evidence |
|---|---|---|
| OpenIPC compatibility | UNKNOWN | No confirmed target build or boot test |
| Sensor driver compatibility | UNKNOWN | Sensor not identified |
| GPIO / peripheral mapping | UNKNOWN | No measurements recorded |
| Firmware extraction | UNKNOWN | No verified image supplied |
| Firmware modification | UNKNOWN | No modified image supplied |
| Flashing attempt | UNKNOWN | No attempt reported |
| Recovery test | UNKNOWN | No recovery path validated |

A chipset family match is not proof of OpenIPC support. Confirm sensor support, board-specific pinmux, flash layout, Wi-Fi, audio, and bootloader behavior before considering an image bootable.

## Safety and recovery

- **Backup status:** No verified original firmware backup is currently documented.
- **UART recovery:** UNKNOWN; no pinout, bootloader prompt, or recovery transcript supplied.
- **Flashing requirements:** UNKNOWN; do not flash until the exact flash type, layout, image format, offsets, and recovery path are verified.
- **Dangerous operations:** Raw flash writes, erase commands, bootloader environment changes, partition-table changes, and unverified firmware upgrades can permanently brick the device.
- **Recovery limitations:** A UART console does not guarantee recovery if the bootloader is damaged or flash access is unavailable.

**No destructive flash command should be attempted until a verified full backup exists, its checksum is recorded, and a tested recovery method is available.**

## Project timeline

| Date | Experiment / change | Result | Next step |
|---|---|---|---|
| 2026-12-19 | Initial project documentation scaffold created from user-provided project brief | SoC FH8626V100 and ANJIA board recorded as EXPERIMENTAL leads; remaining device-specific details left UNKNOWN | Collect board photos, UART boot log, and read-only system inventory |

Add new entries in chronological order. Include failed experiments and link to raw evidence.

## Repository layout

```text
camera-research/
├── README.md
├── docs/
│   ├── hardware.md
│   ├── firmware.md
│   ├── boot-logs.md
│   ├── network-protocol.md
│   ├── recovery.md
│   └── experiments.md
├── tools/
│   └── anjia_api_tester.py
├── logs/
│   └── boot.log
├── firmware/
│   └── README.md
└── LICENSE
```

Detailed topic files and the API tester are placeholders until evidence or implementation is added. See the companion files for structured templates.

## Credits and references

No external technical reference has yet been independently verified for this exact board revision. Add references with title, author/project, URL, access date, and a note describing which claim they support. Clearly distinguish generic chipset documentation from evidence about this particular camera.
