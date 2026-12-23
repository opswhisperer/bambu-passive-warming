# Changelog

## Unreleased

- README: H2C owners need ha-bambulab 3.0.2 or later (fan speed misread in
  older versions kept the fan from turning off). Added the CFX Design Lab logo
  and links.

## 0.1.0 (2026-12-21)

First version.

- Steps the exhaust fan through off / 10 / 20 / 30 % (configurable) to hold a
  chamber target, with hysteresis and a minimum time between changes.
- Optional `input_number` helper for the target, so it can be set from a
  dashboard; 0 switches passive warming off.
- Leaves the fan alone whenever the printer's own cooling runs it above the
  highest step.
- Only acts while a print is active; optional "turn the fan off when the print
  ends".
- Works with the printer's own exhaust fan entity from ha-bambulab.
- Tested on an H2C (firmware 01.03.00.00, ha-bambulab 2.4.1).
