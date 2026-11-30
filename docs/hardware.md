# Hardware overview

Source: `hw/ETH_IO(RS485-DS18B20-Panel)/ETH-IO(RS485-DS18B20-Panel).sch`.
All pin assignments below were read from the schematic.

![Main board](../images/panel/mainboard_bare.jpg)

## Main parts

| Ref | Part | Function |
|---|---|---|
| U2 | ESP32 DevKit V1 (38-pin) | Controller |
| U3 | LAN8720 Ethernet board | Ethernet (RMII) |
| IC8 | MCP23017 | 16 outputs |
| IC9 | MCP23017 | 16 inputs |
| IC3–IC6 | TLP290-4 | Opto-isolated inputs IN1–IN16 |
| OK1, OK2 | TLP283 | Opto-isolated S0 pulse inputs |
| Q1–Q9 | BTS3410G | Protected low-side switches (OUT1–OUT16, PWM1–PWM2) |
| IC7 | P82B96 | I²C bus buffer for daisy chaining |
| SV1 | 8-pin header | TTL→RS485 module |
| X1, X2 | 22-pin FFC (Molex 52559-2290) | Cables to the front LED panel |

## ESP32 pin map

| GPIO | Function | Notes |
|---|---|---|
| GPIO0 | Ethernet REFCLK (input) | 4.7 kΩ pull-up (R50) |
| GPIO18 | Ethernet MDIO | |
| GPIO23 | Ethernet MDC | |
| GPIO19, 22, 21 | Ethernet TX0, TX1, TX_EN | RMII, fixed |
| GPIO25, 26, 27 | Ethernet RX0, RX1, CRS | RMII, fixed |
| GPIO12 or GPIO5 | Ethernet oscillator enable | Selected by **SJ9**, see below |
| GPIO5 | STATUS LED | 680 Ω (R53) |
| GPIO33 | I²C SDA | MCP23017 ×2, P82B96, front panel |
| GPIO32 | I²C SCL | |
| GPIO14 | S0 pulse input 1 (terminal `SO-1`) | TLP283, 1 kΩ pull-up |
| GPIO15 | S0 pulse input 2 (terminal `SO-2`) | TLP283, 1 kΩ pull-up |
| GPIO2 | PWM1 | |
| GPIO4 | PWM2 | |
| GPIO13 | DS18B20 / 1-Wire (terminal `TEMP`) | 4.7 kΩ pull-up (R21), 100 Ω series (R11) |
| GPIO17 | UART2 TX → RS485 module | Via SJ7/SJ8 |
| GPIO16 | UART2 RX ← RS485 module | Via SJ7/SJ8 |

## Solder jumpers

| Jumper | Purpose | Setting |
|---|---|---|
| SJ1, SJ2, SJ3 | IC8 (outputs) address A2, A1, A0 | pad 1 = GND (0), pad 3 = 3V3 (1) |
| SJ4, SJ5, SJ6 | IC9 (inputs) address A2, A1, A0 | pad 1 = GND (0), pad 3 = 3V3 (1) |
| SJ7 | RS485 module **RX** pin → GPIO17 (pad 1) or GPIO16 (pad 3) | Normally pad 1 (ESP TX → module RX) |
| SJ8 | RS485 module **TX** pin → GPIO17 (pad 1) or GPIO16 (pad 3) | Normally pad 3 (module TX → ESP RX) |
| SJ9 | Ethernet oscillator enable from GPIO5 (pad 1) or GPIO12 (pad 3) | **TODO:** confirm which one is used |

MCP23017 address = `0x20 + A2·4 + A1·2 + A0`. Every board on a daisy chain needs unique addresses.

> **TODO:** confirm the addresses used on the TEST unit (it shows 32 inputs and 32 outputs, so there are two boards).

## Terminals

Seen from the front of the case. Pin 1 is the first one in each list.

**CON3 – bus, sensors, pulse inputs, IN1–4**

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| -B | +A | GND | TEMP | 3V3 | SO-1 | SO-2 | 5V | IN1 | IN2 | IN3 | IN4 |

**CON4 – IN5–16**

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IN5 | IN6 | IN7 | IN8 | IN9 | IN10 | IN11 | IN12 | IN13 | IN14 | IN15 | IN16 |

**CON2 – daisy chain, OUT1–8**

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 5V | SDA | SCL | GND | OUT1 | OUT2 | OUT3 | OUT4 | OUT5 | OUT6 | OUT7 | OUT8 |

**CON1 – power, OUT9–16, PWM**

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| OUT9 | OUT10 | OUT11 | OUT12 | OUT13 | OUT14 | OUT15 | OUT16 | PWM1 | PWM2 | GND | VIN |

The SDA/SCL on CON2 are the **buffered** P82B96 bus, for connecting more boards. They are not the ESP32 pins directly.

## MCP23017 pin mapping

The channels are not wired in order on the expanders. ESPHome pin number = GPA0–7 → 0–7, GPB0–7 → 8–15.

| Channel | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **OUT** (IC8) | 6 | 5 | 4 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 3 | 2 | 1 | 0 | 14 | 15 |
| **IN** (IC9) | 7 | 6 | 5 | 4 | 8 | 9 | 10 | 11 | 15 | 14 | 13 | 12 | 0 | 1 | 2 | 3 |

Inputs are active-low (the optocoupler pulls to GND), so use `inverted: true` with the pull-up enabled.

![Expanders and jumpers](../images/panel/mainboard_mcp23017.jpg)
