# Open Vehicle Deck Fire Data (OVDF)

An open data format for fire safety sensor readings on ships' vehicle decks.

## Why this exists

Fires on car carriers and ro-ro ships are among the hardest fires at sea to detect and fight. The Felicity Ace (2022) and the Fremantle Highway (2023) each burned with thousands of vehicles on board, and electric vehicles add the risk of thermal runaway.

Every fire detection system on vehicle decks today records data in its own closed format. Shipowners, ports, classification societies and investigators cannot easily compare readings across systems, share incident data, or study fires after the fact.

OVDF is a simple, open, vendor-neutral format for recording vehicle-deck sensor data, so any system can export it and anyone can read it.

## What OVDF defines

- A common structure for sensor readings: time, location on deck, sensor type, measurement and unit
- A standard way to describe deck layout and sensor positions
- Data quality flags
- Rules for anonymising vessel and cargo information so data can be shared safely

OVDF defines **how data is recorded and shared only**. It does not include detection methods, alarm thresholds or hardware designs.

## Repository contents

- `SPEC.md`: the draft specification
- `examples/`: sample files in JSON and CSV

## Status

Early draft (v0.1). Feedback from ship operators, fire safety engineers, classification societies and researchers is welcome. Open an issue to comment on the specification.

## License

- Specification (`SPEC.md`, `README.md`): CC BY 4.0
- Example files (`examples/`): Apache License 2.0
