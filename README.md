# Remote-Controlled Trash-Collecting Boat

**2nd place, CIJE Hackathon [Verify: 2025 or 2026]** · Built in 5 hours

A radio-controlled boat that collects floating trash (ping-pong balls) from a pool with a servo-driven scoop.

## Challenge
Build a boat that removes trash from water. Teams were ranked by how many balls they collected.

## Hardware
| Part | Role |
|---|---|
| 2× Arduino [TODO: board model] | One in the handheld transmitter, one on the boat |
| 2× nRF24L01 2.4 GHz radio modules | Wireless link (CE 7, CSN 8, address `00007`) |
| Analog joystick with push button | Driver input |
| L298N dual H-bridge | Drives two motors independently |
| 2× DC motors [TODO: type, propeller or paddle] | Propulsion and steering |
| Servo (pin A2) | Dump-truck-style scoop |
| Hull [TODO: material] and batteries [TODO] | |

## Software
- Arduino IDE, C++
- `RF24`, `SPI`, `Servo` libraries
- [`RCBoatTransmitter.ino`](RCBoatTransmitter.ino): reads the joystick and sends a command string every 100 ms
- [`RCBoatReceiver.ino`](RCBoatReceiver.ino): parses the command and drives the motors and servo

## How it works
1. The transmitter reads the joystick (0-1023). Values above 600 or below 400 count as a direction, so small stick drift sends `nothing` and the boat stops.
2. It sends one of `forward`, `back`, `left`, `right`, four diagonals, `nothing`, or `pressed`.
3. The receiver sets the L298N direction pins for each command. Left and right spin the motors in opposite directions so the boat turns in place.
4. `pressed` swings the scoop servo from 35° to 125°, holds 2 s, and returns it to 35°.

## Controls
| Joystick | Action |
|---|---|
| Up / Down | Forward / reverse |
| Left / Right | Rotate in place |
| Press | Run the scoop |

## How to run
1. Upload `RCBoatTransmitter.ino` to the controller Arduino and `RCBoatReceiver.ino` to the boat Arduino.
2. Power both. They pair on address `00007`.
3. Drive with the joystick.

## Results
Collected the second-most balls and placed 2nd.

## Status
Complete. Built for a one-day competition. The receiver does not yet handle the diagonal commands the transmitter sends.
