# Headers and connectors

This page lists every connector, button and indicator on the board. Reference
designators such as `J4` match the schematic. Where a header has labels printed on
the board, follow those labels when wiring.

## Summary

| Ref | Label | What it is |
| --- | --- | --- |
| `J1` | | 24-pin ATX power connector |
| `J2` | | PCIe x1 slot for the SAS expander (power only) |
| `J3` | `PSW` / `PLED` | Front-panel header: power switch and power LED |
| `J4` | `UART` | Serial console header |
| `J5` | | USB-C port |
| `J6` | | RJ45 Ethernet |
| `J7` | `T2DATA` | External temperature probe header |
| `FAN1`–`FAN5` | | 4-pin fan headers |
| `SW1` | `BOOTSEL` | Bootloader select button |
| `SW2` | `RESET` | Reset button |
| `SW3` | `POWER` | Power button |
| `D1` | | Indicator LEDs |

## Power and expander

### J1: ATX power

A standard 24-pin ATX connector. Plug the main lead from your power supply in here.
The board uses the supply's 5 V standby rail to keep itself running while the supply
is off, and the power-on signal to switch it. See [Powering the board](power.md).

### J2: PCIe x1 slot

Seat your SAS expander here. The slot carries **12 V and 3.3 V power only**. No PCIe
data lanes are connected, so the card must be one that works from slot power alone.
The slot is live only while the ATX supply is switched on.

## Front panel and buttons

### J3: front-panel header

A 2 × 2 header for the chassis front panel.

| Pins | Label | Connects to |
| --- | --- | --- |
| 1 and 2 | `PSW` | The chassis power button (a momentary switch). Polarity does not matter. |
| 3 and 4 | `PLED+` / `PLED-` | The chassis power LED. Pin 3 is positive. |

The power LED is fed from the switched 3.3 V rail, so it lights while the power
supply is on.

### SW3: POWER button

Does the same job as a button on `J3`. Each press toggles the power supply: on if it
was off, off if it was on. You can disable both from Tank with
[Ignore Power Switch](../tank/power.md#ignore-power-switch).

### SW1 and SW2: BOOTSEL and RESET

`RESET` restarts the microcontroller. `BOOTSEL` puts it into USB flashing mode when
held during a reset. Their use is covered in [Flashing firmware](flashing.md) and
[Reflashing with BOOTSEL](reflashing.md).

## Fans and temperature

### FAN1 to FAN5: fan headers

Five standard 4-pin fan headers.

| Pin | Signal |
| --- | --- |
| 1 | Ground |
| 2 | +12 V |
| 3 | Tachometer (`FAN1` only) |
| 4 | PWM |

Two things to know:

- **All five headers share one PWM signal.** Every fan gets the same speed command.
- **Only `FAN1` reports speed.** The tachometer pin is connected on `FAN1` alone, so
  the RPM that Tank shows, and the fan [characterization](../tank/environment.md#fan-characterization),
  describe the fan on `FAN1`. Plug in `FAN1` first, and use identical fans across the
  headers if you can.

The 12 V comes from the ATX supply, so fans only run while the supply is on.

### J7: external temperature probe

A 3-pin header for an optional second DS18B20 temperature sensor, which you can place
wherever the enclosure runs hottest.

| Pin | Signal |
| --- | --- |
| 1 | +3.3 V |
| 2 | Data (`T2DATA`) |
| 3 | Ground |

Tank looks for the probe when it boots. To use it for fan control, select **Header**
as the [primary temperature source](../tank/environment.md#temperature-source).

## Communication

### J6: Ethernet

The network port for the Tank web interface and API. The LEDs on the jack show link
and activity.

### J5: USB-C

The USB port has three uses:

- **Flashing.** In BOOTSEL mode the board appears on your computer as a USB drive.
- **Console.** With Tank running, the board appears as a USB serial port named
  "OpenJBOD Tank Console". See [Console](../tank/console.md).
- **Power sensing.** The board can power itself from USB, and Tank can detect whether
  USB power is present. This is what [Follow USB Power](../tank/power.md#follow-usb-power)
  is built on.

### J4: UART

A 3-pin serial console header at 3.3 V logic levels.

| Pin | Signal |
| --- | --- |
| 1 | Ground |
| 2 | RX (into the board) |
| 3 | TX (out of the board) |

Connect a 3.3 V USB-to-serial adapter with RX and TX crossed over (adapter TX to
board RX), and open it at **115200 baud, 8N1**. Do not connect a 5 V or RS-232 level
adapter.

## Indicators

### D1: indicator LEDs

Tank drives a status LED that tells you where the board is in its start-up:

| Status LED | Meaning |
| --- | --- |
| Off | Tank is starting, or no firmware is running. |
| Slow blink (1 s on, 1 s off) | Waiting for a network address. |
| Solid | The board has an address and the web interface is up. |
| Fast blink (0.5 s on, 0.5 s off) | The locator beacon is switched on in the web interface. |

Next: [Powering the board](power.md).
