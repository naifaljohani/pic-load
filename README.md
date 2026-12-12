# PIC Load

> [!WARNING]
> **All the designs are preliminary and not compliance certified. You have been warned.**

<p align="center">
  <img src="docs/job1.gif" alt="PIC Load PCB 3D view" width="400">
</p>

<p align="center">
  <img src="docs/board_angle.jpg" alt="PIC Load assembled board" width="49%">
  <img src="docs/board_top.jpg" alt="PIC Load assembled board, top view" width="49%">
</p>

## The story

I started this project in 2022, after the pandemic, when component supply
chains were still struggling. So I designed it around the parts I already had in
my lab and did as much as I could with the PIC16F1 series and its analog
features, just to keep the project moving.

I had no voltage reference at the time, so I designed the circuit for one and
left it unpopulated, so I could buy and solder the part later, once components
were available again.

This is the result. Next, I am planning to improve its accuracy and stability
by soldering in the voltage reference and possibly adding a 16-bit ADC.

## Firmware

See [Firmware/README.md](Firmware/README.md) for the current state and the pins in use.

## License

This repo uses two licenses:

| Part | License |
|------|---------|
| Firmware (`Firmware/`) | [MIT License](LICENSE) |
| Hardware design files (`Hardware/`: Altium schematics, PCB layouts, 3D models, block diagram) | [CERN Open Hardware Licence v2 – Permissive (CERN-OHL-P-2.0)](Hardware/LICENSE) |

Copyright (c) 2026 naifaljohani

## Use of AI

AI assistants were used during development, mainly to help write and
restructure firmware code and documentation. The hardware design (schematics,
PCB layout) was not AI-assisted.

All AI-assisted work was reviewed, built and tested on the real hardware.
