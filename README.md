# Alcmaeon One

Alcmaeon One is an 8-channel wireless biosignal board I designed around the TI ADS1299. It records EEG, EMG and ECG on all 8 channels at once, streams over Bluetooth LE or Wi-Fi, can log to a microSD card, and runs off a single-cell LiPo.

![Alcmaeon One rev 1.0, 3D render](images/alcmaeon-one-rev1.0-iso.png)

## Status (November 2026)

- Rev 1.0 hardware is done and being manufactured.
- Rev 0.7 prototypes are built and working. Measured results are below.
- Firmware and PC software are coming soon.

Designed by Nicolaos Eyzaguirre / Alcmaeon.

## Specs (rev 1.0)

| | |
|---|---|
| ADC | TI ADS1299, 8 differential channels, 24-bit, simultaneous sampling, gain 1-24, 250 SPS to 16 kSPS |
| Noise | 0.14 µVrms / ~1 µVpp with inputs shorted, gain 24, 250 SPS (measured on rev 0.7) |
| MCU + radio | ESP32-S3-WROOM-1-N16R8: Bluetooth LE 5, 2.4 GHz Wi-Fi, native USB, 16 MB flash, 8 MB PSRAM |
| Storage | microSD slot (4-bit SD bus) |
| Battery | 1S LiPo on a JST-PH 2.0 connector, USB-C charging at ~195 mA, reverse-polarity protection |
| Power | Automatic USB/battery switch-over, slide power switch, 750 mA resettable fuse on USB |
| Analog supply | ±2.5 V from low-noise linear regulators |
| Electrode inputs | 2.54 mm right-angle headers: 2x8 for CH1-CH8 (P/N) and 1x4 for REF, SRB2, BIAS, GND |
| Input protection | ESD clamp on every electrode line, 4.99 kΩ series resistors, C0G RC filter (1 nF differential, 47 pF common-mode) |
| Bias drive | Driven right leg output, current limited by 330 kΩ (under 10 µA DC) |
| Expansion | 1x8 header with 3.3 V, 4 GPIO, UART TX/RX and GND |
| Daisy chain | 2x8 header for a second ADS1299 board (16 channels), each chip on its own chip select |
| Board | 80 x 58 mm, 4 layers, 1.6 mm, 5 M3 mounting holes, all parts on the top side |

## Rev 0.7 results

These were measured on the rev 0.7 prototype, the first version of the board.

| Test | Result |
|---|---|
| Noise floor, all 8 channels (inputs shorted inside the ADS1299, gain 24, 250 SPS, on USB) | 0.13-0.14 µVrms, 0.72-1.01 µVpp. The datasheet number is 0.14 µVrms. |
| Same test on CH1, on battery while streaming over Bluetooth | 0.14 µVrms, 0.96-1.01 µVpp |
| Internal test signal, all 8 channels | Channels agree within 0.1% |
| BLE streaming, 1 channel at 1000 SPS for 2+ minutes | 0 lost samples out of ~134,000 |
| Forearm EMG (gain 12, 1000 SPS, 20-450 Hz) | ~3-5 µV RMS relaxed, ~300-400 µV RMS on a steady squeeze |

More detail in [docs/test-results.md](docs/test-results.md). I'll add rev 1.0 numbers once those boards are here.

## Pictures

| Top | Bottom |
|---|---|
| ![Top, 3D render](images/alcmaeon-one-rev1.0-top.png) | ![Bottom, 3D render](images/alcmaeon-one-rev1.0-bottom.png) |

These are KiCad renders of rev 1.0 for now. I'll swap in real photos once the boards are built.

## Get a board

The PCB design files aren't public, but I can make a board for you. If you're interested, open an [issue](../../issues) or start a [discussion](../../discussions) here. Tell me how many boards you need and where you're located, and I'll get back to you with a price.

## What's in here

- [`hardware/`](hardware/) - the full schematic as a PDF
- [`docs/`](docs/) - how the board works, pinouts, getting started, test results, safety
- [`images/`](images/) - board pictures and diagrams

Firmware and PC software will go in this repo later.

## Docs

- [Hardware overview](docs/hardware-overview.md) - block diagram and how each part of the circuit works
- [Pinout](docs/pinout.md) - every connector, button, LED, test pad and ESP32 pin
- [Getting started](docs/getting-started.md) - battery, power, LEDs and hooking up electrodes
- [Test results](docs/test-results.md)
- [Safety](docs/safety.md) - please read this before connecting the board to anyone

## Safety

Alcmaeon One is **not a medical device**. It's for research, education and hobby use only.

- Never have electrodes on a person while the board is plugged into a computer or charger that runs off mains power. Run it on battery and stream wirelessly.
- Don't use it on anyone with an implanted electronic device like a pacemaker.

The full safety notes are in [docs/safety.md](docs/safety.md).

## Roadmap

- [x] Rev 0.7 prototype built and tested
- [x] Rev 1.0 design finished
- [ ] Rev 1.0 build and test
- [ ] Firmware (ESP32-S3)
- [ ] PC software for live view and recording
- [ ] Daisy board for 16 channels

## License

All rights reserved for now. I'm publishing these files so people can see how Alcmaeon One works, and I may pick an open license later. See [LICENSE.md](LICENSE.md).

## Credits

- Designed in [KiCad](https://www.kicad.org/).
- Main chips: the ADS1299 from Texas Instruments and the ESP32-S3 module from Espressif.
- The art on the back silkscreen is a line drawing based on Michelangelo's *The Creation of Adam* (public domain).
