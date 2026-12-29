# Soccer Robot

A four-wheel-drive robot that plays football, driven from a phone over WiFi. ESP32 firmware in C++ (Arduino framework, PlatformIO) with two L298N motor drivers.

Built by [Nour](https://github.com/noureldin75) and [Youssef Moussa](https://github.com/youssef-moussa-650). Original repository: [noureldin75/Soccer-Robo](https://github.com/noureldin75/Soccer-Robo). The full commit history is kept here.

## How it works

The ESP32 opens its own WiFi hotspot and runs a small web server, so no router is needed. The phone app sends one-letter commands and the firmware turns them into left and right wheel speeds.

| Command | Action |
|---|---|
| `F` / `B` | forward / backward |
| `L` / `R` | turn on the spot |
| `S` | stop |
| `H` / `G` | horn / light (logged only, no hardware yet) |

Both `/cmd?var=F` and `/F` work.

## Motor protection

- **Soft start:** speed changes in small steps, which limits current spikes.
- **Safe reversal:** the speed goes through zero, with a 20 ms brake, before the direction changes.
- **Minimum PWM:** very low duty cycles are ignored, because the motor would only buzz.
- **Watchdog:** a 500 ms timeout on motor commands inside the control loop.

**Known limit:** the last command is held until a new one arrives, so the robot does not yet stop by itself if the phone disconnects.

## Hardware

- ESP32 (38-pin development board)
- 2x L298N motor drivers, one per side
- 4x DC motors

Remove the ENA/ENB jumpers on the L298N boards, or speed control will not work.

| Motor | PWM | IN1 | IN2 | Side |
|---|---|---|---|---|
| MOT1 | 4 | 17 | 16 | Left |
| MOT2 | 21 | 18 | 19 | Left |
| MOT3 | 32 | 25 | 33 | Right |
| MOT4 | 14 | 26 | 27 | Right |

## Code

| File | Responsibility |
|---|---|
| `include/config.h` | pins, speed limits, timing |
| `src/rc.cpp` | WiFi hotspot, web server, commands |
| `src/motors.cpp` | motor control and protection |
| `test/test_motors.cpp` | motor test without WiFi |

## Build

```bash
pio run -e esp32dev -t upload       # main firmware
pio run -e test_motors -t upload    # motor test, keep the wheels off the ground
pio device monitor                  # serial output, 115200 baud
```

Change the default hotspot password in `src/rc.cpp` before using the robot.
