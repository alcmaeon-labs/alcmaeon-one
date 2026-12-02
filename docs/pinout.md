# Pinout (rev 1.0)

Pin 1 on every header is the square pad.

## J3: Electrodes CH1 to CH8

2x8 header, 2.54 mm pitch, right angle. Odd pins are the positive (P) inputs and even pins are the negative (N) inputs.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | CH1 P | 2 | CH1 N |
| 3 | CH2 P | 4 | CH2 N |
| 5 | CH3 P | 6 | CH3 N |
| 7 | CH4 P | 8 | CH4 N |
| 9 | CH5 P | 10 | CH5 N |
| 11 | CH6 P | 12 | CH6 N |
| 13 | CH7 P | 14 | CH7 N |
| 15 | CH8 P | 16 | CH8 N |

## J4: Reference and bias

1x4 header, 2.54 mm pitch, right angle.

| Pin | Silkscreen | Signal |
|---|---|---|
| 1 | REF | ADS1299 SRB1 (common reference for referential EEG) |
| 2 | SRB2 | ADS1299 SRB2 |
| 3 | BIAS | Bias drive (driven right leg) through 330 kΩ |
| 4 | GND | Board ground, only for cable shields (use BIAS as the body reference) |

## J5: Expansion

1x8 header, 2.54 mm pitch, vertical.

| Pin | Signal | ESP32-S3 |
|---|---|---|
| 1 | 3V3 | +3.3 V supply |
| 2 | IO5 | GPIO5 |
| 3 | IO6 | GPIO6 |
| 4 | IO7 | GPIO7 |
| 5 | IO8 | GPIO8 |
| 6 | TX | U0TXD |
| 7 | RX | U0RXD |
| 8 | GND | Ground |

3.3 V logic only.

## J6: Daisy-chain header

2x8 header, 2.54 mm pitch, vertical.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | +2.5 V | 2 | -2.5 V |
| 3 | DVDD | 4 | GND |
| 5 | ADS_SCLK | 6 | GND |
| 7 | ADS_DIN | 8 | ADS_DOUT (shared by both chips) |
| 9 | ADS_CS (this board's chip) | 10 | ADS_CLK |
| 11 | ADS_START | 12 | ADS_RESET |
| 13 | DAISY_CS (IO18, second chip's chip select) | 14 | SRB2 |
| 15 | BIAS_OUT | 16 | SRB1 |

The second board runs off this board's ±2.5 V and DVDD and doesn't have its own regulators. Keep its +2.5 V decoupling at about 5 µF or less, because the LP5907 is only specified for up to 10 µF.

On the second board, tie CLKSEL low (it uses this board's clock), pull PWDN high, tie DAISY_IN to ground and leave DRDY unconnected. Leave its own bias output unused so only this board drives BIAS.

## J2: Battery

JST-PH 2.0 mm, 2 pins, side entry.

| Pin | Signal |
|---|---|
| 1 (+) | Battery + |
| 2 (-) | Battery - (ground) |

JST-PH battery wiring isn't standardized, so check your battery's polarity against the + and - marks on the board before you plug it in. Rev 1.0 has reverse-polarity protection, but I wouldn't rely on it.

## J1: USB-C

USB 2.0 only: power plus the ESP32-S3's native USB (programming and serial). The CC pins have 5.1 kΩ pull-downs, so the board just asks for plain 5 V.

## J7: microSD

Push-pull socket. The card sticks out about 3.5 mm past the board edge.

| Card signal | ESP32-S3 |
|---|---|
| CLK | IO48 (through 33 Ω) |
| CMD | IO38 |
| DAT0 | IO47 |
| DAT1 | IO21 |
| DAT2 | IO40 |
| DAT3 / CD | IO39 |
| Card detect switch | IO41 (switch to GND, use the internal pull-up) |

## Switches, buttons and LEDs

| Part | Function |
|---|---|
| SW1 (slide, right edge) | Power. Slide it toward ON (down, toward the bottom edge) to turn the board on. |
| SW2 RESET | Resets the ESP32-S3 (EN) |
| SW3 BOOT | IO0. Hold BOOT and tap RESET to get into download (flashing) mode. |
| D2 red "CHG" | On while the battery charges, off when it's full. Flickers if USB is connected with no battery. |
| D3 green "P" | Power on (+3.3 V present) |
| D4 blue "S" | Status, controlled by firmware (IO4, active high) |

## ESP32-S3 pin map

| ESP32-S3 | Signal | Goes to |
|---|---|---|
| IO9 | ADS_DRDY | ADS1299 DRDY (falling edge = new sample) |
| IO10 | ADS_CS | ADS1299 chip select (pulled up) |
| IO11 | SPI MOSI | ADS1299 DIN (through 33 Ω) |
| IO12 | SPI SCLK | ADS1299 SCLK (through 33 Ω) |
| IO13 | SPI MISO | ADS1299 DOUT (through 33 Ω) |
| IO14 | ADS_START | ADS1299 START (pulled down) |
| IO15 | ADS_RESET | ADS1299 RESET (pulled down, so it's held in reset at power-up) |
| IO16 | ADS_PWDN | ADS1299 PWDN (pulled down) |
| IO17 | ADS_CLK | ADS1299 CLK (optional, keep it as an input) |
| IO18 | DAISY_CS | Second ADS1299's chip select on J6 (pulled up) |
| IO1 | VBAT_SENSE | VSW / 2 (ADC1) |
| IO2 | VBUS_SENSE | 0.6 x VBUS, high = USB connected |
| IO4 | LED_USER | Blue status LED |
| IO5-IO8 | EXP_IO5-8 | J5 expansion |
| TXD0 / RXD0 | UART_TX / UART_RX | J5 expansion |
| IO19 / IO20 | USB D- / D+ | USB-C (native USB) |
| IO38-IO41, IO47, IO48, IO21 | SD bus | microSD (see above) |
| EN | ESP_EN | RESET button + 10 kΩ / 1 µF |
| IO0 | ESP_BOOT | BOOT button + 10 kΩ pull-up |

IO35-IO37 are taken by the module's internal PSRAM. IO3, IO45 and IO46 are strapping pins and are left unconnected.

ADS1299 SPI is mode 1 (CPOL = 0, CPHA = 1). SCLK can go up to 20 MHz, but 4-8 MHz is plenty. Each DRDY gives you 27 bytes: a 24-bit status word plus 8 x 24-bit samples.

## Test pads (bottom side)

| Pad | Signal | Pad | Signal |
|---|---|---|---|
| TP1 | VBUS | TP8 | +2.5 V |
| TP2 | +BATT | TP9 | VNEG (charge pump output) |
| TP3 | VSYS | TP10 | ADS_DRDY |
| TP4 | VSW | TP11 | ADS_SCLK |
| TP5 | +3.3 V | TP12 | ADS_DOUT |
| TP6 | DVDD | TP13 | -2.5 V |
| TP7 | GND | TP14 | GND |

## Mounting holes

Five M3 holes (3.2 mm). Positions are measured from the top-left corner, looking at the top side.

| Hole | X (mm) | Y (mm) | Note |
|---|---|---|---|
| H1 | 3.5 | 3.5 | |
| H5 | 30.3 | 3.5 | |
| H3 | 76.5 | 3.5 | Next to the ESP32 antenna, nylon screw and standoff only |
| H2 | 3.5 | 54.5 | |
| H4 | 76.5 | 54.5 | |
