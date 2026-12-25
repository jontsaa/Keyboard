# Keyboard (oikeanappis)

A custom mechanical keyboard PCB designed in KiCad. It has the main block of a full-size keyboard in an ISO layout with Å/Ä/Ö keys, and no numpad.

> **Status: work in progress.** The components are in the PCB file, but the traces and board outline haven't been made yet. The board is not ready to order.

## Features

- 88 keys, Alps footprints
- Microcontroller: ATmega32U4 with a 16 MHz crystal
- USB-C (HRO TYPE-C-31-M-12)
- ESD protection (PRTR5V0U2X) and a polyfuse on the USB connection
- 6 × 17 key matrix (rows × columns) with one SOD-123 diode per key
- Reset button
- 0805 SMD passives

## Files

| File | Contents |
|---|---|
| `oikeanappis.kicad_pro` | KiCad project |
| `oikeanappis.kicad_sch` | Main schematic: MCU, USB, power |
| `matrix.kicad_sch` | Key matrix |
| `oikeanappis.kicad_pcb` | PCB layout |
| `oikeanappis-backups/` | KiCad automatic backups |

## Opening the project

You need KiCad 7 or newer.

```sh
git clone https://github.com/jontsaa/Keyboard.git
```

Open `oikeanappis.kicad_pro`.

### Libraries

The project uses these external libraries, which are not included in the repository:

- MX_Alps_Hybrid
- Type-C.pretty
- random-keyboard-parts.pretty

The switches on the PCB also use the `Alps_Only` footprint library.

`sym-lib-table` and `fp-lib-table` point to local paths (`/home/bontsa/Desktop/...`), so add the libraries and update the paths for your own machine.

## To do

- [ ] Board outline (Edge.Cuts)
- [ ] Routing
- [ ] Design rules check (DRC)
- [ ] Gerber files
- [ ] Firmware (e.g. QMK)
