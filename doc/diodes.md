# 20A_3s bootstrap trial

The 20A_3s board includes the exposed-pad U1 and diode changes since 50a4e18.
The other reports describe the earlier stages. Do not order from older exports.

## Implementation

D1 through D12 use [PMEG4010BEA,115](https://jlcpcb.com/partdetail/Nexperia-PMEG4010BEA115/C36975)
in place of C304155. Pin 1 is the cathode on the floating driver supply.
Pin 2 is the anode on VCC. The short bracket marks the cathode.
The new project footprint follows [Nexperia figure 5](https://assets.nexperia.com/documents/data-sheet/PMEG4010BEA.pdf#page=5)
for reflow. It has 0.60 mm square lands on 2.20 mm centers and 0.50 mm
square stencil openings. Mask expansion follows the board default of zero.
The 3.20 by 1.80 mm courtyard encloses the specified 3.05 by 1.65 mm
occupied area. The generic SOD-323 STEP is for visualization.

The old centers produced 40 copper and 24 hole clearance violations.
All four groups now use 1.83 mm row spacing. The largest center adjustment
is 0.1471 mm rounded up. Two ground vias under each driver moved within the
exposed pad. The middle bootstrap via moved 0.090864 mm along existing
horizontal copper on each channel. Only those four floating supply nets
have modified segments relative to the U1 trial. All gate output and
MOSFET gate copper matches 50a4e18 exactly. No rule changes or waivers.

## Evidence

KiCad 10.0.8 ERC, refill with DRC, reopened DRC and schematic parity have
zero reported issues under the project rules. All 635 pin assignments
match the previous DFN trial. All 168 positions agree with the BOM.
Gerber aperture and coordinate checks cover both sides and all 24 diode pads.
The nearest gate copper gap is 0.1642 mm against a 0.1524 mm rule.
The 0.05 mm grid DC model at 12 A per channel differs by at most 0.0027 W
across matched states. This models PCB conduction only. It does not simulate
commutation, driver undervoltage, heating or flight current capability.
All five BB21 images passed offline checks and simulated serial loading.

## Before qualification

The lower forward drop should help with depleted 2S packs. Hot reverse
leakage and junction capacitance also matter. Validate VB relative to VS
at high duty, driver VCC at low battery, and supply overshoot under braking
at full 3S. Check regulator temperature and startup behavior before load
testing. This board has no established current rating.

## Five-board estimate

Public JLCPCB part tiers in USD at the fitted quantities give 88.76 for
20A_2s, 93.66 for committed 20A_3s, 94.69 after U1 and 101.59 with both
trials. The diode change adds 6.90 across five boards, with no additional
feeder type. Excludes attrition, minimum purchases, sourcing, fabrication,
assembly and delivery charges. Verify U1 allocation before ordering.
