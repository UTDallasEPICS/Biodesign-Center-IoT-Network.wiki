# Workflow: Hardware Deployer

**Role:** [Hardware Deployer](User-Roles#hardware-deployer)

The hardware deployer configures and flashes firmware onto sensor nodes using the host application's Flash Device tab. Flashing a currently-deployed node requires removing it from its enclosure to plug it into the laptop.

**Pages involved:**
- **Tab 2 — Receiver Pairing:** Forget a node before re-flashing it with a new identity
- **Tab 3 — Known Flashes:** View flash history; re-flash a node with its previous configuration
- **Tab 4 — Flash Device:** Configure sensors and flash a board

---

## Flashing a New Transmitter Node

1. Run `app.exe`.
2. Plug the microcontroller into the laptop via USB. The board will mount as a drive.
3. Go to the **Flash Device** tab (Tab 4).
4. Set the **role** to Transmitter.
5. Enter the **Lab ID** and **Node ID** for this node. IDs must be unique — the app will warn you if the chosen ID is already in use.
6. Add sensors by selecting from the sensor type list. For each sensor, enter the required parameters (pin, threshold, etc.). Refer to the sensor hardware documentation for the correct pin assignments.
7. Optionally, use **Preview** to review the generated firmware files before writing.
8. Click **Detect** to auto-fill the board's drive letter, or select it manually. Verify the correct drive is selected.
9. Click **Flash**. When complete, you will be prompted to enter a name for this node.

## Re-flashing an Existing Node (from Known Flashes)

If the node has been flashed before and you want to re-use the same configuration:

1. Go to the **Known Flashes** tab (Tab 3).
2. Find the node's record and click **Re-flash**. The Flash Device tab will pre-populate with the saved sensor configuration.
3. Plug in the board, verify the drive, and click **Flash**.

## Re-flashing a Node with a New Identity

If you need to change a node's Lab ID or Node ID:

1. Go to the **Receiver Pairing** tab (Tab 2) and click **Forget** on the node's row. This clears its identity from saved state.
2. Then proceed with **Flashing a New Transmitter Node** above.

## Flashing the Receiver Node

1. Go to the **Flash Device** tab (Tab 4).
2. Set the **role** to Receiver. No sensor configuration is needed.
3. Click **Detect** to select the board's drive, then click **Flash**.

---

## Current Sensor Calibration

Current sensors require a VBase calibration value representing the ADC baseline when no current is flowing. To find this value:

1. Add the current sensor in the Flash Device tab and enable calibration mode.
2. Flash the board with no current flowing through the sensor.
3. The sensor will output repeated baseline readings. Take several readings and average them.
4. The output is formatted as `2NNNNNN`; enter the average as `2.NNNNNN` (insert a decimal after the first digit).
5. Re-flash the node with calibration mode disabled and the averaged VBase value entered.
