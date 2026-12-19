# ANJIA FH8626V100 Camera Dump

This release contains firmware files from the ANJIA IP camera based on the Fullhan FH8626V100 platform and associated with the CareCam app.

## Files

| File | Size | Description |
|---|---:|---|
| `rootfs.zip` | 5,193,157 bytes | Extracted Linux root filesystem. Use this archive to inspect the camera's filesystem on a computer. |
| `firmware.bin` | 8,388,608 bytes (8 MiB) | Whole-flash binary dump. The release owner describes it as flashable through the camera's internal U-Boot using an SD card. |

## SHA-256 checksums

Verify the files after downloading:

| File | SHA-256 |
|---|---|
| `rootfs.zip` | `0bdcf48842eadc08329291c745d1290328ca2bd1c85ef4b265467b8c7add2825` |
| `firmware.bin` | `6e06cd5374fedac498db9882bcbbe261ab930636e9f2caabf0df187943a830d2` |

On Linux:

```bash
sha256sum rootfs.zip firmware.bin
```

Compare the calculated hashes with the values above.

## Which file do I need?

- Download `rootfs.zip` if you want to browse the Linux filesystem, inspect configuration, or examine the applications and libraries included in the vendor system.
- Download `firmware.bin` if you need the whole-flash dump for firmware analysis or recovery research.

The rootfs archive and whole-flash image are not interchangeable. An extracted root filesystem is not, by itself, a complete firmware image.

## Extracting rootfs.zip

On Linux:

```bash
mkdir -p ~/anjia-camera-rootfs
unzip -l rootfs.zip
unzip rootfs.zip -d ~/anjia-camera-rootfs
```

Then browse the extracted filesystem:

```bash
find ~/anjia-camera-rootfs -maxdepth 2 -type d -print
find ~/anjia-camera-rootfs -maxdepth 3 -type f -print | less
```

## Flashing warning

Although `firmware.bin` is described as usable through the camera's internal U-Boot SD-card update mechanism, **do not treat it as a generic firmware update for other cameras**.

Before attempting to flash:

1. Confirm that the target is the same board and hardware revision.
2. Understand the image layout and the exact update procedure used by the bootloader.
3. Preserve a verified original backup.
4. Confirm that a recovery method is available if the update fails.
5. Do not interrupt power during a firmware write.

Writing an incompatible image can brick the camera or overwrite device-specific data. This release does not imply compatibility with every FH8626V100 camera.

## Project

Repository documentation, scripts, and further camera research:

https://github.com/ofsgit/CheapAnjiaCCTV

