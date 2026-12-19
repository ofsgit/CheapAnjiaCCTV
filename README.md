# CheapAnjiaCCTV

Practical documentation and tools for exploring the ANJIA IP camera based on the **Fullhan FH8626V100** platform and used with the **CareCam** mobile app.

This README is the project's working technical manual. It should explain how to inspect and use the camera, not serve as a research diary or evidence report.

> **Rootfs download:** The camera's root filesystem will be published as an archive in [GitHub Releases](https://github.com/ofsgit/CheapAnjiaCCTV/releases), not committed to the source repository. The release notes will identify the archive format and contents.

## Camera overview

| Item | Current information |
|---|---|
| Camera family | ANJIA IP camera |
| SoC | Fullhan FH8626V100 |
| Companion app | CareCam |
| Investigated network service | TCP port 1300 |
| Included utility | TCP client that sends a predefined password-reset payload |
| Rootfs | Planned GitHub Release asset |
| Alternative firmware | OpenIPC compatibility investigation |

This project focuses on this specific camera. Do not assume that specifications or instructions for another FH8626V100 board apply. The exact image sensor, RAM, flash layout, wireless chipset, board revision, UART pinout, and UART voltage still need device-specific documentation.

## Repository layout

- README.md — camera documentation and instructions.
- scripts/clear_telnet_password.py — connects to TCP port 1300 and sends the predefined payload described below.
- GitHub Releases — location for the large rootfs archive and related firmware downloads.

## Downloading the rootfs

1. Open the [CheapAnjiaCCTV Releases page](https://github.com/ofsgit/CheapAnjiaCCTV/releases).
2. Open the release containing the camera rootfs.
3. Download the archive asset and keep the original archive unchanged.
4. Extract a working copy for inspection.

For a gzip-compressed tar archive on Linux, the commands will look like this (replace the example filename with the actual release asset):

    mkdir -p ~/CheapAnjiaCCTV/rootfs
    tar -tzf camera-rootfs.tar.gz
    tar -xzf camera-rootfs.tar.gz -C ~/CheapAnjiaCCTV/rootfs

Use the appropriate extraction command if the release uses ZIP, XZ, or another format. The release notes should state the actual format. An extracted rootfs is for inspection; it is not automatically a complete or flashable firmware image.

## TCP port 1300

The included script connects to the camera's TCP port **1300** and sends this fixed payload:

    <SYSTEM>echo "root::18622:0:99999:7:::" > /etc/shadow</SYSTEM>

The script does not ask you to type a command or payload. It only asks for the camera's IP address, then sends its built-in payload and displays any response received.

The script performs these steps:

1. Reads the camera IP address.
2. Connects to that IP on TCP port 1300.
3. Sends the predefined payload.
4. Waits for a response until the connection closes or the timeout expires.
5. Prints the response, if one was received.

A successful socket send only confirms that bytes were sent. It does not prove that the camera accepted or executed the command.

## Using the password-reset script

> **Security warning:** The payload writes a root account entry with an empty password field to /etc/shadow. If the camera's authentication configuration permits passwordless root login, this can enable root access without a password. This is a security-sensitive modification, not a harmless connectivity test.

Only use this script on a camera you own or are authorised to administer, preferably on an isolated test network.

Requirements: Python 3, the camera's IP address, network connectivity to the camera, and the camera's TCP port 1300 service reachable from your computer.

From the repository directory, run:

    python3 scripts/clear_telnet_password.py

Enter the camera's IP address when prompted. For example, 192.168.1.100 is only an example; use the address assigned to your own camera.

The script does not verify the contents of /etc/shadow after sending the request. No response does not necessarily mean the request was not processed. Running the script again repeats the same modification. Do not expose a camera with passwordless root access to the internet or an untrusted network. Restore a strong password or return the camera to a secure state after testing.

## Inspecting the rootfs

After extraction, list the top-level directories:

    find ~/CheapAnjiaCCTV/rootfs -maxdepth 2 -type d -print

Common Linux filesystem locations include:

| Directory | Typical contents |
|---|---|
| bin, sbin | Executable programs and system utilities |
| etc | Configuration files, startup scripts, account settings |
| lib, libexec | Libraries and supporting programs |
| usr | Additional applications, libraries, and resources |
| www | Possible web interface files |
| root | Root user's home directory |

List files and inspect configuration locations:

    find ~/CheapAnjiaCCTV/rootfs -maxdepth 3 -type f -print | less
    find ~/CheapAnjiaCCTV/rootfs/etc -maxdepth 3 -type f -print 2>/dev/null

These commands list files without modifying the extracted rootfs. The actual directory layout depends on the vendor image.

## Hardware and UART

The camera uses the FH8626V100 platform. Board-specific component identification and serial-console instructions should be documented for this exact board.

Before connecting a USB-to-UART adapter:

1. Identify the board's GND, TX, and RX pads.
2. Determine the UART signal voltage.
3. Connect camera TX to adapter RX, camera RX to adapter TX, and GND to GND.
4. Leave adapter VCC disconnected unless the board's power arrangement is understood.
5. Use the baud rate established for this board.

Do not guess the pinout, voltage, or baud rate from another camera. Incorrect connections can damage the board.

## Firmware and OpenIPC

OpenIPC compatibility is an investigation, not an assumption. Sharing an SoC family does not guarantee support for the camera's image sensor, board configuration, flash layout, Wi-Fi hardware, or peripheral connections.

Keep an untouched copy of the original firmware and rootfs before experimenting. Any future flashing instructions must identify the exact target and explain the recovery method before writing to flash.

## Safety

- Keep an untouched copy of the original firmware and rootfs.
- Do not assume an extracted rootfs is a complete flashable firmware image.
- Do not erase or repartition flash during routine inspection.
- Do not overwrite bootloader, calibration, or non-volatile partitions without an explicit, verified recovery plan.
- Do not connect UART VCC until the board's power arrangement is understood.
- Keep password-reset testing isolated and restore secure credentials afterwards.
- Do not publish Wi-Fi passwords, app credentials, tokens, or private network details.

## Project status

The repository currently contains this documentation and the TCP port 1300 password-reset script. The camera rootfs is planned for distribution as a GitHub Release. Further sections can document the board components, UART boot log, firmware layout, filesystem contents, and network protocol as the investigation continues.
