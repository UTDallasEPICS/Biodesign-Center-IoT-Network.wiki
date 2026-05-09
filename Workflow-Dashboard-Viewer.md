# Workflow: Dashboard Viewer

**Role:** [Dashboard Viewer](User-Roles#dashboard-viewer)

The Dashboard Viewer interacts only with Grafana Cloud. No installation or configuration of the desktop application is required.

**Pages involved:** Grafana Cloud dashboard (external service — see [Integration: Grafana Cloud](Integration-Grafana-Cloud))

---

## Steps

1. Navigate to the Grafana Cloud URL provided by your lab administrator and log in.
2. Open the Biodesign Center IoT Network dashboard.
3. View sensor readings (temperature, door status, light events, current draw) and per-node status (online / degraded / offline).
4. To receive alert notifications (e.g., when fridge temperature exceeds a threshold), configure alert rules and notification contacts within Grafana Cloud. This is done through the Grafana UI and is not part of this application's codebase.

---

## Notes

- If a node appears offline, the lab technician should verify that the host application is running and that the node is toggled to "Listen" in the Receiver Pairing tab.
- Data is pushed to Grafana only for nodes that the lab technician has explicitly enabled. If a sensor you expect to see is missing, contact the lab technician.
