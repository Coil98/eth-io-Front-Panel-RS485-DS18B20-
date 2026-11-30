# ESPHome

Example config: [`esphome/eth-io-panel.yaml`](../esphome/eth-io-panel.yaml).
It passes `esphome config` on **ESPHome 2026.11.1**.

It includes:
- Ethernet (LAN8720) and the STATUS LED
- 16 inputs and 16 outputs on the MCP23017s, with the correct (non-sequential) pin mapping
- 2 S0 pulse inputs with power (W) and energy (kWh)
- 2 PWM outputs as dimmable lights
- DS18B20 on `TEMP`
- UART2 for RS485, with a commented Modbus template

The original upstream config is still at [`esphome.yaml`](../esphome.yaml), for the v2/v3 boards.

## Using it

1. Copy the file to your ESPHome folder and change `name` / `friendly_name` under `substitutions`.
2. Add `api_key` to your ESPHome `secrets.yaml`.
3. Set the MCP23017 addresses to match the SJ1–SJ6 solder jumpers.
4. Set `power_pin` to match SJ9.
5. Set a fixed IP (`manual_ip`), or give the device a DHCP reservation in your router.

## Things to know

- **Strapping-pin warnings** for GPIO0, 2, 5, 12 and 15 are expected. The board is designed around them. Don't fit extra pull-ups or pull-downs on these pins.
- **GPIO12** must be low at boot. If the board won't boot with Ethernet, check SJ9 and R51.
- The **UART0 logger is off** (`baud_rate: 0`), so logs only appear over the network.
- For **daisy-chained boards**, uncomment `out_hub2` / `in_hub2` and duplicate the input/output blocks with the new hub IDs.

## Reference unit "TEST" (ukinis1)

The working unit in Home Assistant is `ukinis1` (config `ios.yaml`). It shows 32 inputs, 32 outputs, 2 PWM, SO3/SO4 and `temp1`, so it is two boards.

> **TODO:** compare `ios.yaml` with this example and copy over anything that's confirmed working.
> **TODO:** the unit went offline on 2026-11-29 at 19:40; Home Assistant had seen it at three different IPs (.27, .40, .53). Check the network/IP setup.
