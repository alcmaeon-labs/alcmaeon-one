# Test results

Everything on this page was measured on the rev 0.7 prototype, the first board, built by JLCPCB and tested in November 2026 with bring-up firmware. Rev 1.0 keeps the same analog circuit and adds protection and features (see the [changelog](../CHANGELOG.md)). I'll add rev 1.0 results once those boards are built.

## Power and ID (on USB)

| Check | Measured | Expected |
|---|---|---|
| USB VBUS | 4.99 V | ~5 V |
| System rail on USB (VSW) | 4.65-4.70 V | ~4.7 V (VBUS minus the Schottky diode drop) |
| ADS1299 ID register | 0x3E | 0x3E (ADS1299, 8 channels) |
| SPI write / read back | Pass | |
| DVDD | 3.303 V | 3.30 V |
| AVDD - AVSS, measured internally by the ADS1299 | 5.02 V | 5.00 V |
| ADS1299 die temperature | 29.7 °C | a few °C above room temperature |

## Internal test signal (~1 Hz square wave, gain 1)

| CH1 | CH2 | CH3 | CH4 | CH5 | CH6 | CH7 | CH8 |
|---|---|---|---|---|---|---|---|
| 3.750 mV | 3.751 | 3.752 | 3.751 | 3.749 | 3.750 | 3.751 | 3.751 |

All 8 channels are within 0.1% of each other. 3.75 mV peak-to-peak is exactly 2 x 4.5 V / 2400, which confirms the internal 4.5 V reference.

## Noise floor

Inputs shorted inside the ADS1299, gain 24, 250 SPS, 1000 samples per channel, board on USB from a PC:

| Channel | µVrms | µVpp |
|---|---|---|
| 1 | 0.133 | 0.92 |
| 2 | 0.140 | 0.92 |
| 3 | 0.134 | 0.72 |
| 4 | 0.134 | 0.92 |
| 5 | 0.131 | 0.85 |
| 6 | 0.138 | 0.83 |
| 7 | 0.144 | 1.01 |
| 8 | 0.133 | 0.83 |

The ADS1299 datasheet gives 0.14 µVrms / 0.98 µVpp at these settings, so every channel matches it.

I ran the same test on CH1 on battery power while streaming over Bluetooth LE and got 0.14 µVrms and 0.96-1.01 µVpp, so the radio and the power supply don't add any noise I could measure.

## Bluetooth LE streaming

| Run | Samples received | Lost |
|---|---|---|
| EMG, 1 channel at 1000 SPS, 2+ minutes | ~134,000 | 0 |
| Noise test, 250 SPS | ~6,000 | 0 |

## Forearm EMG

CH1, gain 12, 1000 SPS, shown with a 20-450 Hz band-pass and a 60 Hz notch. Two electrodes about 2 cm apart on the forearm, with the bias electrode on a bony spot.

| Condition | RMS (100 ms window) | Peaks |
|---|---|---|
| Relaxed | ~3-5 µV | ±10-20 µV |
| Steady squeeze | ~300-400 µV | ~±900 µV |
| Fast arm movements | ~1,000-1,300 µV | up to ~±2.5 mV |

No clipping (full scale at gain 12 is ±375 mV) and no visible 60 Hz hum.

## Not tested yet

- Noise through the full external input path (header, 4.99 kΩ resistors and input caps) with the inputs jumpered at the header
- Real EEG with scalp electrodes
- Battery charging over USB, and battery life while streaming
- All of the above on rev 1.0
