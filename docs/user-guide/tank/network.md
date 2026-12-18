# Network settings

The **Network** page sets the board's hostname and how it gets its IPv4 and IPv6
addresses.

!!! warning "Network changes apply after a restart"
    Saving this page stores the settings but does not change the running network.
    Restart the board from **Reset → Restart Device** to apply them. If you changed
    the address, you will need to browse to the new one afterwards.

## Hostname

The name the board sends with its DHCP requests. The default is `openjbod`. Give each
board its own name if you have more than one, for example `jbod-rack2`. The name can
be up to 31 characters.

## IPv4

**IP Configuration** chooses between two methods.

DHCP
:   The default. The board requests its address, subnet mask, gateway and DNS server
    from the network. The address fields below are ignored.

Static
:   The board uses the values you enter:

    | Field | Example |
    | --- | --- |
    | IP Address | `192.168.1.50` |
    | Subnet Mask | `255.255.255.0` |
    | Gateway | `192.168.1.1` |
    | DNS Server | `192.168.1.1` |

You can fill in the static fields while DHCP is still selected. They are saved and
take effect when you switch to Static.

### Setting a static address

1. Fill in **IP Address**, **Subnet Mask**, **Gateway** and **DNS Server**.
2. Select **Static**.
3. Click **Save Network Settings**.
4. Go to **Reset** and click **Restart Device**.
5. Browse to the new address and sign in again.

If you would rather keep DHCP, a reservation on your DHCP server gives the same
result, a fixed address, without changing anything on the board.

!!! info "If the static settings cannot be applied"
    If Tank cannot apply the static configuration at start-up, for example because an
    address is malformed, it falls back to DHCP and saves that choice, so the board
    stays reachable. If a board you set to Static turns up on a DHCP address, check
    the values you entered.

## IPv6

IPv6 is **disabled by default**. **IPv6 Configuration** offers four modes:

| Mode | Behaviour |
| --- | --- |
| Disabled | No IPv6. |
| SLAAC | The board configures its own address from router advertisements on the network. |
| DHCPv6 | The board requests an address from a DHCPv6 server. |
| Static | The board uses the address you enter. |

For **Static**, fill in:

| Field | Notes |
| --- | --- |
| IPv6 Address | Required. |
| Prefix Length | 1 to 128. The default is 64. |
| IPv6 Gateway | Required. |
| IPv6 DNS | Optional. |

These fields are only used in Static mode. As with IPv4, save and then restart the
board. Once IPv6 is running, the addresses in use are shown under **Network Info** on
the overview page.

IPv6 runs alongside IPv4. Enabling it does not switch IPv4 off.

## Recovering from a bad network configuration

If a change leaves the board unreachable, you have two ways back in without the
network:

- Use the [console](console.md) to inspect the interface with `net iface`.
- [Erase and reflash](../board/reflashing.md#starting-from-scratch) to return to
  DHCP and default settings.

Next: [Power options](power.md).
