# Agent Instructions

## Project boundaries

- The production firmware is bare C targeting the ATmega328P.
- Do not introduce Arduino framework dependencies or C++.
- Keep hardware-independent logic separate from AVR register access.
- Only low-level drivers and `firmware/platform/avr/` may include AVR headers.

## Safety and correctness

- Never invent electrical characteristics; use the stored component datasheets.
- Every movement command must pass through configured mechanical limits.
- Startup, reset, and communication loss must not cause uncontrolled movement.
- Do not change pin or timer assignments without updating the hardware documents.
- Do not add or execute fuse writes without documented values and explicit review.
- Routine programming must write application flash only.
- Hardware-dependent changes must include a bench-test procedure.

## C conventions

- Use C11/GNU11 and fixed-width integer types.
- Include units in names, for example `_us`, `_ms`, `_deg`, and `_hz`.
- Use static allocation; avoid heap allocation and recursion.
- Avoid floating point and blocking delays in real-time control paths.
- Keep interrupt service routines short.
- Treat shared ISR state carefully and make multi-byte access atomic where needed.
- Return explicit status values for operations that can fail.

## Verification

- Hardware-independent modules must compile and run under the native test target.
- Build the AVR target with warnings enabled before considering a change complete.
- Test boundary values, invalid input, overflow, and safety-state transitions.
- Keep generated files and build artifacts out of version control.
