# Flashing firmware

A blank board needs Tank written to it over USB once. After that, upgrades can be
done [over the network](../tank/firmware-and-reset.md#upgrading-firmware).

!!! note "Bought your board from OMLogix?"
    Your board already has Tank installed. Skip to
    [First connection](../tank/first-connection.md).

## 1. Download the firmware

Go to the [Tank releases page](https://github.com/OpenJBOD/tank/releases) and open
the release you want. Each release has two files:

| File | Use it for |
| --- | --- |
| `tank-<version>.uf2` | **Flashing over USB.** Contains the bootloader and Tank. This is the one you need now. |
| `tank-<version>.bin` | Upgrading a board that already runs Tank, from the web interface. |

Download the `.uf2` file.

## 2. Put the board in BOOTSEL mode

BOOTSEL mode is the RP2040's built-in USB bootloader. It lives in the chip itself, so
it is always available and cannot be erased.

1. Unplug the board from USB and from the ATX supply.
2. Hold down the `BOOTSEL` button.
3. Plug the USB-C cable into your computer.
4. Release `BOOTSEL`.

A USB drive named **`RPI-RP2`** appears on your computer.

A completely blank board enters BOOTSEL mode by itself when plugged in, because there
is nothing else for it to start. Holding the button does no harm either way.

## 3. Copy the firmware

=== "Drag and drop"

    Copy `tank-<version>.uf2` onto the `RPI-RP2` drive.

    The drive disappears after a few seconds as the board writes the file and
    restarts. Your computer may complain that the drive was removed without being
    ejected. That is expected.

=== "picotool"

    If you have [picotool](https://github.com/raspberrypi/picotool) installed, load
    and start the firmware with:

    ```bash
    picotool load -v -x tank-<version>.uf2
    ```

    `-v` verifies what was written and `-x` restarts the board into it.

## 4. Check that it worked

After flashing, the board restarts into Tank:

- The `RPI-RP2` drive is gone, and a USB serial port named "OpenJBOD Tank Console"
  appears in its place.
- With Ethernet connected, the status LED blinks slowly while the board requests an
  address, then turns solid.

Continue to [First connection](../tank/first-connection.md).

## If something goes wrong

The `RPI-RP2` drive does not appear
:   Try a different USB cable, as many are charge-only. Make sure `BOOTSEL` is held
    *before* power is applied. If the board is also powered from an ATX supply, use
    the [BOOTSEL and RESET method](reflashing.md) instead.

The drive reappears after copying
:   The file was not accepted. Download it again and check that you used the `.uf2`
    file, not the `.bin`.

The status LED never turns solid
:   Tank is running but has no address. Check the Ethernet cable and that a DHCP
    server is on the network.

Next: [Reflashing with BOOTSEL](reflashing.md).
