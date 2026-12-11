# SifoScale Prototype 001

Sifonet Technologies Ltd engineering project for an original 15 kg dual-range price-computing scale.

## Target configuration
- Capacity: 15 kg
- Intended intervals: 0–6 kg at 2 g; above 6–15 kg at 5 g
- Physical operator keypad and LCD
- Customer pole display
- Integrated thermal label printer
- Android host plus dedicated weighing controller
- Offline-first application and SifoBooks POS adapter

IMPORTANT: NOT FOR TRADE USE. This repository is an engineering prototype plan and software scaffold. No instrument is approved, verified, calibrated or certified for commercial weighing. Do not use prototype readings to determine prices or quantities in trade. Obtain written ZMA guidance and complete all applicable approval and verification before trade use.

## Architecture
The dedicated metrology controller is the sole authority for measurement data. Android may display and consume controller-issued readings but must never invent, adjust or override measured weight. See docs/architecture.md.

## Development stages
1. Requirements and ZMA engagement
2. Load-cell bench evaluation with traceable reference weights
3. Controller firmware and simulator
4. PCB and mechanical design review
5. Android application and peripherals
6. SifoBooks integration
7. Verification, ZMA evaluation and controlled pilot

## Repository rules
- main is the reviewed integration branch; use feature branches and pull requests.
- Keep hardware revisions and firmware releases traceable.
- Never commit credentials, private keys or customer data.
- Never describe an engineering build as approved or trade-ready.
- Do not connect experimental measurement firmware to live checkout.

Status: repository scaffold initialized; no production hardware design released.
