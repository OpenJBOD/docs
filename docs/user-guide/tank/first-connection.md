# First connection

Tank is the firmware on the board. You manage it from a web browser, and everything
the web interface does is also available through an HTTP API.

## The board gets its address from DHCP

Out of the box, Tank asks your network's DHCP server for an IPv4 address. You do not
need to configure anything first: connect Ethernet, apply power, and wait for the
status LED to go from a slow blink to solid.

Tank identifies itself to the DHCP server with the hostname **`openjbod`**.

### Finding the address

Use whichever of these is easiest:

- **Your router or DHCP server.** Look in its client or lease list for a device named
  `openjbod`. If your network registers DHCP hostnames in DNS, you can simply browse
  to `http://openjbod`.
- **The serial console.** Connect to the USB or UART [console](console.md) and run:

    ```
    net iface
    ```

    The output lists the board's IPv4 address, along with its MAC address.

If the status LED keeps blinking slowly, the board has not been given an address.
Check the cable, the switch port and that DHCP is available on that network.

## Signing in

Browse to the board's address. Tank serves both HTTP and HTTPS:

- `http://<address>/`
- `https://<address>/`

HTTPS uses a self-signed certificate by default, so your browser will warn you the
first time. You can upload your own certificate later from the **HTTP** settings
page.

Sign in with the default account:

| | |
| --- | --- |
| Username | `admin` |
| Password | `openjbod` |

!!! danger "Change the default password now"
    Every freshly flashed board has the same login. Before you do anything else, go
    to **Users** and set a new password for `admin`. See
    [Users and API tokens](users-and-tokens.md#changing-a-password).

## The overview page

After signing in you land on **Overview**, which shows the state of the board at a
glance.

| Panel | What it shows |
| --- | --- |
| Power Supply | Whether the ATX supply is on, with **Power ON** and **Power OFF** buttons. |
| Environment Info | Fan RPM, fan speed as a percentage, and temperature. |
| Board Info | Board revision, serial number, software version and MAC address. |
| Network Info | Hostname, how the address was obtained, IPv4 details and IPv6 addresses. |
| Power Settings | The current On Boot and Follow USB configuration. |
| Debug Info | Uptime, and the **Locator Beacon** switch. |

The **Locator Beacon** makes the status LED blink quickly so you can pick out one
board among several. It switches itself off when the board restarts.

Fan speed reads zero until the ATX supply is on, because the fans have no power
before then.

## The settings menu

The menu on the left lists the settings pages. The rest of this guide goes through
them:

| Page | Covered in |
| --- | --- |
| Network | [Network settings](network.md) |
| Power | [Power options](power.md) |
| HTTP | Ports, HTTP/HTTPS toggles and custom certificates. |
| Environment | [Environment and fans](environment.md) |
| Console | [Console](console.md) |
| Users, API Tokens | [Users and API tokens](users-and-tokens.md) |
| Firmware, Reset | [Firmware and reset](firmware-and-reset.md) |

A browser session lasts 24 hours and ends when the board restarts, so expect to sign
in again after a reboot.

Next: [Network settings](network.md).
