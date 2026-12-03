# Hardware Bring-up Checklist

Complete and expand this checklist before applying power:

- Verify the schematic against component datasheets.
- Inspect polarity and continuity with power disconnected.
- Set a current-limited logic supply and test without servos.
- Verify clock, reset, programming, and supply voltages.
- Verify the keyed ISP header orientation and VTG connection.
- Power the target externally; do not expect Atmel-ICE to power it.
- Read the ATmega328P device signature before the first flash write.
- Upload and verify a non-motion test image before connecting servos.
- Test one unloaded servo using a separate current-limited servo supply.
- Confirm common ground and signal voltage compatibility.
- Measure pulse timing before attaching mechanical loads.
- Verify configured limits and safe reset behavior.
- Add the second servo only after the first channel passes.
