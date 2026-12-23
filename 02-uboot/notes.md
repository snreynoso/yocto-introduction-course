
## Answers
**Target:** I used the QEMU `virt` machine (64-bit ARM) instead of a physical Raspberry Pi 4, so the firmware files, `config.txt` and SD card were not needed.

**1.1 Full vs shallow clone:** A full clone has the whole history, which is useful for development or `git bisect`. A shallow clone is faster and smaller, and it is enough to build one version. I used a fixed release because `master` changes all the time.

**1.3 Toolchain:** My target is 64-bit, so I need the ARM64 cross toolchain (`aarch64-linux-gnu-`).

**1.6 DTB name:** The pattern is `<SoC>-rpi-<number>-<letter>.dtb`. For a Raspberry Pi 2 Model B it is `bcm2836-rpi-2-b.dtb`.

**2.2 Firmware:** The Rpi 4 needs `start4.elf` and `fixup4.dat`, but not `bootcode.bin`, because its first bootloader stage is in an EEPROM on the board. The `start*.elf` name changes because the Rpi 4 has a different chip and needs its own firmware.
