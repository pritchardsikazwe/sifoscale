# System Architecture

## Metrology controller (MET-001)
Owns sensor interface, ADC acquisition, measurement processing, stability assessment, zero/tare state, overload/fault detection and protected metrology configuration. It is the sole authority for measurement data.

## Android host
Owns operator workflows, product PLUs, pricing, label layout, peripheral experience, local business database, diagnostics and SifoBooks connectivity. Android must not calculate, fabricate, adjust or override measured weight.

## Peripheral subsystem
Includes operator LCD/keypad, customer pole display and thermal label printer. Select interfaces only after reviewing exact component datasheets and vendor integration documents.

## Cloud and POS integration
SifoBooks receives a validated measurement record through a controlled adapter. Cloud synchronization must not change metrology parameters or rewrite measurement records.

## Data flow
1. Sensor bridge to analogue front end/ADC to metrology MCU.
2. Firmware performs measurement processing and fault assessment.
3. Controller sends a versioned protocol message to Android.
4. Android validates message structure and controller identity.
5. Operator selects product and completes permitted workflow.
6. Printing is blocked for unstable, invalid or faulted readings.
7. SifoBooks adapter receives the controller-issued measurement record.

## Trust boundaries
Android and cloud services are untrusted for measurement truth. Peripheral communication failures must fail safely. Calibration access requires controlled authorization and regulatory compliance. Remote calibration is disabled in Prototype 001.

All interfaces are provisional pending component selection, electrical review, bench testing and regulatory consultation.
