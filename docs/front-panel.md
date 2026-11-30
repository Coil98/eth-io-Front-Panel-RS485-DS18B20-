# Front LED panel (ETHIOLED)

Source: `hw/ETH_IO(RS485-DS18B20-Panel)/ETHIOLED.sch`.

The front panel is a **single PCB**. The LEDs are **reverse-mount** parts soldered on the back, and they shine through holes in the board. The front side has the labels and acts as the faceplate of the DIN-rail case.
It shows the state of every channel without opening the cabinet.

![Panel in use](../images/panel/case_running_1.jpg)

## What it shows

| Group | LEDs |
|---|---|
| Inputs | IN1–IN16 |
| Pulse inputs | SO1, SO2 |
| Outputs | OUT1–OUT16 |
| PWM | PWM1, PWM2 |
| Status | STATUS, +3.3V, +5V |

That's 39 LEDs (LED1–LED39) in total.

## How it works

- 4 buffer ICs (2× 74HCT540 inverting, 2× 74HCT541 non-inverting) drive the LEDs, so they don't load the signals on the main board.
- Series resistors are 3.6 kΩ for the channel LEDs and 2.2 kΩ for the power/status LEDs.
- It connects to the main board with two **22-pin FFC cables** (connectors X1 and X2 on both boards).
- The panel only reads signals. No firmware or ESPHome configuration is needed for it.

![Back side with reverse-mount LEDs](../images/panel/panel_back.jpg)
![Back side, angled](../images/panel/panel_back_angle.jpg)

## Front side

The front of the same PCB has the channel labels. Each LED shows through its own hole, so no separate faceplate or light guides are needed.

![Front side of the panel](../images/panel/panel_front.jpg)
![Panel mounted on the main board](../images/panel/assembly_with_panel.jpg)

## Assembly

1. Fit both FFC cables to X1/X2 on the main board, contacts facing the board. **TODO:** confirm the orientation.
2. Route the cables up and connect them to X1/X2 on the back of the panel.
3. Fit the panel in the case front (labels facing out) and close the case.

![LEDs lit during test](../images/panel/panel_leds_lit.jpg)

> **TODO:** cable length and part number, a photo of the cable routing in the case, and the case model.
