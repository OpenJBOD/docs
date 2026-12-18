# Powering the board

The controller itself can be powered from two sources: the **USB-C port** or the
**standby rail of an ATX power supply**. Either one is enough to boot Tank. Both can
be connected at once.

The distinction that matters is between the *controller* and the *enclosure*:

| | Powers the controller | Powers fans, expander and disks |
| --- | --- | --- |
| USB-C only | Yes | No |
| ATX supply, switched off | Yes | No |
| ATX supply, switched on | Yes | Yes |

## Powering from USB

Plug a USB-C cable into `J5` from a computer or a USB charger. The controller starts
and, if Tank is installed and Ethernet is connected, comes up on the network.

USB power is all you need to:

- flash firmware,
- sign in and configure Tank,
- use the serial console.

On USB alone the fan headers and the PCIe slot have no power. The web interface will
show no fan speed, and fan characterization cannot run.

## Powering from an ATX supply

1. Plug the supply's 24-pin lead into `J1`.
2. Connect the supply to mains and switch on its rear rocker switch, if it has one.

An ATX supply provides a 5 V standby output whenever it has mains power, even while
it is "off". The controller runs from that, so it boots as soon as the supply is
plugged in, with no USB cable needed. The main outputs stay off until something asks
for them.

### Switching the supply on

Any of these turns the main outputs on, which powers the fans, the expander and
anything else fed by the supply:

- the `POWER` button on the board,
- a chassis power button wired to `J3`,
- the **Power ON** button on the Tank overview page, or the API,
- Tank's [On Boot](../tank/power.md#on-boot) or
  [Follow USB Power](../tank/power.md#follow-usb-power) options,
- the `tank power on` command on the [console](../tank/console.md).

The same controls, apart from On Boot, also switch it off.

!!! warning "Switching off cuts power to the disks"
    Turning the supply off removes power from every disk in the enclosure
    immediately. Export or unmount the storage on the host first.

## Using both together

A common arrangement is to run the board from the ATX supply and also connect its USB
port to the host server. The controller stays up on standby power, and the USB
connection tells it whether the host is on. With
[Follow USB Power](../tank/power.md#follow-usb-power) enabled, the enclosure then
switches on and off with the host.

## First power-up checklist

For a first test on the bench, before you install the board in a chassis:

1. Connect Ethernet to `J6`.
2. Connect USB-C to your computer.
3. If the board is blank, continue to [Flashing firmware](flashing.md).
4. If the board already has Tank, watch the status LED: it blinks slowly while
   waiting for an address and turns solid once the web interface is up. Then go to
   [First connection](../tank/first-connection.md).

Next: [Flashing firmware](flashing.md).
