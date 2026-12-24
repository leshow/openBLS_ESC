# openBLS_ESC four-channel BB21 prototype

**Engineering sample only.** The `20A_3s` branch explores 2S and 3S operation.
Start qualification at low current and work towards 12 A per channel.
The branch name describes a longer-term goal. No continuous or burst rating has been established.

Read the [power, assembly and firmware review](doc/option-b.md) before building.
The regulator thermal budget, startup states, battery transients and gate timing still need work.
**Do not order from `production/` on this branch.** The exports and existing render predate this layout.

Forked from [fishpepper's tinyPEPPER2](http://fishpepper.de/projects/tinyPEPPER2) and updated to build with a current version of KiCad.

Each channel uses an EFM8BB21F16G-C-QFN20R, an FD6288Q gate driver and three
SiZ340DT dual N-channel half bridges. The board is 29.5 x 31.84 mm including
the motor pads, with 25.5 mm mounting centers. RC inputs are on the left and
battery pads on the right. The motor pads are grouped along the top and bottom.

This work is published under the CERN open hardware license v1.2.
Feel free to use the design - but make sure to give proper credit
and release all modifications under the same license!
See LICENSE for details!

THIS COMES WITH NO WARRANTY! BUILD, FLY, AND USE AT YOUR OWN RISK!

## Review the design

Open `openBLS_ESC.kicad_pro` in KiCad 10. The local footprints are in `kicad_misc`.
See the [BB21 flash and recovery notes](efmflash/README.md).
After qualification, regenerate the Gerbers, drill files, BOM and placements together.
The files in `gerbers-1s-2s-20x20/` belong to the original smaller four-layer board.

## Proposed JLCPCB settings for a future prototype

| Setting | Selection |
| --- | --- |
| Board | FR-4, 6 layers, 1.6 mm thick, 29.5 x 31.84 mm per board |
| Copper | 1 oz outer and 1 oz inner |
| Mask, silkscreen and finish | Green, white and ENIG recommended |
| Minimum via hole / diameter | 0.30 / 0.50 mm |
| Via Covering | Epoxy-Filled & Capped |
| Castellated Holes | Yes, all 4 edges. Leave edge plating and gold fingers off. |
| PCB Assembly | Standard, Both Sides, Panel by JLCPCB |
| Review | Enable Confirm Production File and Confirm Parts Placement |

### PCB fabrication remarks

```text
Epoxy-fill and copper-cap all plated holes 0.35 mm and smaller, including holes in solder pads.
```

Leave **PCB assembly remarks** blank.

### Before approving production

- Check that panel tabs clear all 18 castellations and the four mounting holes stay open.
- Review both sides for pin 1 on U1-U9 and FET1-FET12, and cathode orientation on D1-D12.
- Check U2, U4, U6 and U8 for the BB21 part and review their center-pad stencil apertures.
