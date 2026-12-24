# openBLS_ESC four-channel BB21 prototype

**Engineering sample only.** The `20A_3s` branch explores 2S and 3S operation.
Start qualification at low current and work towards 12 A per channel.
The branch name describes a longer-term goal. No continuous or burst rating has been established.

For a bench prototype, use the [Gerbers, BOM and positions](production/) from
the same commit. Older placement drawings predate the BB21 layout.
Fit a high-ripple, low-ESR **470 uF, 35 V electrolytic** directly across
TP1 (+) and TP2 (-) with short battery leads. Order it separately.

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
The files in `gerbers-1s-2s-20x20/` belong to the original smaller four-layer board.

### Current layout

**FET orientation.** The white PCB dot marks pin 1 (G1) on FET1-FET12.
Viewed from the fitted side with the labels upright, pin 1 is at the
lower left on the top row and upper right on the bottom row.

The generic DFN model is rotated -90 degrees about Z to align its dot
with pin 1. This rotation applies only to the 3D model. The actual
PowerPAIR package has two exposed pads. Verify the assembler's preview
against the white dot and the [Vishay SiZ340DT drawing](https://www.vishay.com/docs/62877/siz340dt.pdf#page=1).

| Front | Back |
| --- | --- |
| [![Front of BB21 ESC](doc/bb21-front.png)](doc/bb21-front.png) | [![Back of BB21 ESC](doc/bb21-back.png)](doc/bb21-back.png) |

| Location | Fitted part | Assembly detail |
| --- | --- | --- |
| U1 | [AP7375-33FDCW-7](https://jlcpcb.com/partdetail/DiodesIncorporated-AP7375_33FDCW7/C44209887), C44209887 | 3.3 V for the four MCUs. Ground the exposed pad. The FDCWR variant has a different pinout. |
| D1-D12 | [PMEG4010BEA,115](https://jlcpcb.com/partdetail/Nexperia-PMEG4010BEA115/C36975), C36975 | The white bracket marks pin 1, the cathode. The anode connects to battery voltage. |

The FD6288Q drivers have separate battery feeds. The [U1 layout notes](doc/dfn-trial.md)
cover the thermal vias and package. The [bootstrap notes](doc/diodes.md)
cover the reflow footprint and diode clearances. The [Option B review](doc/option-b.md)
records the earlier SOT25 design, capacitor choices and remaining startup checks.

### Regulator temperature and bench checks

Temperatures here are estimated U1 junction temperatures in Celsius. At a
45 mA load the regulator dissipates approximately (battery voltage - 3.3 V)
times 0.045 A. The [AP7375 datasheet, pages 3 and 4](https://www.diodes.com/datasheet/download/AP7375.pdf#page=3)
gives a recommended junction maximum of 125 C. The DFN thermal resistance of
99.5 C/W was measured on a larger test board with 2 oz outer copper.

| Full battery | U1 loss | At 25 C local air | At 60 C local air |
| --- | ---: | ---: | ---: |
| 2S, 8.4 V | 0.230 W | 48 C | 83 C |
| 3S, 12.6 V | 0.419 W | 67 C | 102 C |

The 45 mA load and air temperatures are assumptions. At 12.6 V and 60 C
local air, 50 mA would give about 106 C on the reference board. Nearby FETs
and reduced airflow can raise the temperature further. Measure the 3.3 V
load and U1 temperature as all four channels warm up. A package surface
reading alone cannot establish junction temperature. Allow for the difference
when checking the thermal margin.

Check startup and gate timing at low current. Verify the floating driver
supplies at low 2S voltage and high duty, then measure battery overshoot
under braking on full 3S before increasing the load.

## JLCPCB settings for a bench prototype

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

### PCB assembly remarks

```text
U2, U4, U6, U8 each use four 0.75 mm square center paste openings on 0.95 mm pitch. Please confirm any stencil changes before assembly.
```

### Before approving production

- Check that panel tabs clear all 18 castellations and the four mounting holes stay open.
- Review both sides for pin 1 on U1-U9 and FET1-FET12, and cathode orientation on D1-D12.
- Confirm availability of the exact U1 part and check that its two exposed-pad vias are filled and copper-capped.
- Check the [BB21 pads and stencil](doc/option-b.md#bb21-footprint) on both sides. Confirm mask bridges between pins and four paste windows per center pad.
- Verify that the BOM and placement exports each cover 168 fitted references and that the BOM contains 15 unique part IDs.
