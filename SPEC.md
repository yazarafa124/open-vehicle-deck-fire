# OVDF Specification, draft v0.1

Status: early draft, subject to change.

## 1. Scope

OVDF defines a vendor-neutral format for recording sensor readings from fire safety systems on the vehicle decks of ships (car carriers, ro-ro and ro-pax vessels).

OVDF covers how readings are structured, labelled and shared. It does not define detection methods, alarm logic, thresholds or sensor hardware.

## 2. Reading record

Each sensor reading is one record with the following fields.

| Field | Type | Required | Description |
|---|---|---|---|
| `timestamp` | string | yes | Time of the reading, UTC, ISO 8601 (e.g. `2026-12-20T11:58:00Z`) |
| `vessel_ref` | string | yes | Anonymised vessel identifier (see section 5) |
| `deck` | string | yes | Deck identifier as used on board (e.g. `D5`) |
| `zone` | string | no | Fire zone or section identifier |
| `position` | object | no | Location on the deck: `{ "frame": number }` or `{ "x_m": number, "y_m": number }` |
| `sensor_id` | string | yes | Identifier of the sensor, unique within the vessel |
| `sensor_type` | string | yes | One of: `temperature`, `gas`, `smoke`, `flame`, `humidity`, `other` |
| `quantity` | string | no | What is measured, for gas sensors (e.g. `CO`, `H2`, `VOC`) |
| `value` | number | yes | The measured value |
| `unit` | string | yes | Unit of `value` (e.g. `degC`, `ppm`, `percent_obscuration_per_m`) |
| `quality_flag` | string | yes | One of: `ok`, `suspect`, `fault` |
| `source_system` | string | no | Name or type of the system that produced the reading |

## 3. Deck layout description

A deck layout file describes each deck and the position of each sensor, so readings can be placed on the deck plan.

| Field | Type | Description |
|---|---|---|
| `vessel_ref` | string | Anonymised vessel identifier |
| `deck` | string | Deck identifier |
| `length_m`, `width_m` | number | Approximate deck dimensions |
| `sensors` | array | List of `{ sensor_id, sensor_type, position }` |

## 4. File formats

OVDF data may be stored as:

- **JSON**: an array of reading records
- **CSV**: one reading per row, with the field names from section 2 as column headers. `position` is split into `position_frame` or `position_x_m` and `position_y_m`.

## 5. Anonymisation for sharing

Before OVDF data is shared outside the vessel operator:

- `vessel_ref` must not contain the ship's name, IMO number or call sign
- No cargo owner, consignee or vehicle identification data may be included
- Timestamps may be shifted by a constant offset if the voyage date is sensitive. If so, this must be stated alongside the data.

## 6. Versioning

Each dataset should state the OVDF version it follows (e.g. `ovdf_version: "0.1"`).

## 7. Open questions

- Standard units for each sensor type
- How to represent sensor faults and maintenance events
- How to describe multi-deck spaces and ramps

Comments are welcome via issues.
