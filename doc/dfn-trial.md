# U1 exposed-pad trial

This report isolates the U1 change relative to 50a4e18 on 20A_3s.
The current board also includes the [bootstrap update](diodes.md).
Use the [current prototype files](../production/) together. The U1 trial alone predates the BB21 footprint update.

## Decision

I would carry the DFN version forward for a standalone 2S/3S prototype if
C44209887 is available and its assembly orientation is confirmed. It keeps the
same circuitry and component count. The 3.3 V rail and gate driver supplies
remain separate. A higher input voltage rating alone cannot remove linear
regulator heat.

The [Diodes AP7375 data sheet](https://www.diodes.com/datasheet/download/AP7375.pdf)
specifies the pinout on pages 1 and 2, thermal figures on pages 3 and 4,
order codes on page 11 and copper lands on page 17. The
[JLCPCB listing](https://jlcpcb.com/partdetail/DiodesIncorporated-AP7375_33FDCW7/C44209887)
is for AP7375-33FDCW-7. Do not substitute FDCWR. Its pinout differs.
The scratch schematic and board both carry the part number in Value and
MPN, with C44209887 in LCSC Part. The [LCSC listing](https://www.lcsc.com/product-detail/C44209887.html)
showed 136 at review. Confirm the assembly allocation in the JLCPCB BOM
before ordering. Distributor inventory can differ from the assembly library.

## Heat at full 3S

Power loss is approximately (12.6 - 3.3) times the load in amperes.
The same load generates the same heat in either package. Estimate junction
temperature as local ambient plus loss times junction-to-ambient resistance.
Use 60 C local ambient here and a 125 C operating junction limit.

| 3.3 V rail | Dissipation | SOT25 at 153 C/W | DFN at 99.5 C/W | DFN margin |
| ---: | ---: | ---: | ---: | ---: |
| 37.6 mA | 350 mW | 113.5 C | 94.8 C | 30.2 C |
| 40.4 mA | 376 mW | 117.5 C | 97.4 C | 27.6 C |
| 45 mA | 419 mW | 124.0 C | 101.6 C | 23.4 C |
| 50 mA | 465 mW | 131.1 C | 106.3 C | 18.7 C |
| 60 mA | 558 mW | 145.4 C | 115.5 C | 9.5 C |

The first two rows use four times the typical and maximum 49 MHz core
current in the [BB21 G-grade table](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=17).
The remainder are design scenarios. Actual PWM, firmware, peripherals and
GPIO loading matter. The board needs a measured rail current and temperature
under representative simultaneous motor loading.

At 45 mA the fixture-based improvement is 22.4 C. To maintain 15 C of
headroom at 60 C ambient, actual junction-to-ambient resistance must stay
below 119.5 C/W. A 20% increase over the DFN reference value would use
nearly all of that allowance. At 50 mA the corresponding limit is 107.5 C/W.
The reference board used 2 oz outer copper on a 3 x 3 inch multilayer board.
Our smaller 1 oz board and motor heating can change this, as can prop wash.
These estimates are neither thermal measurements nor a guaranteed rating.

## Layout

The local U-DFN2020-6 SWP UXC footprint adapts KiCad's 2 mm DFN drawing and
split paste pattern to Diodes' land dimensions. Perimeter pads are 0.525 by
0.350 mm at 0.650 mm pitch, with a 1.010 by 1.700 mm center pad. The [Diodes package STEP](https://www.diodes.com/package/view/1147.info)
is stored at [DFN2020C-6.stp](../kicad_misc/3d/DFN2020C-6.stp).
KiCad rotates only the model 90 degrees about Z and offsets it by 0.152 mm
in Z to put the terminals on the pads. The upper-left exposed-pad corner
identifies pin 1. The package file has a blank top. On real parts look for
H5C and the pin 1 mark per page 13 of the data sheet. Check the exact MPN
as well as the printed code. Confirm paste apertures, planar copper-capped
filled vias and pin 1 in the assembly preview.

| Pad | Connection |
| --- | --- |
| 1, 2 | Battery input and enable |
| 3, 4 | Ground |
| 5 | Internally NC, grounded per Diodes' thermal guidance |
| 6 | Regulated 3.3 V |
| 7 | Grounded exposed pad |

The two center vias use 0.30 mm holes and 0.50 mm lands. Both reach
In1.Cu, In4.Cu and B.Cu ground. U1 moved 0.040 mm left and 0.180 mm up.
The back C1 and front C3 remained in place. Via count increased by one.
All three changed via locations and the local supply traces are near U1.
No ESC phase, RC, gate or MCU routing changed.

## Checks

KiCad 10.0.8 ERC, zone refill, saved and reopened DRC, connectivity and
schematic parity were clean with unchanged project settings. All 628 other
component pin assignments match. There are 168 SMD placements and 15 part
numbers. The former unused U1 pin net disappears. The DC copper model changed
by less than 0.001 W in the six matched 12 A per channel cases on a 0.05 mm
grid. This checks layout impact only.

The five BB21 images passed Intel HEX parsing and simulated write and verify.
See the [flash guide](../efmflash/README.md). No physical programming or
motor tests were performed. Keep the original [Option B review](option-b.md)
as background on startup, transients, sag and the unqualified current target.
