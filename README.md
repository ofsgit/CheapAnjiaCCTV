# CheapAnjiaCCTV

Practical documentation for the ANJIA FH8626V100-based IP camera used with the **CareCam** mobile app.

This project aims to make the camera easier to understand, inspect, maintain, and experiment with. The documentation is written as a hands-on guide: it explains the camera, its hardware and firmware, how to access available interfaces, and how to reproduce useful tests without unnecessarily changing the original device.

## What this project covers

The work is organized around the camera as it is actually encountered:

- **Camera and hardware:** identify the board and document the components fitted to this camera, including the SoC, image sensor, flash, memory, wireless interface, connectors, and debug interface.
- **Boot and system software:** understand the startup process and the Linux-based firmware environment where applicable.
- **Original firmware:** learn how to obtain and inspect the camera's firmware, explore its filesystem, and preserve an untouched copy.
- **Network communication:** identify the services exposed by the camera and document how the CareCam ecosystem communicates with it.
- **TCP port 1300:** investigate the camera's service on this port and, when the request format is understood, provide a small Python client for sending the documented payload and displaying the reply.
- **Alternative firmware:** assess whether projects such as OpenIPC can support this particular board and what hardware or software work would be required.

The camera's firmware dump and observations from this device are the primary sources for hardware and software specifications. Details from other cameras or boards are not assumed to apply just because they use a similarly named SoC.

## Camera overview

The subject of this project is an ANJIA network camera associated with the **FH8626V100** SoC platform and intended for use with the **CareCam** app.

An IP camera captures video and makes it available over a network. Depending on its firmware and configuration, it may also provide functions such as remote viewing, audio, motion alerts, and device management through its companion app. The exact features available on this camera depend on its installed hardware, firmware, and CareCam configuration; this guide does not assume that every feature offered by the app is implemented by this model.

The exact board revision and the complete component list are not yet described here. In particular, the image sensor, flash type and capacity, RAM capacity, wireless chipset, connector pinouts, and UART electrical details should be taken from this camera's firmware dump or direct inspection rather than guessed. Those details will be added to the relevant sections as they are identified.

## Project goals

1. Build a clear description of the camera and its hardware.
2. Explain safe ways to inspect the board and access its serial console.
3. Document the boot process and the original firmware layout.
4. Describe the camera's network services and relevant communication protocols.
5. Provide reproducible scripts for useful, non-destructive tests.
6. Evaluate firmware alternatives without risking the original firmware or device.

## How to use this documentation

Follow the sections in order. Each procedure should state its prerequisites, commands or connections, expected result, and common problems before moving on to more advanced work.

The intended progression is:

1. Camera introduction
2. Hardware overview
3. UART access
4. Boot process
5. Firmware exploration
6. Network services
7. TCP port 1300 API and Python client
8. Firmware alternatives
9. Troubleshooting

Only the introduction is covered in this first stage. The later sections will be added as their procedures and device-specific details are documented.

## Safety and preservation

- Keep an untouched copy of the original firmware dump before attempting firmware changes.
- Do not erase, repartition, or write to flash as part of basic inspection.
- Do not connect an adapter's power output to the camera when checking UART.
- Determine the UART voltage level before connecting a serial adapter; do not assume the signal is 3.3 V.
- Avoid publishing Wi-Fi passwords, account credentials, access tokens, device identifiers, or private network information.
- Prefer read-only inspection until the camera's recovery method and a verified backup are understood.

## Project status

The project is at the camera-introduction stage. Hardware details, firmware structure, UART settings, boot messages, and network protocol behavior will be documented in the corresponding stages rather than filled in with assumptions.

## Contributing

When adding instructions, include enough context for another person to reproduce the procedure. Keep commands specific to this camera, explain what they do, and describe the expected output. If a detail has not yet been established, say that it is not yet documented instead of supplying a guessed value.
