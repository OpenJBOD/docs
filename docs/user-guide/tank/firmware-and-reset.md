# Firmware and reset

Two pages cover maintenance. **Firmware** upgrades Tank over the network. **Reset**
restarts the board, restores factory settings, and backs up or restores your
configuration.

## Upgrading firmware

Once a board is running Tank 1.0 or later, you can upgrade it from the browser. No
USB cable is needed.

### Which file

Each [Tank release](https://github.com/OpenJBOD/tank/releases) has two files:

| File | Use it for |
| --- | --- |
| `tank-<version>.bin` | **Network upgrades from the Firmware page.** |
| `tank-<version>.uf2` | USB flashing in BOOTSEL mode. |

For the Firmware page you want the **`.bin`** file.

### Upgrading

1. Open **Firmware**. The page shows the current **Software Version** and
   **Bootloader Version**.
2. Choose the `.bin` file you downloaded.
3. Click **Upload & Apply** and confirm.
4. Wait. The page shows upload progress, then waits for the board to restart and
   reloads when it is back. This takes up to a minute.

The board restarts as part of the upgrade, so the note about
[On Boot](power.md#on-boot) applies: if On Boot is enabled and the supply was off, it
will turn on.

### How it stays safe

The board has room for two copies of the firmware. An upgrade is written to the spare
slot while the current firmware keeps running, and only then does the board restart
into it.

- **Images are signature-checked.** The bootloader only accepts firmware signed with
  the key it trusts. Boards flashed with official releases accept official releases.
- **A bad upgrade rolls back.** New firmware has to start up and bring the web
  interface online to be kept. If it fails to, the bootloader returns to the previous
  version at the next restart.

Your settings are not touched by an upgrade.

### When you need USB instead

A network upgrade replaces Tank, not the bootloader. Flash the `.uf2` over USB, as
described in [Reflashing with BOOTSEL](../board/reflashing.md), when:

- the release notes say the **bootloader** has changed,
- the board runs a Tank version **older than 1.0**, which cannot upgrade itself to
  the current layout,
- you want to run firmware you built yourself. Your own builds are signed with a
  different key, so the bootloader must be replaced with one that trusts it. See the
  [Tank README](https://github.com/OpenJBOD/tank#readme).

### Upgrading from a script

The same upgrade can be done through the API with an
[API token](users-and-tokens.md#api-tokens):

```bash
curl -H "Authorization: Bearer <token>" -H "Content-Type: application/octet-stream" --data-binary @tank-<version>.bin http://<address>/api/firmware
```

## The Reset page

### Restart Device

Restarts the controller. Nothing is erased.

This is how you apply settings that only take effect at start-up, which are the
[network](network.md) and [console](console.md) settings. Your browser session ends,
so sign in again once the board is back.

### Factory Reset

**Reset Configuration & Reboot** erases every stored setting and restarts with
defaults. That means:

- the network returns to DHCP with the hostname `openjbod`,
- all users are removed and the default `admin` / `openjbod` account returns,
- all API tokens are removed,
- power options, the fan curve, fan characterization results and console settings
  return to their defaults,
- any custom TLS certificate is removed.

The firmware itself is not changed.

!!! warning
    After a factory reset the board may come back on a different address, and it has
    the default password again. Find it as described in
    [First connection](first-connection.md#finding-the-address) and change the
    password straight away.

### Backup and restore

**Download Backup** saves the whole configuration as a file named `settings.dat`.

**Restore & Reboot** uploads a `settings.dat`, replaces the current configuration
with it and restarts the board.

Take a backup:

- once the board is set up the way you want it,
- before a factory reset or a USB reflash,
- to copy one board's configuration onto another.

!!! danger "Treat the backup as a secret"
    `settings.dat` contains everything: network settings, user accounts with their
    password hashes, API token hashes and any custom TLS certificate and private key.
    Store it as carefully as you would the passwords themselves.

!!! note "Cloning a board"
    A restored backup includes the hostname and any static address. After copying a
    configuration to a second board, change those on one of them so the two do not
    collide.

Backups can also be scripted:

```bash
curl -OJ -H "Authorization: Bearer <token>" http://<address>/api/settings/backup
```

## You're done

That is the whole path from a blank board to a managed enclosure. For automation, the
[API reference](../../api/index.md) lists every
endpoint the web interface uses.
