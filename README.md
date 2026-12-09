# PowerSync — Smart Lab Power & Telemetry Management System

> **B.Tech Major Project** — A 3-tier centralized infrastructure power-management, idle-state telemetry, and Wake-on-LAN control platform designed for multi-node computer laboratories.

---

## Key Features

- **Real-Time Fleet Telemetry:** Tracks endpoint CPU utilization, idle duration, hardware specs, and network identifiers across lab PCs using continuous HTTP heartbeats.
- **4-State Idle Classification Engine:** Dynamically classifies nodes into `active`, `passive`, `deep_idle`, and `offline` states based on real keyboard/mouse input (`pynput`) and heartbeat freshness.
- **Policy-Based Auto-Shutdown:** Configurable working-hours enforcement and capped idle thresholds (`180s` max optimization threshold) via `scheduler_service.py`.
- **Remote Wake-on-LAN (UDP Port 9):** Normalizes hardware MAC addresses and broadcasts magic packets (`wol_service.py`) to power on offline lab systems remotely.
- **Energy, Cost & CO2 Analytics:** Quantifies saved electricity (`kWh`), estimated cost savings (`INR`), and carbon reduction (`kg CO2`) across individual nodes and the full lab fleet (`analytics_service.py`).
- **Zero-Touch Windows Provisioning:** Automated `Setup_Admin.bat` and `Setup_Agent.bat` installers configure Python/Node/Rust dependencies, background `.vbs` launchers, startup persistence, and `netsh` firewall rules (`TCP 8000`).

---

## System Architecture

```text
┌──────────────────────────┐       HTTP/REST       ┌──────────────────────────────┐
│  Tauri 2.0 Desktop App   │ ◀───────────────────▶ │   FastAPI Central Server     │
│  React + TS + Recharts   │                       │   SQLAlchemy + SQLite DB     │
└──────────────────────────┘                       └──────────────┬───────────────┘
                                                                  │
                    ┌─────────────────────────────────────────────┼──────────────────────────────────┐
                    ▼  Heartbeat & Command Queue (TCP 8000)       ▼                                  ▼  WoL Magic Packet (UDP 9)
             ┌─────────────┐                               ┌─────────────┐                    ┌─────────────┐
             │ Agent PC-01 │                               │ Agent PC-02 │                    │ Agent PC-N  │
             │ PyQt6/psutil│                               │ PyQt6/psutil│                    │ PyQt6/psutil│
             └─────────────┘                               └─────────────┘                    └─────────────┘
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Admin Desktop Dashboard** | Tauri 2.0, React, TypeScript, Vite, Recharts |
| **Central API & Scheduler** | Python, FastAPI, Uvicorn, SQLAlchemy, Pydantic |
| **Database Layer** | SQLite (`Device`, `Heartbeat`, `PowerEvent`, `Settings`, `NetworkSwitch` models) |
| **Client Endpoint Agent** | Python, PyQt6, `psutil`, `pynput`, `requests` |
| **Network & Automation** | Wake-on-LAN (`wakeonlan` / UDP Port 9), `netsh` Firewall Automation, Windows Batch / VBS |

---

## Repository Contents

- `Major-Project.zip` — Complete 3-tier codebase (`server/`, `dashboard/`, `agent/`, and setup scripts).
- `INSTALL_GUIDE.md` — Step-by-step setup guide for Admin PC (Controller + Dashboard) and Client Lab Agents, including Windows Firewall configuration (`TCP 8000`).
- `README.md` — Architecture and quick-start documentation.

---

## Quick Start

### 1. Admin PC (Server + Dashboard)
**Prerequisites:** Python 3.10+, Node.js 18+ (Rust auto-installed if missing)

1. Extract `Major-Project.zip`.
2. Right-click **`Setup_Admin.bat`** and select **Run as Administrator**.

Or start manually:

```bash
# Start FastAPI Central Server
cd server
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000

# Start Tauri Admin Dashboard
cd ../dashboard
npm install
npm run tauri dev
```

Interactive OpenAPI documentation is available at `http://localhost:8000/docs`.

### 2. Client PCs (Endpoint Telemetry Agent)
**Prerequisites:** Python 3.10+

1. Extract `Major-Project.zip` on each lab PC and run **`Setup_Agent.bat`**.
2. Enter the Admin Server IP, device name, and heartbeat interval in the PyQt6 configuration GUI.

Or start manually:

```bash
cd agent
pip install -r requirements.txt
python setup_gui.py
python agent.py
```

---

## Author

**Bhukya Praveen** — [github.com/praveen-2528](https://github.com/praveen-2528)
