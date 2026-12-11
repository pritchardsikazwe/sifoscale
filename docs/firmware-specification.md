# Firmware Specification — Draft

## Responsibilities
Sensor/ADC driver; measurement acquisition; filtering and stability status; zero/tare state; range-state reporting; overload/underload and sensor fault detection; versioned protocol; watchdog and fault recovery; protected diagnostics; audit records.

## Safety properties
1. Android cannot submit a weight value to the metrology controller.
2. Distinguish raw, filtered, stable, invalid and faulted states.
3. Invalid or unstable readings cannot authorize print or sale.
4. Power loss must not silently alter protected settings.
5. Calibration parameters are not exposed through ordinary application APIs.
6. Firmware identity and version are queryable.
7. Simulator and unit tests do not establish legal-for-trade accuracy.

## Range handling
The requested 6 kg / 15 kg dual-range target is provisional. Implement range reporting only after the approved instrument design and ZMA requirements establish transition, minimum capacity and interval behavior. Do not hard-code an unverified transition as a certified rule.

## Development sequence
Start with a hardware-independent simulator and protocol tests. Add the physical ADC driver only after exact hardware selection and review. Keep hardware-in-the-loop tests separate from simulator tests.

## Calibration
Calibration workflow is intentionally unspecified pending ZMA consultation. Do not implement field calibration, remote calibration or user-editable zero/span constants in this initial scaffold.
