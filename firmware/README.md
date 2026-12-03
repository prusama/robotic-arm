# Firmware

This is a bare-C PlatformIO project. It deliberately does not select an Arduino
or other application framework.

The `atmega328p` environment builds AVR application code, modules, drivers, and
the AVR platform adapter. The `native` environment substitutes native platform
fakes so hardware-independent behavior can be tested on the development PC.

The project has no firmware sources yet, so a complete application build is not
expected to succeed until `src/main.c` is introduced.

The `atmega328p` environment uses an Atmel-ICE in AVR ISP mode for uploads:

```powershell
pio run -e atmega328p -t upload
```

The clock source and fuse values remain intentionally undecided. Routine uploads
must not modify fuses. Follow `../docs/programming.md` before connecting or
programming hardware.
