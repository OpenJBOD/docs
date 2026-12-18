# Board overview

The OpenJBOD RP2040 board is a small controller for a disk enclosure. A JBOD chassis
has no motherboard, so nothing in it tells the power supply to turn on, runs the fans
or reports how hot it is. This board does those jobs, and puts them on the network.

It connects to three things:

- An **ATX power supply**, through the standard 24-pin connector. The board switches
  the supply on and off in place of a motherboard.
- A **SAS expander card**, through a PCIe x1 slot. The slot provides power only. The
  expander's SAS ports connect to your disks and to the host as usual.
- Your **network**, through an RJ45 Ethernet port, for the Tank web interface and API.

## What is on the board

| Part | Purpose |
| --- | --- |
| Raspberry Pi RP2040 | The microcontroller that runs Tank. |
| 16 MB flash (W25Q128) | Holds the bootloader, two firmware slots and your settings. |
| WIZnet W5500 and RJ45 jack | Wired Ethernet. |
| MAC address EEPROM (24AA025E) | Gives every board its own factory MAC address. |
| EMC2301 fan controller | Drives the PWM signal for the fan headers and reads the tachometer. |
| DS18B20 temperature sensor | Onboard temperature probe that feeds the fan curve. |
| Power latch | Holds the power supply on or off. |
| USB-C port | Firmware flashing, a serial console, and USB power sensing. |

The board measures roughly 73 × 170 mm.

!!! info "The power state is held in hardware"
    The on/off state of the power supply is stored in a latch on the board, not in
    the microcontroller. Tank sets or clears the latch and reads its output back,
    which is how the web interface always shows the real state.

## What Tank lets you do

Once Tank is flashed, you can:

- Switch the power supply on and off from a browser, a script, the board's power
  button or a chassis front-panel button.
- Have the enclosure power on by itself when mains power returns, or follow the power
  state of the host it is attached to.
- See fan speed and temperature, and set a five-point fan curve.
- Manage user accounts and API tokens.
- Upgrade the firmware over the network.

## Compatibility

Power supply
:   Any standards-compliant ATX power supply.

SAS expander
:   Any expander that works with slot power alone, with no PCIe communication. The
    board has been tested with the Adaptec AEC-82885T.

Fans
:   Standard 4-wire PWM fans running from 12 V.

## Design files

The board is open hardware, designed in KiCad. Schematics, the bill of materials and
fabrication files are attached to each
[release in the rp2040 repository](https://github.com/OpenJBOD/rp2040/releases).

Next: [Headers and connectors](headers.md).
