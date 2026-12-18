# Console

Besides the web interface, Tank has a text console: an interactive shell that also
prints the firmware's log messages. It is reachable two ways, and the **Console**
page lets you switch each one on or off.

| Console | Where | How to connect |
| --- | --- | --- |
| UART | The [`J4` header](../board/headers.md#j4-uart) | A 3.3 V USB-to-serial adapter at 115200 baud, 8N1. |
| USB | The USB-C port | Appears on the connected computer as a serial port named "OpenJBOD Tank Console". |

Both run the same shell and show the same output. Both are **enabled by default**.

## Connecting

Open the serial port with any terminal program. On Linux or macOS, for example:

```bash
screen /dev/ttyACM0 115200
```

The device name varies. The USB console is typically `/dev/ttyACM0` on Linux,
`/dev/cu.usbmodem…` on macOS and a `COM` port on Windows. A UART adapter usually
appears as `/dev/ttyUSB0` on Linux.

Press ++enter++ to get a prompt, and ++tab++ to list or complete commands.

## What you can do from it

Tank's own commands live under `tank`:

| Command | Does |
| --- | --- |
| `tank status` | Summarises version, serial number, board revision, uptime and power state. |
| `tank power on` / `off` / `status` | Switches or reports the ATX supply. |
| `tank temp` | Reads every temperature sensor. |
| `tank tempsrc onboard` / `header` | Sets the primary temperature source. |
| `tank fan` | Shows fan speed, drive and configuration. |
| `tank fan set <0-100>` | Sets the fan drive level. |
| `tank fan cal start` / `abort` / `status` | Runs fan characterization. |
| `tank console uart on` / `off`, `tank console usb on` / `off` | Enables or disables a console. |

`net iface` shows the network interface, including the address the board was given,
which is the quickest way to [find a board](first-connection.md#finding-the-address)
whose address you do not know.

## Should you leave it enabled?

The console can switch the power supply and change settings **without signing in**.
Anyone who can reach the serial port has that control. So the question for each
console is who can reach it.

The USB console deserves particular thought. If the board's USB port is plugged into
the host server, as it is when you use
[Follow USB Power](power.md#follow-usb-power), then every process on that host with
access to serial devices can power your disk shelf off.

!!! tip "Recommendation"
    If you are not using a console for remote control or monitoring, **disable it**.
    Managing the board over the network uses accounts and API tokens, which can be
    given out and revoked individually. The console has no such protection.

    A sensible installed configuration is:

    - **USB console off**, particularly when USB is connected to a host only for
      Follow USB Power. Power sensing keeps working with the console disabled.
    - **UART console on**, if the header is only reachable by opening the chassis,
      so that you keep a way in if the network configuration goes wrong.

Reasons to keep a console enabled: you have a script on the host that drives the
board over USB serial, you want log output for troubleshooting, or you want a
recovery path that does not depend on the network.

## Changing the setting

1. Tick or untick **Enable UART console** and **Enable USB console (CDC-ACM)**.
2. Click **Save Console Settings**.
3. Restart the board from **Reset → Restart Device**.

**Console changes take effect at the next restart**, not when you save.

!!! warning "Think before disabling both"
    The UART console is the main recovery route. Disabling it also silences its log
    output. With both consoles off, the network is the only way to manage the board,
    and the web interface asks you to confirm before it saves that. If you then lose
    network access, recovery means
    [erasing and reflashing](../board/reflashing.md#starting-from-scratch).

Next: [Users and API tokens](users-and-tokens.md).
