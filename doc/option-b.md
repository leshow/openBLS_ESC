# Option B engineering review

**Bench prototypes only.** This six-layer prototype targets standard 2S and 3S packs
up to 8.4 V and 12.6 V. Establish a measured limit before flying. Use 12 A per
motor as a qualification goal. There is no verified burst duration, 20 A rating
or hardware current limit. Motor size and KV alone cannot establish load.

## What changed from 03fd0f7

| Position | Choice | Reason |
| --- | --- | --- |
| U2, U4, U6, U8 | EFM8BB21F16G-C-QFN20R, C80713 | Same pin assignments, 49 MHz operation and S_H firmware |
| C36 to C39 | 4.7 uF 10 V 0402, C23733 | Local VDD bypass alongside each existing 100 nF |
| C1, C3 | 10 uF 25 V 0603, C96446 | AP7375 input and output margin |
| C2 and twelve bridge bypasses | 22 uF 25 V 0805, C45783 | More effective battery capacitance |
| R3, R27, R51, R75 | 10 ohm 0603 pulse-rated C313648 | Driver supply capacitor inrush |
| C8, C16, C24, C32 | Keep 10 uF 25 V, C96446 | Limit resistor pulse energy and startup delay |
| C10, C18, C26, C34 | Move phase B bootstrap parts beside the drivers | Shorten each VB2 net from 14.93 to 3.91 mm relative to the first scratch |

