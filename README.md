# CheapAnjiaCCTV

Practical documentation and tools for the **ANJIA FH8626V100 IP camera** associated with the CareCam app.

This repository is a hands-on guide to the camera's hardware, original firmware, Linux root filesystem, boot process, and network interfaces. It also contains small utilities for interacting with the camera.

## Camera at a glance

| Item | Information |
|---|---|
| Camera family | ANJIA IP camera |
| SoC | Fullhan FH8626V100 |
| Companion application | CareCam |
| Investigated service | TCP port 1300 |
| Included utility | `scripts/clear_telnet_password.py` |
| Firmware release | [Camera Dump](https://github.com/ofsgit/CheapAnjiaCCTV/releases/tag/camera_dump) |

This documentation is specific to the camera being investigated. Do not assume that another board using the FH8626V100 has the same sensor, memory, flash layout, pinout, or peripheral configuration.

## Download the camera dump

The [Camera Dump release](https://github.com/ofsgit/CheapAnjiaCCTV/releases/tag/camera_dump) contains two separate files. They are different kinds of dump and should not be confused.

| Release asset | Size | Purpose |
|---|---:|---|
| `rootfs.zip` | 5,193,157 bytes | Extracted Linux root filesystem for browsing and analysis |
| `firmware.bin` | 8,388,608 bytes (8 MiB) | Whole-flash binary dump; release notes describe it as flashable through the camera's internal U-Boot using an SD card |

**Download:** [Camera Dump — GitHub Release](https://github.com/ofsgit/CheapAnjiaCCTV/releases/tag/camera_dump)

### Which file should I use?

- Choose **`rootfs.zip`** to inspect the Linux filesystem, applications, configuration files, libraries, and startup scripts on your computer.
- Keep **`firmware.bin`** as the complete flash backup for firmware research and recovery planning. It is not the same thing as the extracted rootfs.

The existence of a firmware image does not mean it is safe to flash onto another camera. Confirm the exact board, flash layout, image compatibility, and recovery method before attempting any write operation. A failed flash can permanently disable the camera.

### Verify the downloads

The release currently publishes these SHA-256 digests:

| File | SHA-256 |
|---|---|
| `rootfs.zip` | `0bdcf48842eadc08329291c745d1290328ca2bd1c85ef4b265467b8c7add2825` |
| `firmware.bin` | `6e06cd5374fedac498db9882bcbbe261ab930636e9f2caabf0df187943a830d2` |

On Linux, verify a downloaded file with:

```bash
sha256sum rootfs.zip firmware.bin
```

Compare the output with the values above before using either file. Keep an untouched copy of both downloads.

## Extract and inspect the rootfs

Download `rootfs.zip` from the [Camera Dump release](https://github.com/ofsgit/CheapAnjiaCCTV/releases/tag/camera_dump), then extract it into a separate working directory.

On Linux:

```bash
mkdir -p ~/CheapAnjiaCCTV/rootfs
unzip -l rootfs.zip
unzip rootfs.zip -d ~/CheapAnjiaCCTV/rootfs
```

List the top-level directories:

```bash
find ~/CheapAnjiaCCTV/rootfs -maxdepth 2 -type d -print
```

Browse the files:

```bash
find ~/CheapAnjiaCCTV/rootfs -maxdepth 3 -type f -print | less
```

Some useful locations in a typical Linux root filesystem are:

| Directory | What to look for |
|---|---|
| `/bin`, `/sbin` | System commands and executable programs |
| `/etc` | Configuration, startup scripts, account settings |
| `/lib` | Shared libraries and kernel-related modules |
| `/usr` | Applications, libraries, and supporting files |
| `/www` | Web interface files, if included |
| `/root` | Root user's home directory, if included |

The exact layout is determined by the contents of this camera's archive. These commands only inspect the extracted files; they do not write anything to the camera.

## TCP port 1300 utility

The repository includes:

`scripts/clear_telnet_password.py`

The script asks for the camera's IP address, connects to TCP port **1300**, sends its predefined payload, and displays any response. You do not enter the payload manually.

Run it from the repository directory:

```bash
python3 scripts/clear_telnet_password.py
```

Enter the IP address of the camera when prompted. Python 3 is required, and your computer must be able to reach the camera on TCP port 1300.

### Important security warning

The current payload writes this root account entry to `/etc/shadow`:

```text
root::18622:0:99999:7:::
```

The empty password field may allow passwordless root authentication if the camera's login configuration accepts it. This is a sensitive modification, not a read-only test. Only run the script on a camera you own or are authorised to administer, preferably on an isolated network. Do not expose a camera with passwordless root access to the internet or an untrusted network.

A successful TCP send only confirms that the bytes were sent to the socket; it does not prove that the camera executed the command. The script does not independently verify the resulting account configuration.

## Hardware and UART

The camera is based on the Fullhan FH8626V100 platform. Board-specific details such as the exact image sensor, RAM, flash device, Wi-Fi hardware, board revision, and connector pinout should be documented for this camera rather than inferred from other FH8626V100 products.

Before connecting a USB-to-UART adapter:

1. Identify the board's GND, TX, and RX pads.
2. Determine the UART signal voltage before connecting the adapter.
3. Connect camera TX to adapter RX, camera RX to adapter TX, and GND to GND.
4. Leave adapter VCC disconnected unless the board's power arrangement is explicitly understood.
5. Use the serial settings established for this board.

Do not guess UART voltage, pinout, or baud rate. Incorrect electrical connections can damage the camera.

## Firmware and OpenIPC

OpenIPC compatibility is a separate investigation. A shared SoC family does not guarantee that a firmware build supports this camera's sensor, board configuration, flash layout, Wi-Fi device, or other peripherals.

Use the released rootfs and whole-flash dump for analysis. Preserve the original files and do not overwrite bootloader, calibration, or non-volatile partitions without a verified backup and a device-specific recovery plan.

## Safety and preservation

- Keep untouched copies of `rootfs.zip` and `firmware.bin`.
- Verify the SHA-256 hashes after downloading.
- Treat the extracted rootfs as analysis material, not as a complete flashable image.
- Do not erase or repartition flash during routine inspection.
- Do not flash `firmware.bin` unless the target hardware and recovery procedure are understood.
- Do not connect UART VCC until the board's power requirements are known.
- Do not publish Wi-Fi passwords, app credentials, access tokens, or private network details.
- Restore secure credentials after any password-reset experiment.

## Repository contents

```text
CheapAnjiaCCTV/
├── README.md
└── scripts/
    └── clear_telnet_password.py
```

Large firmware files are distributed through GitHub Releases rather than stored in the Git source tree.

## Project direction

The project documents this camera from the practical starting point of its original firmware and hardware. Future documentation can expand on:

- Board component identification and pin descriptions.
- UART access and interpretation of the boot log.
- Root filesystem contents and vendor startup services.
- Network services and the camera's application protocol.
- OpenIPC support and the work required for a compatible build.
