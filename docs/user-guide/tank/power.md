# Power options

The **Power** page decides when the ATX supply turns on without someone pressing a
button. There are two automatic modes, **On Boot** and **Follow USB Power**, each
with its own delay, plus a switch to disable the physical power button.

By default both modes are off: the supply stays off until you turn it on from the
button, the web interface or the API.

| Setting | Default | Range |
| --- | --- | --- |
| Ignore Power Switch | Off | |
| On Boot | Off | |
| On Boot Delay | 0 seconds | 0 to 300 |
| Follow USB Power | Off | |
| Follow Delay | 5 seconds | 0 to 300 |

## Choosing a mode

| You want | Use |
| --- | --- |
| The enclosure to come back by itself after a power cut | On Boot |
| The enclosure to switch on and off together with the host server | Follow USB Power |
| Full manual control | Neither |

The web interface treats the two modes as mutually exclusive: ticking one unticks the
other.

## On Boot

With **On Boot** enabled, Tank turns the power supply on each time the *controller*
starts.

The controller starts whenever it gains power, which in an installed system means
whenever mains power reaches the ATX supply. So On Boot gives you the behaviour a
server BIOS calls "restore on AC power loss: always on": after a power cut, the
enclosure comes back up without anyone touching it.

Points to keep in mind:

- It runs **once per controller start**, and it only ever turns the supply **on**.
  It never turns it off.
- It also triggers when the controller restarts for any other reason, such as
  **Restart Device** or a firmware upgrade.
- If you turn the supply off by hand afterwards, it stays off until the next
  controller start.

### On Boot Delay

The number of seconds Tank waits after starting before it turns the supply on.

Use it to stagger start-up. After a power cut, everything in a rack draws its inrush
current at the same moment. Giving each enclosure a different delay, such as 0, 10
and 20 seconds, spreads that load. A delay also gives upstream power time to settle
before the disks spin up.

## Follow USB Power

With **Follow USB Power** enabled, the enclosure mirrors the power state of whatever
the board's USB-C port is plugged into. Connect that port to a USB port on the host
server, and:

- when the host turns on and USB power appears, Tank turns the supply **on**;
- when the host turns off and USB power disappears, Tank turns the supply **off**.

For this to work, the board has to stay running when USB power goes away, so it must
also be powered from the ATX supply's standby rail. That is the normal installed
arrangement described in [Powering the board](../board/power.md#using-both-together).

Tank reacts to *changes* in USB power, not to its level. If USB power is already
present when the controller starts, nothing happens until the next change.

After enabling Follow USB Power for the first time, restart the board from
**Reset → Restart Device** so that USB monitoring is running.

!!! warning "Check that your host really cuts USB power"
    Some servers and motherboards keep their USB ports powered while shut down, for
    charging or wake-on-USB. On those, the enclosure will never see the host turn
    off. Look for a BIOS option that disables USB power in the off state, or use a
    different port.

### Follow Delay

The number of seconds Tank waits after USB power changes before acting. It applies in
both directions.

If USB power changes back during the delay, the pending action is dropped. A delay of
a few seconds therefore stops a brief glitch, or a quick host reboot that momentarily
drops USB power, from cutting power to your disks. Set it to 0 to act immediately.

A longer delay on the way down also gives the host time to finish shutting down
before the disks lose power, though it delays power-on by the same amount.

## Ignore Power Switch

When enabled, Tank ignores the `POWER` button on the board and any button wired to
the `J3` front-panel header. The web interface, API and automatic modes still work.

Use this where a stray press should not be able to take a disk shelf offline, such as
a shared rack or a chassis with an exposed button.

## Saving

Click **Save Power Settings**. The settings are stored immediately. The current
configuration is also summarised under **Power Settings** on the overview page.

Next: [Environment and fans](environment.md).
