# Robotic Arm

Bare-metal robotic-arm firmware targeting the ATmega328P and MG996R servos.

The repository is currently a project scaffold. Firmware implementation will be
added after the hardware constraints, interfaces, and safety requirements are
defined.

## Repository layout

- `firmware/` — bare-C firmware, platform adapters, and tests
- `hardware/` — schematics, pinout, power budget, and datasheets
- `docs/` — requirements, architecture, safety, and design decisions
- `tools/` — development, flashing, calibration, and test utilities

## Intended toolchain

- AVR-GCC and AVR-LibC
- PlatformIO without the Arduino framework
- Unity for native and embedded tests
- AVRDUDE for programming
- KiCad for hardware design

See `AGENTS.md` before making implementation changes.
The default hardware programming procedure is documented in
`docs/programming.md`.