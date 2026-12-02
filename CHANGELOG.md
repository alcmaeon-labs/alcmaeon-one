# Changelog

## Rev 1.0 (November 2026)

Rev 1.0 keeps the rev 0.7 circuit, which works on the bench, and adds the changes below. I redid the PCB layout from scratch.

| Change | Parts | Why |
|---|---|---|
| Battery reverse-polarity protection | Q2 (P-MOSFET) | A battery plugged in backwards can't damage the charger or regulators anymore. Charging still works through the MOSFET. |
| ESD protection on the electrodes | U9-U13 (TPD4E1B06) | Static from the electrode leads gets clamped at the header instead of going into the ADS1299. |
| Power switch drives a MOSFET | Q3, R63 | The slide switch now only switches Q3's gate. On rev 0.7 it carried the full load current, and the radio bursts went over its rating. |
| microSD slot | J7, R58-R62, R65, C67, C68 | Record sessions without a computer. |
| Daisy-chain header | J6, R64, R57 | A second ADS1299 board can stack on for 16 channels. Each chip has its own chip select, so all 16 channels can be set up independently. |
| USB fuse raised to 750 mA | F1 | Leaves headroom for microSD writes plus battery charging. |
| Charge current lowered to ~195 mA | R4 = 5.1 kΩ | Easier on small batteries and on the USB power budget. |
| New layout, 80 x 58 mm, 4 layers | whole board | Each function has its own area. Analog inputs on the left, radio and digital on the right. |

## Rev 0.7 (November 2026)

First prototype, built by JLCPCB. Bring-up results are in [docs/test-results.md](docs/test-results.md).
