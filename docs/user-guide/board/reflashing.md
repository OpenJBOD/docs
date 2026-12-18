# Reflashing with BOOTSEL

Once Tank is installed, the normal way to upgrade is
[over the network](../tank/firmware-and-reset.md#upgrading-firmware). Flashing over
USB again is for the cases that method cannot handle:

- the firmware will not start, or you cannot reach the web interface,
- a release changes the **bootloader**, which a network upgrade does not replace,
- you are moving from a Tank version older than 1.0, which used a different flash
  layout,
- you want to run firmware you built and signed yourself.

## Entering BOOTSEL at reset

You do not need to unplug anything. The `RESET` button restarts the microcontroller,
and the `BOOTSEL` button is read at that moment.

1. Connect the board's USB-C port to your computer.
2. Press and **hold** `BOOTSEL`.
3. While holding it, press and release `RESET`.
4. Release `BOOTSEL`.

The **`RPI-RP2`** drive appears on your computer. This works whether the board is
powered from USB, from an ATX supply, or both.

!!! tip
    The order matters: `BOOTSEL` must already be held when `RESET` is released. If
    the board just restarts into Tank, try again and hold `BOOTSEL` a moment longer.

## Flashing

From here the steps are the same as a first flash: copy `tank-<version>.uf2` to the
drive, or use `picotool`. See [Flashing firmware](flashing.md#3-copy-the-firmware).

## What happens to the power supply

Resetting the controller does not touch the power latch, so the state of the ATX
supply is not changed by the reset itself. Even so, treat a reflash as maintenance:
if disks are attached and in use, take the storage offline on the host first.

## What happens to your settings

Settings are stored in their own area of flash, separate from the firmware. Flashing
a `.uf2` replaces the bootloader and firmware and leaves that area alone, so your
network configuration, users and tokens are still there afterwards.

To be safe, take a backup first. Either download one from the
[Reset page](../tank/firmware-and-reset.md#backup-and-restore), or, with the board in
BOOTSEL mode, save the whole flash with picotool:

```bash
picotool save -a backup.bin
```

Keep that file private. It contains your settings, including password hashes and any
custom TLS key.

## Starting from scratch

If you are locked out, for example after forgetting the only password, and the
console cannot help, you can erase the whole flash, settings included, and flash
again. With the board in BOOTSEL mode and picotool 2.0 or newer:

```bash
picotool erase -a
```

Then flash the `.uf2` as normal. Tank starts with default settings and the default
login described in [First connection](../tank/first-connection.md#signing-in).

Next: [First connection](../tank/first-connection.md).
