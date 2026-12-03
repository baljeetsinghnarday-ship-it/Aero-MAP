# Aero-MAP BOM — information still needed

The repository contains a consolidated working BOM at [aeromap-master-bom.csv](./aeromap-master-bom.csv). This checklist records unresolved information; do not treat proposed or legacy parts as confirmed purchases.

## High priority — resolve before finalizing the electrical BOM

1. **Battery:** Confirm the actual 4S LiPo model, capacity (mAh), discharge rating (C), connector, dimensions and mass. The older estimate lists a 3S 11.1 V 5200 mAh pack, so the source files conflict.
2. **Motors and propellers:** Confirm whether the final build still uses four A2212 1000 KV motors and 1045 propellers, or provide the exact final part numbers.
3. **ESC architecture:** Confirm whether the four ESCs are separate modules or integrated into a custom ESC PCB. The older estimate lists four SimonK 30 A ESCs, but the project description also mentions custom ESC/FC electronics.
4. **Flight-controller PCB revision:** Is the uploaded STM32H743VIT6 board BOM current or an early design? Confirm board revision and whether the two MPU6500 devices are intentional.
5. **ESC PCB files:** If the ESC power stages are on a separate board, provide that board's BOM/schematic; the uploaded component list appears to cover the flight-controller board.
6. **Phone payload:** Confirm the phone model and mounted mass. Earlier project notes refer to a Samsung Galaxy A21s at about 192 g; confirm or correct it.

## Medium priority — complete the full build cost

7. **Tinkercad attribution:** Supply the public model URL and creator name; identify which airframe parts are reused and which are your modifications.
8. **Camera switching:** List the cameras, switching hardware, interface, cables and connectors, and clarify whether the phone cameras are used directly.
9. **PCB fabrication:** Board manufacturer, layer count, thickness, copper weight, finish, quantity, assembly preference, and whether shipping/import duties should be included.
10. **Mechanical hardware:** Mounts, vibration isolation, fasteners, wire lengths/gauges, connector quantities and actual 3D-print material used.
11. **Charger:** The selected candidate is the **IMAX B4 Compact 35W 4A Automatic Balance Charger (2–4S LiPo)**. The user supplied an original price of USD 93.51; current price and supplier are unconfirmed. This is a BOM candidate, not a compatibility or safety approval. Have a qualified adult/electronics supervisor review the exact manufacturer documentation and the complete battery/charger system before use. The legacy IMAX B3 Pro 2S/3S entry has been superseded.
12. **Pricing scope:** Should the BOM include only items still to buy, or also already-owned, fabricated, donated and in-stock items? Confirm INR as the pricing currency and preferred suppliers.
13. **Procurement state:** Mark each line planned, ordered, received, assembled or tested, with the quantity already on hand.

## Known conflicts to keep visible

- **Battery:** project description says 4S; legacy estimate prices a 3S stand-in.
- **Charger:** the legacy IMAX B3 Pro 2S/3S estimate is superseded by the user-selected IMAX B4 Compact 35W 4A (2–4S) candidate; final system compatibility and safety review remain pending.
- **ESCs:** legacy discrete SimonK ESCs vs. stated custom ESC/FC work.
- **FC PCB:** source filename calls it an early board; current revision is unconfirmed.
- **Frame:** starting design is a public Tinkercad reference; add creator/model attribution when supplied.

## Source files

This checklist and CSV were assembled from the two spreadsheets supplied for Aero-MAP. Prices, stock and electrical compatibility have not been independently revalidated.