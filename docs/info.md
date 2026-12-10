## How it works

This combinational 2-to-1 multiplexer selects one of two digital inputs. It uses one NOT gate, two AND gates, and one OR gate. When S is low, Y follows I0. When S is high, Y follows I1. The circuit is adapted from Juan Sebastian Moya-Baquero's ICM 2026 Lab 2 Wokwi example.

## How to test

| Tiny Tapeout pin | Signal |
| --- | --- |
| ui_in[0] | I0 |
| ui_in[1] | I1 |
| ui_in[2] | S |
| uo_out[0] | Y |

Try all eight combinations of I0, I1, and S. With S held low, change I0 and verify that Y follows it regardless of I1. With S held high, change I1 and verify that Y follows it regardless of I0. No clock or external reset is required.

## External hardware

Use three switches for I0, I1, and S, and an LED with a current-limiting resistor to observe Y.
