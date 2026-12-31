<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="BLDC Motor Driver. A three-phase inverter built from separate parts, driven by STM32 code written at register level.">
</picture>

> **Prototype.** Work stopped when a timer pin on the development board was damaged. What I learned went into my [FOC actuator driver](https://github.com/hamzava/foc-actuator-driver).

## The board

<img src="assets/bldc-photo.jpg" width="520" alt="The assembled BLDC driver board, with labels for the battery input, half-bridges, sensing network and buck converters">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stats-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stats-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats.svg" width="100%" alt="Commutation steps: 6. PWM frequency: 20 kHz. Dead time between switches: 2 µs. MOSFET half-bridges: 3.">
</picture>

## How it works

The diagram at the top shows the switching pattern. In each step one phase is driven with PWM, one is pulled low and one is left off. Moving through the six steps turns the motor.

| Step | Driven | Pulled low | Off |
|---|---|---|---|
| 1 | A | B | C |
| 2 | A | C | B |
| 3 | B | C | A |
| 4 | B | A | C |
| 5 | C | A | B |
| 6 | C | B | A |

My first version changed the timer registers one at a time, and the transitions weren't clean. The current version loads the next step into preload registers, then one timer event (COM) switches all outputs together.

## Status

- [x] Board designed in KiCad and built
- [x] Six-step pattern running on TIM1 with complementary outputs
- [x] All outputs switch at the same moment
- [ ] Sensorless control from back-EMF: prototyped, switched off in the current code

`main.c` is a bench-test build. It holds each step for a long time so the pin voltages can be measured.

## What went wrong, and what I learned

- **No oscilloscope.** I only had a multimeter, which averages PWM. I couldn't confirm dead time or rule out both switches being on together. I now treat an oscilloscope as essential for this work.
- **A damaged timer pin.** One TIM1 output on the development board shorted to 5 V, and the design needs all three channels.
- **The high-side supply misbehaved.** I isolated one half-bridge, rebuilt it separately until it worked, then applied the fix to the board.
- **Protection matters.** Gate pull-down resistors and flyback protection belong in the first design.

The full story is in the [project report](Docs/BLDC%20Project%20Report.pdf).

## Files

- [Firmware](Firmware): timer setup, commutation table and serial output
- [Hardware](Hardware): KiCad project, Gerbers and photo
- [Docs](Docs): project report, datasheets and the application notes I used
