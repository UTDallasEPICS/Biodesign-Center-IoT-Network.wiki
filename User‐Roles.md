# User Roles

## Dashboard Viewer

Monitors sensor data in Grafana Cloud. Does not interact with the desktop application.

**Can:**
- Log in to Grafana Cloud and view the sensor dashboard
- View live and historical readings for temperature, door status, light events, and current draw
- View per-node online/degraded/offline status
- Receive alert notifications when a metric crosses a configured threshold (configured separately in Grafana)

**Cannot:**
- Configure which nodes are broadcasting to the dashboard
- Flash or reconfigure sensor hardware
- Modify alert rules (requires Grafana admin access, not covered by this codebase)

---

## Lab Technician / Operator

Runs the host application on the Windows laptop. Controls which sensor nodes are actively pushing data to Grafana.

**Can:**
- Start and stop the serial read loop (connecting the host app to the receiver over USB)
- View a live scrolling log of all received packets and Grafana push results
- See all sensor nodes that have broadcast at least once this session or in a prior session
- Toggle "Listen" per node — only listened nodes are pushed to Grafana
- Assign or edit display names for nodes
- Forget a node entirely, removing it from all saved state

**Cannot:**
- Flash or reconfigure sensor hardware (that is the Hardware Deployer's role)
- Add new sensor types (that is the Developer's role)
- Modify the Grafana dashboard or alert rules directly

---

## Hardware Deployer

Configures and flashes firmware onto sensor nodes using the Flash Device tab. May need to remove a board from its enclosure to plug it in.

**Can:**
- Flash a new transmitter node with a chosen set of sensors, Lab ID, and Node ID
- Re-flash an existing node (e.g., to recalibrate thresholds or change sensor configuration)
- Flash the receiver node
- Use the Known Flashes tab to re-flash a node with its previous configuration
- Forget a node in the Receiver Pairing tab before re-flashing it with a new identity

**Cannot:**
- Add new sensor types (that is the Developer's role)
- Modify the Grafana dashboard

---

## Developer / Template Author

Adds new sensor types, maintains firmware and host app source code, and builds the distributable `.exe`.

**Can:**
- Add new sensor types by writing sensor template files in `hardware/sensor_templates/`
- Modify transmitter or receiver firmware
- Modify the host application source code
- Rebuild the standalone Windows `.exe` via PyInstaller
- All actions available to the Hardware Deployer and Lab Technician roles

**Requires:**
- The full repository (not just the pre-built `.exe`)
- Python 3.10+ with a virtual environment
- A Grafana Cloud account for end-to-end testing
