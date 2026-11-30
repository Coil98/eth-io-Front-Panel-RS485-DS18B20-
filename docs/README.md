# ETH IO – Front Panel / RS485 / DS18B20 edition

Documentation for this fork of [pilotak/eth-io](https://github.com/pilotak/eth-io).
The original board documentation lives in the [upstream wiki](https://github.com/pilotak/eth-io/wiki);
these pages cover what is different in this version.

> 🚧 **Work in progress.** Sections marked **TODO** still need to be confirmed on real hardware.

## Pages

| Page | What's in it |
|---|---|
| [Hardware overview](hardware.md) | Main board, ESP32 pin map, terminals, solder jumpers |
| [Front LED panel](front-panel.md) | ETHIOLED board, LED layout, FFC cables, faceplate |
| [RS485 & DS18B20](rs485-ds18b20.md) | Wiring and setup of the new interfaces |
| [ESPHome](esphome.md) | Example configuration and notes |

## What's new compared to upstream v3

- **DIN-rail case** with a **front LED panel** showing every input, output, pulse input, PWM channel and power rail.
- **RS485** via a plug-in TTL→RS485 module (UART2), routed to the `+A` / `-B` terminals.
- **DS18B20 / 1-Wire** temperature input on the `TEMP` terminal.
- Signals to the LED panel go over two **22-pin FFC** cables (X1, X2).

![Assembled unit](../images/panel/case_running_2.jpg)

## Hardware files

| Folder | Content |
|---|---|
| `hw/ETH_IO(RS485-DS18B20-Panel)/` | Main board (`ETH-IO(RS485-DS18B20-Panel).sch/.brd`) and LED panel (`ETHIOLED.sch/.brd`), Gerber ZIPs |
| `hw/v3/`, `hw/v2/` | Original upstream boards |
