# Development Tools

Flashing, serial-console, calibration, hardware-in-the-loop, and verification
utilities will live here.

Scripts must document prerequisites and avoid embedding machine-specific paths.

Routine firmware build and upload currently use PlatformIO directly from the
`firmware` directory:

```powershell
pio run -e atmega328p -t upload
```

The configured programmer is Atmel-ICE in AVR ISP mode. See
`../docs/programming.md` for wiring, bring-up, and fuse safeguards.
