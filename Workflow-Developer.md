# Workflow: Developer / Template Author

**Role:** [Developer / Template Author](User-Roles#developer--template-author)

Developers work with the full repository. The two most common tasks are adding a new sensor type and building a new version of the `.exe` for distribution.

**Pages involved:**
- `hardware/sensor_templates/` — sensor template files
- `hardware/shared/` — shared firmware (packet encoder, transmitter main loop)
- `hardware/receiver/` — receiver firmware
- `windows-exe/` — host application source
- **Tab 4 — Flash Device** — validates new sensor templates end-to-end

---

## Environment Setup

1. Clone the repository.
2. Copy `windows-exe/.env.example` to `windows-exe/.env` and fill in your Grafana Cloud credentials.
3. Create and activate a Python virtual environment inside `windows-exe/`.
4. Install dependencies: `pip install -r requirements.txt`.

## Adding a New Sensor Type

Sensor types are defined by template files in `hardware/sensor_templates/`. The Flash Device tab auto-discovers all `.py` files in that directory.

1. Create a new `.py` file in `hardware/sensor_templates/`.
2. Write the structured comment headers (`name`, `channel`, `trigger`, `libraries`, and any `param` entries) followed by `imports`, `setup`, and `read` sections. Follow the conventions in the existing templates (unique variable names, shared I2C init line, read function named `read_<channel>()`).
3. If the sensor requires a CircuitPython library not already in `hardware/libraries/`, add the `.mpy` file(s) from the CircuitPython bundle and declare them in the template's `libraries` header.
4. Build the `.exe` (see below) or run the host app from source and verify the new sensor type appears in the Flash Device tab.
5. Flash a board with the new sensor and confirm data appears in the Grafana dashboard.

## Building the Windows Executable

From inside `windows-exe/` with the virtual environment active:

```
pyinstaller app.spec
```

Output is written to `windows-exe/dist/app.exe`. Distribute this file along with a `.env` file containing the target lab's Grafana credentials.

## Modifying the Packet Protocol

The protocol is implemented in `hardware/shared/packet.py` (used by transmitter and receiver firmware) and independently in `windows-exe/hex_parse.py` (used by the host app for decoding). Any change to the wire format must be reflected in both files. See the README and `documentation/cdocs/packet-protocol.md` for the full protocol specification.

## Modifying Firmware

- **Transmitter main loop:** `hardware/shared/code.py`. Shared by all transmitter nodes; changes apply to all nodes on re-flash.
- **Receiver:** `hardware/receiver/code.py` and `hardware/receiver/config.py`.
- After any firmware change, re-flash affected boards using the Flash Device tab.
