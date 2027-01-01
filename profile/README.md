# Copper and Code

**A modern retrocomputer whose code is open source.** MicroPython and LVGL on low-cost touch-screen
boards, a visual GUI builder with a simulator, and an MCP server for AI agents.

**Start here: <https://copper-and-code.github.io/copper-and-code/>** (English and Italian)

The code of the projects below is open source: MIT, GPL-3.0-or-later or AGPL-3.0. The firmware
images also carry third-party parts under their own terms, and some of them are not open source:
[the list is in the boards' repository](https://github.com/Copper-And-Code/copper-and-code-mcu-boards#license).
The boards are commercial hardware that you buy off the shelf.

## The projects

| Repository | What it is |
|---|---|
| [copper-and-code-studio](https://github.com/Copper-And-Code/copper-and-code-studio) | The visual GUI builder, with simulator and MCP server |
| [copper-and-code-studio-web](https://github.com/Copper-And-Code/copper-and-code-studio-web) | The GUI builder in the browser |
| [copper-and-code-mcu-boards](https://github.com/Copper-And-Code/copper-and-code-mcu-boards) | MicroPython + LVGL firmware for ESP32-S3, ESP32-P4, RP2350 and STM32 boards |
| [copper-and-code-linux-boards](https://github.com/Copper-And-Code/copper-and-code-linux-boards) | The same for Linux boards |
| [copper-and-code-link](https://github.com/Copper-And-Code/copper-and-code-link) | WiFi and Bluetooth for a board that has neither, through a Raspberry Pi Pico W on a UART. Experimental: tried on one STM32H7_CORE V1.3 with one Pico W |
| [copper-and-code-enclosures](https://github.com/Copper-And-Code/copper-and-code-enclosures) | Parametric, 3D-printable cases for the boards |
| [stm32h7-boards-docs](https://github.com/Copper-And-Code/stm32h7-boards-docs) | Photos, schematics and notes on low-cost STM32H743 boards |
| [velxio](https://github.com/Copper-And-Code/velxio) | A fork of [Velxio](https://github.com/davidmonterocrespo24/velxio), not an official build, that runs the board firmware on emulated chips |

The firmware is built on [omnipython-lvgl](https://github.com/PyDevices/omnipython-lvgl) by
PyDevices. Which version of what works with what is in the table of
[the landing page's repository](https://github.com/Copper-And-Code/copper-and-code#what-works-with-what).

## How it is made

One person designs it, reviews it and tries it on real boards; the code is written with AI coding
agents. Who did what, the method, and what the method does not give:
[how it was built](https://github.com/Copper-And-Code/copper-and-code-studio/blob/main/docs/how-it-was-built.md).
What works today, and what has not been tried yet:
[status](https://github.com/Copper-And-Code/copper-and-code-studio/blob/main/docs/status.md), and
the status notes in the README of each repository.

## About

Copper and Code is a personal project by Nunzio Raciti. Its author works at
STMicroelectronics, which makes some of the chips used here; the project is not part of
that work and uses public documentation only. It is not sponsored or endorsed by ST or
by any other manufacturer of the boards and chips named here; their names only identify
the hardware. Opinions are the author's own.

It is not affiliated with or endorsed by MicroPython, LVGL, PyDevices or Velxio, whose
names belong to their owners.

Contact: copper.e.code@gmail.com
