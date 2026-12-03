# Power Budget

The power design is intentionally undecided.

Document the following before connecting servos:

- Servo supply voltage, continuous current, peak current, and safety margin
- Logic supply source and regulator limits
- Grounding and connector current ratings
- Bulk and local decoupling
- Reverse-polarity and overcurrent protection
- Servo power isolation or emergency-disable mechanism

MG996R servos must not be powered through the ATmega development board's logic
regulator. Logic and servo supplies require a common reference ground.
