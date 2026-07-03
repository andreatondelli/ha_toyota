# New features — andreatondelli/ha_toyota fork

This document describes the sensors and functionality added on top of the upstream `pytoyoda/ha_toyota` integration.

---

## Last trip sensor

`sensor.<you_car_alias>_last_trip` reports the distance (km) of the most recent trip as its state. The sensor reads `None` if no trip has ever been recorded for the vehicle.

No extra API calls are made — the sensor reads `vehicle.last_trip` which is already fetched by the existing coordinator on every polling cycle.

### Attributes

**Disclaimer: EV-related attributes are only present on hybrid / BEV models.**

| Attribute               | Description                                                                 |
| ----------------------- | --------------------------------------------------------------------------- |
| `start_time`            | Trip start timestamp (ISO 8601, UTC).                                       |
| `end_time`              | Trip end timestamp (ISO 8601, UTC).                                         |
| `duration`              | Trip duration as a human-readable string (e.g. `0:38`).                    |
| `fuel_consumed`         | Fuel consumed during the trip (litres).                                     |
| `average_fuel_consumed` | Average fuel consumption (L/100 km). May be anomalous on very short trips.  |
| `start_latitude`        | Latitude of the trip start point.                                           |
| `start_longitude`       | Longitude of the trip start point.                                          |
| `end_latitude`          | Latitude of the trip end point.                                             |
| `end_longitude`         | Longitude of the trip end point.                                            |
| `ev_distance`           | Distance covered in EV mode (km). Only present when non-zero.              |
| `ev_distance_pct`       | Share of the trip covered in EV mode (%). Only present when non-zero.       |

---

## Trip history statistics

On startup the integration launches a background coordinator that builds a full trip history for each vehicle and pushes it into the Home Assistant long-term statistics recorder. This enables the **History** and **Energy** dashboards to display trip data over any time range, not just the current day/week/month/year.

### How it works

- **First run — backfill**: trips are fetched month by month going backwards in time, stopping after three consecutive empty months or after reaching 10 years. Runs automatically in the background and does not block the integration setup.
- **Incremental sync**: after the initial backfill, the coordinator re-syncs the last 60 days every 6 hours to pick up any trips recorded while the integration was offline.
- **Local cache**: raw trip data is stored in `.storage/toyota_trips_<VIN>.json` to avoid re-fetching known trips.

### Statistics pushed to the HA recorder

Statistic ID format: `toyota:<vin_lowercase>_<stat_name>`

Example for VIN `SB1ZB3AE10E205590`:

| Full statistic ID                                  | Unit | Description                                  |
| -------------------------------------------------- | ---- | -------------------------------------------- |
| `toyota:sb1zb3ae10e205590_trip_distance`           | km   | Cumulative distance driven per hour bucket.  |
| `toyota:sb1zb3ae10e205590_trip_fuel_consumed`      | L    | Cumulative fuel consumed per hour bucket.    |
| `toyota:sb1zb3ae10e205590_trip_ev_distance`        | km   | Cumulative EV-mode distance per hour bucket. |
| `toyota:sb1zb3ae10e205590_trip_duration_min`       | min  | Cumulative driving time per hour bucket.     |

Each trip is placed in the hour bucket corresponding to its start time. Statistics are `sum` type.

**Note:** `trip_ev_distance` will be zero for non-hybrid vehicles.

### Finding your VIN

Your VIN is visible on the `sensor.<alias>_vin` entity in HA, or from **Developer Tools → Statistics** by searching for `toyota:`.

### Verifying the statistics exist

Before building a dashboard, confirm the backfill has completed:

1. **Developer Tools → Statistics**
2. Search for `toyota:` — you should see the four statistic IDs listed above
3. If they are missing, wait a few minutes after HA startup for the background coordinator to finish its first run, then refresh

### Building a trip history dashboard

These are **external statistics** (not entity-backed sensors), so they do not appear automatically in any panel. You need to add cards manually to a dashboard.

**Step 1 — create a new dashboard** (or use an existing one):

Settings → Dashboards → Add Dashboard → give it a name (e.g. "Trips")

**Step 2 — add a Statistics Graph card** for each metric you want:

Edit dashboard → Add Card → search for **Statistics Graph**

Switch to the YAML editor (button at the bottom of the card editor) and paste:

```yaml
type: statistics-graph
title: Trip distance
entities:
  - entity: toyota:sb1zb3ae10e205590_trip_distance
    name: Distance
stat_types:
  - sum
period: day
days_to_show: 30
```

Repeat for the other statistics, changing `entity` and `title` accordingly:

| Title              | entity value                                          |
| ------------------ | ----------------------------------------------------- |
| Trip distance      | `toyota:sb1zb3ae10e205590_trip_distance`              |
| Fuel consumed      | `toyota:sb1zb3ae10e205590_trip_fuel_consumed`         |
| EV distance        | `toyota:sb1zb3ae10e205590_trip_ev_distance`           |
| Driving time       | `toyota:sb1zb3ae10e205590_trip_duration_min`          |

Replace `sb1zb3ae10e205590` with your actual VIN (lowercase) in every card.

**Tip:** change `period` to `week` or `month` and adjust `days_to_show` to zoom out.
