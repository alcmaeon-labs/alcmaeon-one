# Getting started (hardware)

Firmware and PC software are coming soon, so for now this page only covers the hardware side: battery, power, LEDs and wiring up electrodes.

Please read the [safety notes](safety.md) before you connect the board to a person.

## What you need

- An Alcmaeon One board. If you want one, see [Get a board](../README.md#get-a-board).
- A protected 1-cell LiPo (3.7 V) with a JST-PH 2.0 mm plug. Protected means it has a small protection board under the wrap near the leads. Check its polarity against the board first (see below).
- A USB-C cable that carries data, not a charge-only one.
- Electrodes and leads that end in 2.54 mm female connectors (Dupont style jumper sockets).
- A microSD card if you want to record to it.

## Battery

1. Find the + and - marks next to the battery connector (J2, bottom left of the board).
2. Make sure your battery's red (+) wire lines up with +. JST-PH battery wiring isn't standardized and some batteries come wired the other way around.
3. Plug it in. Rev 1.0 has reverse-polarity protection, so a backwards battery won't damage anything. The board just won't turn on.

## Power on

- The slide switch is on the right edge. Slide it toward ON (toward the bottom edge of the board). The green P LED lights up when the board is on.
- To charge, plug in USB-C. The red CHG LED is on while charging and goes off when the battery is full. It charges with the power switch off too. If there's no battery connected the CHG LED flickers, which is normal.
- On USB power the board runs from USB and charges the battery at the same time. When you unplug USB it switches to the battery automatically.

## LEDs and buttons

| | Meaning |
|---|---|
| Green P | Board is on |
| Red CHG | Battery is charging |
| Blue S | Status, controlled by the firmware |
| RESET button | Restarts the ESP32-S3 |
| BOOT button | Hold BOOT, tap RESET, then let go of BOOT. This puts the ESP32-S3 in download mode so you can flash it over USB. |

## Connecting electrodes

The electrode headers are on the left edge.

- J3 (2x8) is channels 1-8. Odd pins are P (+) and even pins are N (-). Pin 1 (CH1 P) is the square pad next to the "1" on the silkscreen.
- J4 (1x4) is REF, SRB2, BIAS and GND.

The full pinout is in [pinout.md](pinout.md).

### EMG (muscle), one muscle per channel

- Put two electrodes on the muscle about 2 cm apart, lined up with the muscle fibers. Connect them to CHx P and CHx N.
- Put one more electrode on a bony spot (elbow or wrist) and connect it to J4 BIAS.
- Gain 8-12 and 1-2 kSPS are good starting settings.

### EEG (brain), referential

- Connect the scalp electrodes to the P pins only (CH1 P to CH8 P).
- Connect the reference electrode (earlobe or mastoid) to J4 REF. In firmware, turn on SRB1 so REF goes to every channel's negative input.
- Connect a bias electrode (the other earlobe or mastoid) to J4 BIAS.
- Gain 24 and 250 SPS are good starting settings.

### EEG, bipolar (sequential)

- Connect neighboring scalp electrodes to CHx P and CHx N, plus a bias electrode on J4 BIAS.

J4 GND is only meant for cable shields. Use BIAS as the body reference, because BIAS is current limited and GND isn't.

## microSD

The card goes in from the bottom edge with the contacts facing the board. It sticks out about 3.5 mm so you can grab it to pull it out.

## Mounting

There are five M3 holes. The top right one (H3) is right next to the ESP32 antenna, so use a nylon screw and standoff there. Metal hardware in that spot cuts down the wireless range. Hole positions are in [pinout.md](pinout.md#mounting-holes).
