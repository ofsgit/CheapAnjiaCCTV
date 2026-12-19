# CheapAnjiaCCTV

Reverse-engineering research for an ANJIA-marked IP camera reported to use the **FullHisi FH8626V100** SoC and associated with the **Yoosee / CareCam** app ecosystem.

This project is being documented incrementally. Claims are classified by evidence strength; a platform or chip-family match is not proof that every camera variant has the same hardware or firmware.

## Research status

| Topic | Status | Current evidence |
|---|---|---|
| Camera brand / app ecosystem | UNCONFIRMED | Yoosee / CareCam are reported project associations; exact retail model, labels, and app/device identity evidence are not yet recorded |
| Board identification | UNCONFIRMED | ANJIA is the reported board marking; no PCB photographs or revision marking are currently recorded |
| SoC | UNCONFIRMED | FH8626V100 is the reported target; no readable package marking, boot log, or device-side identification output is attached |
| Image sensor | UNKNOWN | Not identified |
| Flash device / capacity | UNKNOWN | Not identified |
| RAM capacity | UNKNOWN | Not measured |
| Wi-Fi chipset | UNKNOWN | Not identified |
| Visible peripherals / GPIO mapping | UNKNOWN | No annotated board photographs or measurements |
| UART pinout / voltage / baud | UNKNOWN | Not measured; do not assume common settings |
| Original firmware identity | UNKNOWN | No verified image, version string, or checksum documented |

See [Stage 1 hardware identification](docs/hardware.md) for the evidence ledger and the next information needed.

## Working method

Each research stage records:
1. The question being investigated.
2. The evidence required.
3. What was directly observed.
4. Confirmed findings, hypotheses, and unknowns.
5. Raw evidence locations and reproducible steps.
6. The next investigation.

### Evidence labels

- **CONFIRMED** — directly verified on this exact device using physical markings, captured output, firmware, logs, or reproducible tests.
- **EXPERIMENTAL** — tested, but not fully understood or reliably reproduced.
- **UNCONFIRMED** — plausible lead that still needs direct verification.
- **UNKNOWN** — not yet investigated or no usable evidence is available.

Do not promote a claim merely because it appears in documentation for another FH8626V100 camera.

## Research roadmap

| Stage | Subject | Status |
|---|---|---|
| 1 | Camera identification | In progress |
| 2 | UART and boot analysis | Not started |
| 3 | Original firmware analysis | Not started |
| 4 | Hardware investigation | Not started |
| 5 | Network investigation | Not started |
| 6 | Python API tools | Not started |
| 7 | Firmware compatibility research | Not started |
| 8 | Project conclusions | Not started |

Only the current stage should be expanded at a time. Later-stage details should not be inferred from incomplete Stage 1 evidence.

## Safety

- Do not erase, repartition, or write flash during identification.
- Do not connect a UART adapter's VCC pin to the camera.
- Measure UART signal levels before connecting an adapter; do not assume 3.3 V.
- Preserve original photographs, logs, and firmware images unchanged.
- Do not publish Wi-Fi credentials, tokens, serial numbers, or private network details.

## Contributions and evidence

When adding a finding, include the exact device identity and evidence source (for example, a clear chip photograph, PCB photo with revision, raw boot log, command output, or firmware hash). Keep raw evidence separate from edited summaries and redact secrets from public copies.
