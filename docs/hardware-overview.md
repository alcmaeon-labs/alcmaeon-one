# Hardware overview (rev 1.0)

This page goes through how the rev 1.0 board works, one section at a time. The full schematic is in [hardware/AlcmaeonOne_rev1.0_schematic.pdf](../hardware/AlcmaeonOne_rev1.0_schematic.pdf).

## Block diagram

Signal path:

```mermaid
flowchart LR
  EL["Electrode headers"] --> ESD["ESD clamps"] --> FILT["4.99 kΩ + C0G filter"] --> ADS["ADS1299"]
  ADS -->|"bias drive, 330 kΩ"| EL
  ADS <-->|"SPI + DRDY"| MCU["ESP32-S3"]
  MCU --> SD["microSD"]
  MCU -->|"Bluetooth LE / Wi-Fi"| PC["Computer / phone"]
  USB["USB-C"] <-->|"USB data"| MCU
```

Power:

```mermaid
flowchart TD
  USB["USB-C 5 V"] -->|"750 mA fuse"| VBUS(["VBUS"])
  VBUS --> CHG["MCP73831 charger"] --> BAT[("1S LiPo")]
  BAT --> RP["Reverse-polarity FET"] --> PP["USB / battery power path"]
  VBUS --> PP
  PP --> SW["Power switch FET"] --> VSW(["VSW"])
  VSW --> L33["AP2112K 3.3 V LDO"] --> V33(["+3.3 V: ESP32, microSD"])
  V33 --> FB["Ferrite"] --> DVDD(["DVDD: ADS1299 digital"])
  VSW --> LP["LP5907 +2.5 V LDO"] --> AVDD(["+2.5 V: ADS1299 analog"])
  VSW --> CP["TPS60403 inverter"] --> RC["10 Ω / 10 µF filter"] --> LN["TPS72325 -2.5 V LDO"] --> AVSS(["-2.5 V: ADS1299 analog"])
```

## Power

| Rail | Comes from | Powers |
|---|---|---|
| VBUS | USB-C 5 V through F1 (750 mA resettable fuse) | Charger, power path, USB sense divider |
| +BATT | 1S LiPo on J2, through Q2 (reverse-polarity protection) | Charger output, power path |
| VSYS | USB through Schottky diode D1, or the battery through Q1 | Power switch |
| VSW | VSYS after Q3, which the slide switch turns on | All the regulators. About 3.0-4.2 V on battery, about 4.7 V on USB |
| +3.3 V | U3 AP2112K-3.3 (600 mA) | ESP32-S3, microSD, LEDs, pull-ups |
| DVDD | +3.3 V through ferrite bead FB1 | ADS1299 digital supply |
| +2.5 V | U4 LP5907 low-noise LDO | ADS1299 analog supply (AVDD) |
| -2.5 V | U5 TPS60403 charge pump inverter, then a 10 Ω / 10 µF filter, then U6 TPS72325 negative LDO | ADS1299 negative analog supply (AVSS) and reference return |

The analog side runs on a bipolar ±2.5 V supply, so board ground sits right in the middle. The bias drive holds the body at 0 V and the electrode signals are centered on ground.

Nothing switching powers the ADS1299 directly. Both analog rails come from linear regulators. The only switcher on the board is the charge pump, and its output gets filtered and then regulated again by an LDO.

With USB plugged in, the board runs from USB and charges the battery at the same time. Unplug it and Q1 switches over to the battery by itself.

Charging is done by an MCP73831, to 4.20 V at about 195 mA (set by R4 = 5.1 kΩ). The red CHG LED stays on while it charges and turns off when the battery is full.

Reverse-polarity protection is Q2, a P-MOSFET with its gate tied to ground. A battery plugged in the right way turns it on, and since a MOSFET that's on conducts in both directions, the charger can still charge through it. A backwards battery just leaves it off.

The slide switch SW1 only drives Q3's gate. Q3 carries the actual load current, so the switch never sees the radio's current spikes.

For sensing, the ESP32 reads VSW / 2 on IO1 (battery level) and 0.6 x VBUS on IO2 (whether USB is plugged in).

