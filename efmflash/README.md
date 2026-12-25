# BB21 factory UART programming

This branch uses EFM8BB21F16G-C-QFN20R. The old S_L images in this folder
are for BB10. Do not load them onto this board.

The [Bluejay S layout](https://github.com/bird-sanctuary/bluejay/blob/v0.21.0/src/Layouts/S.inc)
matches the RC, phase comparator, neutral and active-high gate signals.
Keep the S_H_50 timing as a bench candidate until dead time is measured.
Start with 24 kHz Bluejay v0.21.0. Select one image per controller.

| Release and corresponding source                                                  | Image choices                                                    |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| [BLHeli_S 16.7](https://github.com/bitdump/BLHeli/tree/master/BLHeli_S%20SiLabs)  | [16.7](S_H_50_REV16_7.HEX)                                       |
| [Bluejay v0.18.1](https://github.com/bird-sanctuary/bluejay/releases/tag/v0.18.1) | [24 kHz](S_H_50_24_v0.18.1.hex), [48 kHz](S_H_50_48_v0.18.1.hex) |
| [Bluejay v0.21.0](https://github.com/bird-sanctuary/bluejay/releases/tag/v0.21.0) | [24 kHz](S_H_50_24_v0.21.0.hex), [48 kHz](S_H_50_48_v0.21.0.hex) |

These are unmodified upstream images under [GPLv3](efm8load/LICENSE).
The BLHeli_S file is upstream Git blob `25c06f02d07e52a7ed9876bca50fa1446989fd4d`.
All five images passed simulated identify, write and verification with the
bundled loader. Each has the S_H_50 and EFM8B21 markers. The factory UART,
driver behavior and motor startup still need hardware tests.

## Connections

Remove propellers and disconnect motors and the flight controller. Use a
current-limited bench supply at the battery pads. Check the 3.3 V supply and
gate states through reset before programming. Stop if the bridge draws unexpected current.
Use a 3.3 V logic UART with common ground and separate TX and RX.
Leave adapter power disconnected. Prevent the adapter from driving an unpowered MCU.

| Channel | MCU | Adapter TX to P0.5 via 1k | Adapter RX from P0.4 | C2CK / reset | C2D  |
| ------- | --- | ------------------------- | -------------------- | ------------ | ---- |
| 1       | U2  | TP3                       | BL_TX1               | TP7          | TP8  |
| 2       | U4  | TP4                       | BL_TX2               | TP9          | TP10 |
| 3       | U6  | TP5                       | BL_TX3               | TP11         | TP12 |
| 4       | U8  | TP6                       | BL_TX4               | TP13         | TP14 |

With an intact factory loader a blank reset vector enters UART mode.
For a programmed part, hold its P2.0 / C2D low through power-on or pin reset
for over 50 us after reset, then release it. See [AN945 section 5](https://www.silabs.com/documents/public/application-notes/an945-efm8-factory-bootloader-user-guide.pdf#page=11)
and the [BB2 data sheet](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=15).

## Bench procedure

Set PORT to the serial device. Run from this directory with the vendored
[efm8load](https://github.com/fishpepper/efm8load) tool.

```sh
python3 -m venv venv
./venv/bin/pip install crcmod pyserial intelhex
./venv/bin/python efm8load/efm8load.py -p "${PORT:?set PORT}" -i
```

Stop unless the tool identifies EFM8BB21F16G_QFN20. Check the target and
source of the image before erasing the selected MCU. Set IMAGE to its full path.
Check the downloaded files from this directory with `shasum -a 256 -c BB21.sha256`.

```sh
./venv/bin/python efm8load/efm8load.py -p "${PORT:?set PORT}" -w "${IMAGE:?set IMAGE}"
```

Require successful verification including byte zero. Repeat separately for each controller.
If byte-zero verification fails, the vendored script has a typo in its recovery call.
Do not assume automatic recovery worked. Re-enter the factory loader and identify again.
Use a Silicon Labs C2 programmer if UART recovery is unavailable.
Keep motors disconnected until gate polarity and dead time have been measured.
