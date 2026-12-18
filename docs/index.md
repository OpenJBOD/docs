# OpenJBOD

OpenJBOD is an open hardware and open source project for building your own JBOD
("just a bunch of disks") storage enclosure. It has two parts:

- The **[OpenJBOD RP2040 board](https://github.com/OpenJBOD/rp2040)**, a controller
  that sits between an ATX power supply and a SAS expander. It switches the power
  supply, drives the chassis fans and measures temperature.
- **[Tank](https://github.com/OpenJBOD/tank)**, the firmware that runs on the board.
  Tank gives you a web interface and an HTTP API for switching the enclosure on and
  off, watching fan speed and temperature, and configuring the board.

## Where to start

<div class="grid cards" markdown>

- **[User Guide](user-guide/index.md)**

    Take a blank board from the bench to a configured, network-managed JBOD
    controller: hardware, power, firmware flashing and every Tank settings page.

- **[API Reference](api/index.md)**

    Every HTTP endpoint Tank offers, for scripting and automation, generated from
    Tank's OpenAPI description.

</div>

More documentation, including development notes, will be added here over time. Until
then, the [Tank README](https://github.com/OpenJBOD/tank#readme) covers building Tank
from source.

## Licences

The board hardware is released under the CERN OHL v2 Permissive licence, and Tank
under the Apache 2.0 licence.
