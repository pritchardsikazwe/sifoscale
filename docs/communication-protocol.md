# Controller Communication Protocol — Draft v0.1

## Transport
Initial development target: UART between MET-001 and Android through a suitable interface. Electrical levels, isolation, baud rate and connector are TBD pending hardware selection.

## Simulator framing
Use newline-delimited UTF-8 JSON for simulator bring-up only. Production embedded transport may use bounded binary or framed messages after robustness and timing review.

## Example simulator event
{
  "protocol_version": 1,
  "device_id": "SS001-DEV-0001",
  "message_type": "measurement",
  "sequence": 42,
  "measurement": {
    "gross_g": null,
    "tare_g": null,
    "net_g": null,
    "unit": "g",
    "range_id": "UNCONFIGURED",
    "stability": "INVALID",
    "valid": false
  },
  "faults": ["SIMULATOR_NOT_CALIBRATED"],
  "firmware_version": "0.1.0-dev"
}

Null values and INVALID state are deliberate defaults. Never substitute simulated values into a live sale.

## Required message types
hello (protocol and firmware identity); status (health and faults); measurement (measurement state); command_result (accepted/rejected command); diagnostic (non-sensitive diagnostics).

## Validation
Android validates protocol version, device identity, sequence, field types, range state, validity and fault list. Unknown versions and malformed messages fail closed. Never infer a valid weight from a missing or malformed message.
