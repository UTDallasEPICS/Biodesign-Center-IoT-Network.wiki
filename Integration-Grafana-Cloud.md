# Integration: Grafana Cloud

## What It Is

Grafana Cloud is a hosted observability platform. In this project it serves as the time-series database and dashboard for all sensor readings and node health metrics. It is the only third-party integration in this system.

**Used for:**
- Displaying live and historical sensor data (temperature, door status, light events, current draw)
- Displaying per-node status (online / degraded / offline)
- Sending alert notifications when metrics cross defined thresholds (configured within Grafana, not this codebase)

---

## How Data Gets There

The host application formats each sensor reading as InfluxDB line protocol and POSTs it to the Grafana Cloud push endpoint over HTTPS. This happens once per received packet for any node toggled to "Listen" in the Receiver Pairing tab.

Node status metrics (online / degraded / offline) are pushed on a separate 30-second cycle, independent of packet arrival.

No data is stored locally. The host application has no database; Grafana Cloud is the sole persistent store for sensor history.

---

## Credentials

Three values are required and must be placed in a `.env` file in the same directory as the host application:

| Variable | Description |
|----------|-------------|
| `GRAFANA_CLOUD_URL` | The InfluxDB-compatible push endpoint URL for your Grafana Cloud stack |
| `GRAFANA_CLOUD_USERNAME` | Your Grafana Cloud numeric user ID |
| `GRAFANA_CLOUD_API_TOKEN` | An API token with write access to the target datasource |

These credentials are never committed to the repository. The `.env.example` file in `windows-exe/` shows the required keys with placeholder values.

---

## Metric Naming

All metrics pushed by this application use the prefix `biodesign_`. For example:

- `biodesign_temperature` — fridge temperature (°C)
- `biodesign_door` — door open/closed state
- `biodesign_doorbell` — light detection event
- `biodesign_current_amps` — current draw (milliamps)
- `biodesign_status` — node health (1.0 = online, 0.5 = degraded, 0.0 = offline)

Each metric is tagged with `lab` (e.g. `Lab_1`) and `node_id` (e.g. `Node_2`) so readings from different nodes can be filtered and compared on the dashboard.

---

## Alert Rules

Threshold-based alerts (e.g., fridge temperature too high) are configured entirely within the Grafana Cloud UI as alert rules. They are not part of this codebase. Grafana supports email and webhook notification channels for delivering alerts.
