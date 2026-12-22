<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/board_front.png">
    <img src="assets/logo-light.png" alt="Eyeris" width="300">
  </picture>
</p>

<p align="center"><em>"And I said, let there be sight."</em></p>

<p align="center">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314CB0?style=for-the-badge&logo=kicad&logoColor=white">
  <img alt="STM32F103" src="https://img.shields.io/badge/STM32-F103C8T6-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white">
  <img alt="2 layers" src="https://img.shields.io/badge/PCB-2%20layer-2E7D32?style=for-the-badge">
  <img alt="5V only" src="https://img.shields.io/badge/POWER-5V%20ONLY-C62828?style=for-the-badge">
  <img alt="status: untested" src="https://img.shields.io/badge/STATUS-untested%20(boards%20ordered)-F9A825?style=for-the-badge">
</p>

<p align="center">
  A 2-layer PCB meant to be the <b>ocular board</b> for my robot.<br>
</p>

---

## What this is

Eyeris is the ocular board for my robot. I designed it in KiCad 10. The boards and all the components used in it have been sourced from robu.in.

I have not tested it yet, because I haven't gotten my hands on it yet. Updates will be added once I finish testing all the features that are currently on this board.

## Current features

- 16 MHz crystal, external HSE clock, for ease of use.
- 6 servo headers, serving the following configurations:

  | Header | Function |
  |---|---|
  | J2 | Eyes_vertical |
  | J3 | Eyes_horizontal |
  | J4 | Eyelid_Right_Down |
  | J5 | Eyelid_Right_Up |
  | J6 | Eyelid_Left_Down |
  | J7 | Eyelid_Left_Up |

- Can only take 5 V power input, which gets regulated to 3.3 V for the STM chip.
- Added headers for USART, I2C and SWD.
- Added a push button to reset, a BOOT0 slide switch, and a power LED.
- The size of the board is 51.5 mm x 42.5 mm, and it has 3 M3 mounting holes.
- Added some jumper 0402 pads, to cut off 3.3 V during communication for I2C, USART and SWD.

> [!WARNING]
> This board takes **5 V only**. There is no reverse polarity protection yet, so check J10 before you power it: pin 1 is GND, pin 2 is +5 V.

<details>
<summary><b>Pinout</b> (click to expand)</summary>

<br>

**Servo headers** (pin 1 GND, pin 2 5 V, pin 3 signal)

| Header | Function | MCU pin |
|---|---|---|
| J2 | Eyes_vertical | PB1 |
| J3 | Eyes_horizontal | PB0 |
| J4 | Eyelid_Right_Down | PA7 |
| J5 | Eyelid_Right_Up | PA6 |
| J6 | Eyelid_Left_Down | PA2 |
| J7 | Eyelid_Left_Up | PA1 |

**Communication headers** (pin 1 is GND on all of them)

| Pin | J1: SWD | J9: USART1 | J8: I2C1 |
|---|---|---|---|
| 1 | GND | GND | GND |
| 2 | SWDIO | RX (PA10) | SCL (PB6) |
| 3 | SWCLK | TX (PA9) | SDA (PB7) |
| 4 | 3V3 (R6) | 3V3 (R7) | 3V3 (R8) |

The 3V3 pin on each header goes through a 0 ohm 0402 pad (R6, R7, R8). Leave them unfitted when linking to a board that has its own regulator, and fit one only when you want that header to supply 3.3 V.

</details>

## Features to improve

- [ ] I will add reverse polarity and over-current protection.
- [ ] I will also add another switch for BOOT1, to allow flashing through other means. I have a feeling I'll be connecting multiple boards to a central unit, and I will flash everything from that.

## Notes

- I'll use **ERGON**, my own driver library, to program this board. I'll also include the code and the binaries used here.
- I'll include the CAD model later, once all testing is over.
- BOM to be added.

## Roadmap

- [x] Schematic and PCB designed in KiCad 10
- [x] Boards and components ordered
- [ ] Bring-up and testing of every feature on the board
- [ ] Firmware with ERGON, plus binaries
- [ ] CAD model
- [ ] BOM
- [ ] Rev 2

---

<p align="center">
  Designed by <b>Gengai</b> · <a href="https://github.com/KiranEaswar">@KiranEaswar</a>
</p>
