# User Guide

This guide takes you from a bare OpenJBOD RP2040 board to a working, network-managed
JBOD controller. It is written in the order you would do things on the bench, and it
assumes the board is **blank** and has never had firmware on it.

!!! note "Bought your board from OMLogix?"
    Boards purchased from OMLogix ship with Tank already installed. You can skip
    [Flashing firmware](board/flashing.md) and go from
    [Powering the board](board/power.md) straight to
    [First connection](tank/first-connection.md). The flashing pages are still worth
    knowing about for later recovery.

## Part 1: The board

1. [Board overview](board/overview.md): what the board is and what is on it.
2. [Headers and connectors](board/headers.md): every connector, button and LED.
3. [Powering the board](board/power.md): running from USB and from an ATX supply.
4. [Flashing firmware](board/flashing.md): putting Tank on a blank board.
5. [Reflashing with BOOTSEL](board/reflashing.md): getting back into the bootloader
   on a board that already has firmware.

## Part 2: Tank

1. [First connection](tank/first-connection.md): finding the board on your network
   and signing in.
2. [Network settings](tank/network.md): hostname, static IPv4 and IPv6.
3. [Power options](tank/power.md): On Boot, Follow USB and their delays.
4. [Environment and fans](tank/environment.md): temperature sources, the fan curve
   and fan characterization.
5. [Console](tank/console.md): the UART and USB serial consoles.
6. [Users and API tokens](tank/users-and-tokens.md): accounts for people, tokens for
   scripts.
7. [Firmware and reset](tank/firmware-and-reset.md): upgrading over the network,
   backups and factory reset.

## What you need

- An OpenJBOD RP2040 board.
- A USB-C cable and a computer, for flashing.
- An Ethernet cable and a network with a DHCP server.
- An ATX power supply, for anything beyond flashing and configuration.

This guide describes board revision 5 and Tank 1.0. Earlier revisions and firmware
versions differ in places.
