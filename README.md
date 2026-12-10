# 💡 Arduino LED Buttons: 3 Push Buttons Controlling 3 LEDs

Each of three push buttons controls its own LED. Pressing a button turns its LED on for 3 seconds.

![Circuit](circuit.png)

## Components

- Arduino board
- 3 × LEDs with current-limiting resistors
- 3 × push buttons with pull-down resistors
- Breadboard and jumper wires

## Wiring

| Button pin (input) | LED pin (output) |
|---|---|
| D7 | D13 |
| D4 | D12 |
| D2 | D8 |

## How it works

`loop()` reads the three buttons in order. When one reads `HIGH`, the matching LED turns on for 3 seconds and then off. When no button is pressed, all LEDs stay off.

## Run it

1. Open `Arduino-LED.ino` in the Arduino IDE (or paste it into Tinkercad Circuits).
2. Select your board and port.
3. Click **Upload**.

## What I learned

Digital input and output, reading buttons, and simple control flow on a microcontroller.
