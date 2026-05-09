# Workflow: Lab Technician / Operator

**Role:** [Lab Technician / Operator](User-Roles#lab-technician--operator)

The lab technician runs the host application on the Windows laptop. Their primary job is to keep the data stream running and to control which sensor nodes push data to Grafana.

**Pages involved:**
- **Tab 1 — Data Stream:** Start/stop the serial read loop; view the live packet log
- **Tab 2 — Receiver Pairing:** See discovered nodes; toggle which ones push to Grafana; assign names; forget nodes

---

## First-Time Setup

1. Obtain `app.exe` and a `.env` file containing the Grafana Cloud credentials from the project developer.
2. Place both files in the same folder and double-click `app.exe` to launch.
3. Plug the receiver node into the laptop via USB.

## Starting the Data Stream

1. Go to the **Data Stream** tab (Tab 1).
2. Click **Start Listening**. The app will auto-detect the receiver's COM port. If multiple candidates are found, a dialog will prompt you to choose.
3. The log will begin showing received packets. The receiver also emits a heartbeat every 10 seconds of idle — this is normal. A warning about "no data for 30s" means the receiver hardware may need attention.

## Pairing Nodes

1. Go to the **Receiver Pairing** tab (Tab 2). Nodes that have broadcast at least once appear here automatically.
2. Click **Listen** next to each node you want to push to Grafana. Only listened nodes send data to the dashboard.
3. Optionally assign a display name to each node for easier identification.
4. Listen state and names are saved and restored automatically when the app restarts.

## Forgetting a Node

If a node has been retired or its identity has changed, click **Forget** on its row in the Receiver Pairing tab. This removes it from all saved state. The hardware deployer will re-flash it with a new identity if needed.

---

## Notes

- Closing and re-opening the app restores all previously saved listen toggles and node names. You do not need to re-pair nodes each session.
- To verify data is reaching Grafana, check the log in the Data Stream tab for push results, or open the Grafana dashboard directly.
