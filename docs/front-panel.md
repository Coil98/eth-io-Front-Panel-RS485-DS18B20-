# Front LED panel (ETHIOLED)

Source: `hw/ETH_IO(RS485-DS18B20-Panel)/ETHIOLED.sch`.

The front panel is a separate PCB that sits behind a black PCB faceplate in the DIN-rail case.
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

![LED board](../images/panel/led_board_top.jpg)
![LED board, angled](../images/panel/led_board_angle.jpg)

## Faceplate

The faceplate is a bare PCB with labels and holes for the LEDs. It goes over the LED board.

![Faceplate](../images/panel/faceplate.jpg)
![Assembly with faceplate](../images/panel/assembly_with_faceplate.jpg)

## Assembly

1. Fit both FFC cables to X1/X2 on the main board, contacts facing the board. **TODO:** confirm the orientation.
2. Route the cables up and connect them to X1/X2 on the LED board.
3. Fit the faceplate and close the case.

![LEDs lit during test](../images/panel/panel_leds_lit.jpg)

> **TODO:** cable length and part number, a photo of the cable routing in the case, and the case model.