**The board doesn't cut off a flat or shorted battery.** Use a protected LiPo (the kind with a small protection board under the wrap), and have the firmware stop recording at about 3.3 V on VSW.

## Analog front end

Every channel has the same input filter. This is one of them (n = 1 to 8):

![Input filter for one channel](../images/input-filter.svg)

- The ESD clamps (U9-U13, TPD4E1B06) sit right at the headers. They're bidirectional ±5.5 V parts, so they never clip the ±2.5 V signal range. Leakage is 0.5 nA max and capacitance is 0.7 pF, so they don't load down high-impedance electrodes.
- The 4.99 kΩ series resistors limit the current into the ADS1299 and make up the filter together with the caps.
- The 1 nF differential caps (C0G) put the differential low-pass at about 16 kHz with gel electrodes. With high-impedance dry electrodes the corner drops, since the electrode impedance adds to the 4.99 kΩ.
- The 47 pF common-mode caps (C0G) go from every input to ground and keep 2.4 GHz radio pickup on the leads out of the ADS1299. They're about 20x smaller than the differential cap, so a small mismatch between them barely affects common-mode rejection.
- Bias drive (driven right leg): BIASOUT drives the J4 BIAS electrode through R40 = 330 kΩ, which keeps the DC current under 10 µA even in a fault. The bias amp uses 1 MΩ in parallel with 1.5 nF (R39, C29).
- SRB1 (J4 pin 1, "REF") and SRB2 (J4 pin 2) are both broken out, so you can do bipolar (one muscle per channel) or referential (common reference) montages. See [Getting started](getting-started.md#connecting-electrodes).
- The ADS1299 is strapped in hardware for the internal oscillator (CLKSEL pulled high), BIASREF tied to ground (mid-supply) and DAISY_IN pulled low. It uses its internal 4.5 V reference.

## Processor, radio and storage

- The ESP32-S3-WROOM-1-N16R8 has a PCB antenna at the board edge, with no copper under it on any layer. The mounting hole next to it (H3) needs a nylon screw and standoff, because metal there detunes the antenna.
- The ADS1299 connects over SPI (mode 1) plus DRDY, START, RESET and PWDN. RESET, PWDN and START have pull-downs that hold them low until the firmware starts the chip. Pins are in the [pin map](pinout.md#esp32-s3-pin-map).
- microSD uses the 4-bit SD bus with 10 kΩ pull-ups and a card detect switch. It's a push-pull socket and the card sticks out about 3.5 mm past the board edge.
- USB-C goes to the ESP32-S3's native USB for programming, a serial console and bench use. The data lines have a USBLC6 ESD protector. The CC pins have 5.1 kΩ pull-downs, so any USB-C charger will give it 5 V.
- Buttons: RESET (ESP32 EN, with a 1 µF delay cap) and BOOT (IO0). Hold BOOT and tap RESET to get into download mode.
- LEDs: green is power (+3.3 V), red is charging, and blue is controlled by the firmware (IO4).

## Daisy chain (16 channels)

J6 has everything a second ADS1299 board needs: ±2.5 V, DVDD, SPI, CLK, START, RESET, SRB1/SRB2 and BIAS. The second chip gets its own chip select (IO18), so every channel on both chips can be set up independently. START and CLK are shared, so both chips sample at exactly the same moment. See the [J6 pinout](pinout.md#j6-daisy-chain-header).

## PCB

- 80 x 58 mm, 4 layers, 1.6 mm thick. All the parts are on top. The bottom only has test pads and silkscreen.
- Stackup: top is signals with a ground pour, layer 2 is a solid ground plane, layer 3 is signals with ground and a -2.5 V pour, and the bottom is signals with ground and a +2.5 V pour.
- The analog inputs and their filters are on the left, the ADS1299 is in the middle, and the ESP32, microSD and the rest of the digital parts are on the right. Power is in the bottom left corner.
- There are test pads on the bottom for every power rail and the main SPI signals. See [pinout.md](pinout.md#test-pads-bottom-side).