The [BB21 connection diagram](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=35)
shows 4.7 uF and 100 nF. The QFN20 uses VDD directly. The added
[CL05A475MP5NRNC](https://product.samsungsem.com/mlcc/CL05A475MP5NRN.do)
is typically about 1.73 uF at 3.3 V. The closer 100 nF stays in place.
The twelve 1 uF 25 V bootstrap parts are on floating driver supplies.
Do not fit the 10 V MCU capacitors there.

Typical Samsung bias data give about 1.66 uF for
[C1](https://product.samsungsem.com/mlcc/CL10A106MA8NRN.do) at 12.6 V
and 6.60 uF for C3 at 3.3 V. The [0805 parts](https://product.samsungsem.com/mlcc/CL21A226MAQNNN.do)
give about 3.84 uF each at 12.6 V, or 49.9 uF across all thirteen.
These are typical small-signal estimates. Check temperature, tolerance,
ageing and sourcing before approving substitutions.

## U1 is the first change to consider

The [BB21 G-grade current table](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=17)
gives up to 10.1 mA at 49 MHz executing from flash including oscillator
and supply monitor. Four cores give 40.4 mA before additional loads.
The 45 and 50 mA cases allow for peripherals and GPIO. Neither is a measured maximum.
The gate drivers draw from the battery separately.

The [AP7375 SOT25](https://www.diodes.com/datasheet/download/AP7375.pdf#page=3)
has a 125 C operating junction limit. Estimate loss as (Vin - 3.3) times
load current, ignoring quiescent current. Use 153 C/W and 60 C local
ambient for comparison. These inputs are assumptions for this ESC.

| Supply | 3.3 V load | Loss | Estimated junction | Margin to 125 C |
| --- | ---: | ---: | ---: | ---: |
| 8.4 V | 45 mA | 230 mW | 95 C | 30 C |
| 12.6 V | 40.4 mA | 376 mW | 117.5 C | 7.5 C |
| 12.6 V | 45 mA | 419 mW | 124 C | 1 C |
| 12.6 V | 50 mA | 465 mW | 131 C | -6 C |
| Proposed 5 V | 45 mA | 77 mW | 72 C | 53 C |

Diodes used a 3 x 3 inch board with 2 oz outer copper. This board is
smaller, uses 1 oz outer copper and shares heat with the bridges. At an
illustrative 200 C/W, 45 mA and 12.6 V give 144 C. For 15 C of margin at
60 C and 45 mA the board would need about 119 C/W or better.

If regulated 5 V is available from the BEC, separate U1 IN, EN and C1
from battery positive and feed just that group from 5 V. Check sequencing,
grounding and loss of the BEC. **Never connect 5 V to the existing VBAT net.**
Keep the drivers and bootstrap feeds separate from this change.
For a standalone ESC, evaluate the AP7375 exposed-pad package (99.5 C/W
on the manufacturer's board) or a buck. Both require layout changes.
The present scratch still powers U1 directly from the pack.

## Battery transients and protection

Use short paired battery leads. Start bench evaluation with a correctly
polarized, high ripple current 470 uF 35 V low-ESR electrolytic directly at
TP1 positive and TP2 negative. It is external to the PCB BOM.
[AN88](https://www.analog.com/media/en/technical-documentation/application-notes/an88f.pdf)
explains why lead inductance and ceramic bypass capacitors can ring.

An illustrative 12.6 V step through 600 nH and 10 milliohms into 50 uF
peaked at 23.5 V. Adding 470 uF with 20 milliohms ESR at the pads gave
16.5 V in the same model. At 300 nH and 30 milliohms the ceramic-only case
gave 19.4 V. The sweep used fixed capacitance. It omits nonlinear charging,
connector bounce, capacitor ESL, loads and braking. These peaks are examples,
not predictions or upper bounds. The 470 uF alone stores only 39 mJ extra
between 12.6 and 18 V. Check braking with the actual battery and wiring.

**No TVS fitted.** The [SMAJ13A](https://www.littelfuse.com/assetdocs/littelfuse_tvs_diode_smaj_datasheet?assetguid=13c2a823-03b8-4d1f-9ddc-9b44670aed9d#page=2)
can clamp as high as 21.5 V at 18.6 A. The [TI TVS1400](https://www.ti.com/lit/ds/symlink/tvs1400.pdf#page=6)
is a candidate for testing across the battery pads. Its 14 V stand-off
allows 12.6 V. Its maximum clamp is 19.3 V at 35 A with 14 V pre-bias,
125 C and an 8/20 us pulse. The 10/1000 us rating is only 8 A.
Check TI's rise-rate guidance of 2.5 V/us at room temperature and 0.7 V/us
at 125 C. Fast connection can trigger conduction. Check pulse width, energy,
repetition, temperature and local overshoot before choosing a part.
The 0.7 V gap to the recommended driver ceiling is small. A battery clamp
cannot guarantee gate-to-source voltage at each FET.

## Driver startup, sensing and sag

- [FD6288Q](https://www.100y.com.tw/pdf_file/80-Fortior-FD6288Q.pdf#page=3)
  recommends 5 to 20 V on VCC and VB relative to VS. Rising undervoltage
  thresholds can reach 5 V. At 6 V under load, a 0.6 V bootstrap diode
  drop leaves just 0.4 V before further losses. Check refresh at high duty.
- The 10 ohm feed sees about 15.9 W initially for an ideal 12.6 V step.
  Integrating typical capacitance over voltage gives about 0.49 mJ per
  resistor with C96446 and 1.11 mJ with C45783. Keep the
  [pulse-rated resistor](https://www.vishay.com/docs/20115/crcwhp.pdf#page=5)
  and check repeated plug-in events. Bootstrap diodes connect directly to VBAT.
- The [default BB21 port state](https://www.silabs.com/documents/public/reference-manuals/efm8bb2-rm.pdf#page=93)
  can source weak pull-up current. [BB21 Table 4.14](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=27)
  specifies 10 to 30 uA at zero input and 3.6 V VDD. At 0.8 V the driver's
  140 to 260 kohm input pull-down sinks only 3 to 6 uA. Different test
  points prevent a guaranteed reset low. Existing FET gate resistors are
  downstream of those inputs. Test all inputs during reset, UART and brownout.
  Consider 10 kohm pull-downs at all 24 driver inputs if needed. Check the
  2.7 V high threshold too. BB21 guarantees only 2.6 V at 3.3 V at the
  rated source current, although actual loading is much lighter.
- The 10k / 2.2k BEMF dividers produce at most about 2.31 V at 12.6 V
  with 1% tolerance and all phases high. This fits the powered comparator
  range. Check switching excursions and sequencing. Keep DShot low or
  high impedance when the ESC is off. A 3.3 V input with VDD at zero
  exceeds the BB21 VDD + 2.5 V absolute limit.

## Current and heat

A DC sheet-resistance model uses the filled six-layer copper at 20 C,
35 um foil and assumed 20 um barrel plating. Each of four channels
conducts through the same high phase and a different low phase, sweeping
six combinations. The table includes both rails and eight motor paths.
The MOSFET column uses one conducting pair per motor at the
[SiZ340DT](https://www.vishay.com/docs/62877/siz340dt.pdf) room-temperature
maximum resistances of 14.6 or 20.7 milliohms at 10 or 4.5 V gate drive.

| Instantaneous path current per channel | Whole PCB copper loss | MOSFET conduction per channel |
| ---: | ---: | ---: |
| 12 A | 3.39 to 3.84 W | 2.10 to 2.98 W |
| 15 A | 5.29 to 6.01 W | 3.29 to 4.66 W |
| 18 A | 7.62 to 8.65 W | 4.73 to 6.71 W |
| 20 A | 9.41 to 10.68 W | 5.84 to 8.28 W |

At 12 A each phase B path dissipates about 0.172 W versus 0.152 W on A
and 0.129 W on C. Reducing grid spacing from 0.0625 to 0.05 mm changed the
largest total by 0.5%. Ideal terminals, uniform contact injection and full
plated holes omit joint resistance and castellation milling. These are
snapshots. Actual PWM, winding current, hot resistance, switching loss and
airflow determine temperature. A thrust table's battery current can differ
from phase current. Test the exact prop and battery combination.

## Assembly and release checks

KiCad 10.0.8 passed ERC, zone refill, DRC, parity and reopened DRC under
unchanged rules. The BB21 footprint update preserves all 635 pin assignments
and all 416 gate-drive traces and vias from 7ef3cdf. The BOM has 168 placements
and 15 LCSC IDs.

### BB21 footprint

U2, U4, U6 and U8 use [a project copy](../kicad_misc/custom.pretty/SiliconLabs_QFN20_BB21.kicad_mod)
of the [KiCad library team's Silicon Labs QFN20 footprint](https://gitlab.com/kicad/libraries/kicad-footprints/-/blob/10.0.8/Package_DFN_QFN.pretty/SiliconLabs_QFN-20-1EP_3x3mm_P0.5mm_EP1.8x1.8mm.kicad_mod)
under [CC BY-SA 4.0 with the KiCad exception](https://www.kicad.org/libraries/license/).
It keeps the upstream copper and courtyard. The mask and stencil follow
[Silicon Labs BB2 Table 9.2 and notes](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=57).

- Side pads are 0.30 x 0.90 mm and corners are 0.30 mm square. Paste matches each perimeter pad.
- Pad 21 is a single 1.80 mm square ground pad under each chip. Four 0.75 mm
  square stencil openings on 0.95 mm centers cover 69.4% of it. Silicon Labs
  recommends a 0.125 mm stencil. Confirm the assembler's actual stencil process.
- Mask openings extend 0.06 mm past each pad, leaving a nominal 0.08 mm
  mask strip between adjacent side pads. Check the final CAM preview.
- The local model rotates 90 degrees about Z. The Fabrication Toolkit field
  `FT Rotation Offset` is -90 degrees for this footprint to keep the same
  JLCPCB placement angles. Do not apply another rotation to the CSV.

### Bench qualification

1. Check [UART and C2 recovery](../efmflash/README.md) on one channel.
   Confirm all four identities and clean reset behavior with motors disconnected.
2. With an equipped bench, measure battery, local VCC, floating VB minus VS,
   VGS and VDS through startup, high duty, load steps and braking. Use suitable
   differential probes on floating nodes. Never ground a switching phase.
   Respect the 30 V drain and +20/-16 V gate absolute limits with margin.
3. Verify dead time and absence of unintended drive. Start unloaded without
   props. Use a guarded load fixture and representative airflow to log rail
   current, U1, MOSFET, capacitor, connector and board temperatures, first
   one channel and then four. Establish continuous and timed burst limits.
4. Record results against the tested revision before releasing a current rating.
