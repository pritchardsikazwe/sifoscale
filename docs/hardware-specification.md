# Hardware Specification — Draft

## Board partition
- MET-001: dedicated weighing/metrology controller.
- SYS-001: Android/peripheral interface, power distribution and I/O.

## Measurement chain
Load cell -> protected differential input -> precision ADC -> metrology MCU -> controller protocol.

Candidate parts are evaluation candidates only. No component is approved for a legal-for-trade instrument by appearing here.

## Load-cell procurement data
Obtain exact manufacturer/model, capacity, rated output, excitation limits, input/output resistance, wiring diagram, temperature specifications, creep, hysteresis, repeatability, safe/ultimate overload, mounting drawing and calibration/test certificate.

## ADC and analogue components
Obtain datasheet, reference design, noise performance, input range, reference/excitation architecture, temperature drift, layout recommendations and lifecycle status.

## Printer procurement data
Obtain exact model, print technology, media width, roll dimensions, resolution, command language, cutter/tear bar, power demand, interface, SDK/protocol and label-sensor details.

## Electrical design rules
- Separate low-level sensor analogue paths from switching regulators, motors and printer-current paths.
- Define grounding, shielding, cable routing and connector pinouts before PCB layout.
- Protect external ports against ESD and wiring faults.
- Include brownout detection and controlled reset.
- Verify pinout and voltage compatibility before connecting any load cell or printer.

## Open decisions
Load-cell geometry/capacity, ADC, MCU, Android compute module, battery, printer, display, keypad, enclosure and power architecture require engineering review.
