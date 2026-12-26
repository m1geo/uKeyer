# uKeyer

A small CW keyer module, designed to be built into other rigs. It is based on [YACK (Yet Another CW Keyer)](https://yack.sourceforge.net/) by Jan Lategahn, DK3LJ, and runs on an ATtiny45.

Hardware design: George Smart, M1GEO. Revision A-01.

## Features

- Iambic A, Iambic B, Ultimatic and dah-priority keying
- Two stored messages and a beacon mode
- Adjustable speed and sidetone pitch, with a callsign trainer
- Open-drain MOSFET key output (2N7002E)
- On-board 3.3 V regulator
- On-board COMMAND and RESET buttons
- 3.5 mm paddle jack, with paddle lines also on the header

## Connections

### J2: RADIO (1x6, 2.54 mm)

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | +SUPP | Supply input to the regulator |
| 2 | TONOUT | Sidetone from PB1 via 100 Ω / 10 nF RF filter, 3.3 V square wave |
| 3 | KEYOUT | Key output, open drain, pulls to ground |
| 4 | DIT | Dit paddle input (parallel with J1) |
| 5 | DAH | Dah paddle input (parallel with J1) |
| 6 | GND | Ground |

### J1: KEY (3.5 mm TRS)

This can be left off if integrating inside a radio.

| Contact | Signal |
|---------|--------|
| Tip | DIT |
| Ring | DAH |
| Sleeve | GND |

### Interfacing notes

- **Supply:** allow at least 4.5 V for the MCP1799. Its datasheet maximum is 45 V; check the capacitor voltage ratings and allow margin for transients.
- **Key output:** for positive, low-current DC keying lines only. It is not suitable for negative (grid-block) keying, high-voltage cathode keying or switching a supply rail.
- **Sidetone:** R2 and C8 form a low-pass filter at about 160 kHz, so the audio tone is still a 3.3 V square wave. Add attenuation, audio filtering and DC blocking before feeding an audio stage.

## Operation

Defaults are Iambic B, 12 WPM and an 800 Hz sidetone (YACK 0.7; other builds may differ).

- **Change speed:** hold COMMAND and press DIT (slower) or DAH (faster).
- **Command mode:** tap COMMAND. The keyer sends `?`. Tap again to exit. The transmitter is not keyed in command mode, except by functions such as tune and message playback.
- **RESET:** restarts the microcontroller. To restore default settings, use the `R` command.

| Key | Function |
|-----|----------|
| V | Firmware version |
| W | Report speed |
| P | Set sidetone pitch |
| A / B | Iambic A / Iambic B |
| L | Ultimatic |
| D | Dah priority |
| X | Swap paddles |
| S | Sidetone on/off |
| K | Key output on/off |
| I | Invert key output |
| Z | Farnsworth spacing |
| U | Tune (key down for 20 s) |
| 1 / 2 | Record message 1 / 2 |
| E / T | Play message 1 / 2 |
| N | Beacon interval in seconds (sends message 2; 0 stops) |
| C | Callsign trainer |
| R | Restore default settings (messages are kept) |
| 0 | Lock/unlock configuration |

**Caution:** `I` inverts the gate drive, which on this board holds KEYOUT low (transmitter keyed) when idle. Leave it at the default.

## Firmware

This board uses the standard YACK pin mapping:

| ATtiny45 pin | Port | Function |
|--------------|------|----------|
| 1 | PB5 | RESET button |
| 2 | PB3 | DIT |
| 3 | PB4 | DAH |
| 4 | | GND |
| 5 | PB0 | Key output (MOSFET gate) |
| 6 | PB1 | Sidetone |
| 7 | PB2 | COMMAND button |
| 8 | | VCC (3.3 V) |

YACK expects the internal 8 MHz oscillator divided by 8 (1 MHz), which is the ATtiny45 factory fuse setting. Do not disable the RESET pin.

### Programming

Flash `main.hex`, and write `main.eep` to EEPROM:

```
avrdude -c usbasp -p t45 -U flash:w:main.hex:i -U eeprom:w:main.eep:i
```

Change `-c usbasp` to match your programmer.

The board has **no ISP header**. Either program U1 before soldering it (using a TSSOP-8 adapter), or attach temporary wires:

| ISP signal | Where to find it |
|------------|------------------|
| MOSI | U1 pin 5 (R1 / Q1 gate) |
| MISO | U1 pin 6, or J2 pin 2 (through R2) |
| SCK | U1 pin 7 (SW1) |
| RESET | U1 pin 1 (SW2) |
| VCC | 3.3 V (U2 output) |
| GND | J2 pin 6 |

For in-circuit programming, use a 3.3 V programmer and disconnect the radio and paddles: the ISP activity can key the transmitter.

## Bill of materials

| Ref | Qty | Value / part | Package | LCSC |
|-----|-----|--------------|---------|------|
| U1 | 1 | ATtiny45-20X | TSSOP-8 | C619886 |
| U2 | 1 | MCP1799T-330 | SOT-23 | C5127748 |
| Q1 | 1 | 2N7002E | SOT-23 | C8545 |
| R1 | 1 | 100k | 0402 | C25741 |
| R2 | 1 | 100 Ω | 0402 | C25076 |
| C1, C2, C3, C7 | 4 | 1 µF | 0603 | C15849 |
| C4, C5, C6, C8 | 4 | 10 nF | 0402 | C15195 |
| SW1, SW2 | 2 | Push button | JMEconn 2x3x0.65 | C54864131 |
| J1 | 1* | PJ-320B-SMT 3.5 mm jack | SMT | C2884998 |
| J2 | 1 | 1x6 pin header | 2.54 mm | not specified |

H1 is an M3 mounting hole connected to ground.

(*) J1 may be DNF if mounting inside an existing radio.

## Licence

YACK firmware is released under the GNU GPL, version 3 or later.
