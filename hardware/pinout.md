# Pinout

Pin and peripheral assignments are intentionally undecided.

Record each signal, ATmega328P pin, package pin, direction, electrical level,
timer/peripheral dependency, and connector destination before implementation.

## AVR ISP programming header

The board will expose the standard keyed 2-by-3 AVR ISP assignment:

| Header pin | Signal | ATmega328P signal |
| --- | --- | --- |
| 1 | MISO | PB4 / MISO |
| 2 | VTG | Target VCC |
| 3 | SCK | PB5 / SCK |
| 4 | MOSI | PB3 / MOSI |
| 5 | RESET | PC6 / RESET |
| 6 | GND | Ground |

Physical package pin numbers will be added after the ATmega328P package is
selected. Preserve access to these signals and avoid loads that interfere with
ISP programming.
