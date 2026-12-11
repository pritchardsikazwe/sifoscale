# Product Requirements — Prototype 001

## Product intent
Develop an original Sifonet electronic price-computing scale platform. Prototype 001 is for engineering evaluation only.

## Target configuration
| Requirement | Target |
|---|---|
| Maximum capacity | 15 kg |
| Intended intervals | 0–6 kg: 2 g; above 6–15 kg: 5 g |
| Operator interface | Physical keypad and LCD |
| Customer interface | Pole-mounted customer display |
| Printing | Integrated thermal label printer |
| Compute architecture | Android host plus dedicated weighing controller |
| POS integration | SifoBooks adapter |
| Data mode | Offline-first with optional cloud synchronization |

The interval configuration is a product target only. Final minimum capacity, range changeover, permissible errors, divisions, markings and approval conditions must be determined with ZMA and applicable standards before trade use.

## Users
Cashier/operator, supervisor, service technician, factory calibration technician and system administrator.

## Functional requirements
1. Acquire sensor data on the dedicated weighing controller.
2. Publish measurement and stability state to Android.
3. Support zero and tare through controlled controller commands.
4. Detect overload, underload, sensor faults and controller faults.
5. Prevent printing for unstable, invalid or faulted readings.
6. Keep operator and customer displays consistent.
7. Manage product PLUs, descriptions, unit prices and label templates on Android.
8. Support offline product lookup and local transaction preparation.
9. Synchronize permitted business data with SifoBooks.
10. Separate metrology configuration from ordinary POS settings.

## Safety boundary
NOT FOR TRADE USE. Do not use prototype readings in a live commercial transaction. Obtain ZMA guidance on type approval, verification, sealing, software controls, markings and documentation.
