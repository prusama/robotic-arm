# Architecture

The planned dependency direction is:

1. Application wiring and control loop
2. Hardware-independent motion, joint, command, and safety modules
3. Driver interfaces
4. AVR-specific platform implementation

Higher layers must not include AVR headers or access registers directly.

The servo interface will use logical channel identifiers so that a future
implementation can move from ATmega328P Timer1 outputs to an external PWM
controller or a different MCU without rewriting motion logic.
