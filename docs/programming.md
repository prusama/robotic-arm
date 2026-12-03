# Programming the ATmega328P

## Default method

Use the Atmel-ICE in AVR ISP mode for development and routine firmware uploads.
ISP programs the ATmega328P directly, does not require a bootloader, and leaves
the bootloader flash area available to the application.

PlatformIO is configured to use its `atmelice_isp` upload protocol. From the
`firmware` directory, build and upload with:

```powershell
pio run -e atmega328p -t upload
```

PlatformIO and its command-line tools must be installed before using this
command. The Atmel-ICE USB driver must also be available to the host system.

## ISP connection

Provide a keyed AVR 2-by-3 ISP header, or an equivalent Tag-Connect footprint,
with this standard assignment:

| Header pin | Signal | ATmega328P signal |
| --- | --- | --- |
| 1 | MISO | PB4 / MISO |
| 2 | VTG | Target VCC |
| 3 | SCK | PB5 / SCK |
| 4 | MOSI | PB3 / MOSI |
| 5 | RESET | PC6 / RESET |
| 6 | GND | Ground |

Confirm connector orientation against the Atmel-ICE cable documentation before
applying power.

The Atmel-ICE senses target voltage through VTG; it does not power the target.
Power the target from a current-limited logic supply. Connect both VCC and AVCC,
both ground pins, and local decoupling before attempting to program the MCU.

Disconnect or electrically isolate anything that could strongly drive MOSI,
MISO, SCK, or RESET during programming.

## Initial connection

1. Leave the servos and servo supply disconnected.
2. Inspect the board for shorts, incorrect polarity, and connector orientation.
3. Apply a current-limited target supply and verify VCC and AVCC.
4. Connect Atmel-ICE USB and the AVR ISP cable.
5. Confirm that the programmer can read the ATmega328P device signature.
6. Build and upload a minimal non-motion firmware image.
7. Verify the image before connecting actuator hardware.

An unprogrammed ATmega328P commonly starts from its internal oscillator with the
clock prescaler enabled. If initial communication fails, reduce the ISP clock.
The ISP clock must remain below one quarter of the active target clock.

## Fuse policy

Routine uploads must write application flash only. Fuse programming is a
separate, reviewed operation.

Before any fuse change:

- Record the current and proposed low, high, and extended fuse bytes.
- Decode every bit against the exact ATmega328P datasheet revision.
- Confirm that the selected clock source is physically present.
- Confirm that ISP and RESET remain enabled.
- Document a recovery procedure.

Do not run PlatformIO's `fuses` target until project-specific fuse values have
been reviewed and recorded. In particular, do not disable SPI programming or
repurpose RESET. A clock-source mistake can make the MCU appear unresponsive
until a suitable external clock is supplied.

## Debugging

The ATmega328P supports debugWIRE rather than JTAG. Atmel-ICE can be used with
debugWIRE later, but enabling and disabling debugWIRE affects the RESET pin and
requires a deliberate workflow. Use ISP for routine programming until an
explicit debug procedure is added.
