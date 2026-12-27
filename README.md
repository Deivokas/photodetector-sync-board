# Photodetector & Sync Board

A small analog front-end that turns laser pulses into a clean timing edge and an energy reading.
Designed in KiCad 9 as a companion to my
[STM32 laser timing simulator](https://github.com/Deivokas/stm32-laser-timing-simulator).

![3D view](docs/pcb_3d.png)

[Schematic (PDF)](docs/pd_sync.pdf)

## Signal chain

| Block | Parts | Function |
|---|---|---|
| Power | J1, FB1, C1, C2 | +5V → ferrite + 10 µF/100 nF filter → quiet +5VA analog rail |
| Reference | R1/R2 (10k/10k), C3, U1A (MCP6292) | Buffered 2.5 V mid-rail reference (VREF) |
| TIA | D1 (BPW34), U2 (OPA356), R3 10k ∥ C5 2.2 pF | Photocurrent → voltage, V = VREF + I·10 kΩ, ~7 MHz bandwidth |
| Sync comparator | U3 (TLV3501), R4/R5 (18k/22k), R6/R7 | 4.5 ns comparator, 2.75 V threshold, ~50 mV hysteresis → SYNC_OUT |
| Energy integrator | U1B, R9 10k, C9 1 nF, U4 (74LVC1G66) | Integrates the pulse (τ = 10 µs); RESET closes the analog switch to discharge C9 |
| Self-test | Q1 (2N7002), D2 LED, R11–R13 | LED beside the photodiode, driven by LED_DRIVE, for testing without a laser |

## Connector J1 (2×5, 2.54 mm)

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | +5V | 2 | GND |
| 3 | SYNC_OUT (5 V push-pull) | 4 | GND |
| 5 | ENERGY_OUT (analog, 2.5 V → 0 V) | 6 | GND |
| 7 | RESET (3.3 V logic) | 8 | LED_DRIVE (3.3 V logic) |
| 9 | GND | 10 | +3V3 |

Ground pins are interleaved with the signals to keep return paths short.

## PCB

- 2 layers, 50 × 32.5 mm, full GND plane on the bottom layer
- 0805 passives, SOIC-8 / SOT-23 packages (hand-solderable)
- TIA input node kept very short, with feedback parts directly above U2
- Decoupling capacitor at every IC power pin
- ERC clean; DRC: 0 errors, 0 unconnected (only cosmetic silkscreen warnings)

## Files

- `hardware/pd_sync/`: KiCad 9 project (schematic + PCB)
- `hardware/pd_sync/gerbers/`: fabrication files (Gerber + Excellon drill)
- `docs/`: schematic PDF and 3D render

## Status

Designed and verified in KiCad; not yet fabricated.
