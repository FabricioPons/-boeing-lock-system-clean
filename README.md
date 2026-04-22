# Boeing 777F Lock Detection System

A real-time monitoring system for cargo-deck ULD (Unit Load Device) lock engagement on the Boeing 777F. The web app reads lock state from Arduino-based sensors, visualizes every position in an aviation-style dashboard, raises alerts the moment any lock disengages, and broadcasts a read-only view to phones and tablets over a public HTTPS tunnel so loadmasters and remote operators can follow the same session.

Senior design project — Gonzaga University × Boeing.

---

## Architecture at a glance

```
   Arduino (lock sensors)
         │  USB Serial (JSON)
         ▼
   Operator laptop ──── localhost:3001 ──── Relay (Express + Socket.IO)
         │                                    │
         │  shows QR                          │  broadcasts state
         │                                    ▼
         │                       Cloudflare Quick Tunnel (HTTPS)
         │                                    │
         ▼                                    ▼
   Operator UI                       Remote viewers (phones / tablets)
                                     auto-forced into read-only mode
```

The relay server (`server.js`) does three jobs:
1. Serves the built React app.
2. Relays sensor state from the master (operator) to any connected viewers over Socket.IO.
3. Detects Cloudflare tunnel traffic via forwarding headers, forces viewer mode for any request that arrives through the tunnel, and exposes the live tunnel URL at `/api/tunnel-url` so the operator's QR code always points at the public link.

---

## Modes

| Mode | Description | Hardware required |
|------|-------------|-------------------|
| **USB** | Reads the Arduino over USB Serial via the Web Serial API | Arduino Uno Wi-Fi Rev4 + sensor, USB cable |
| **Demo** | Software-simulated sensors — no hardware needed | None |
| **Latency Test** | Measures sensor-to-dashboard round-trip | Arduino for realistic numbers; works without |
| **Viewer** (automatic) | Read-only dashboard for phones/tablets; opened via QR | None |

Operators switch between USB / Demo / Latency Test from the tab bar at the top of the app. Viewer mode is entered automatically by any device that opens the tunnel URL.

---

## Prerequisites

- Node.js 18+
- npm
- A Chromium-based browser on the operator's laptop (Chrome, Edge, or Opera) — Web Serial API is required for USB mode
- `cloudflared` installed (`brew install cloudflare/cloudflare/cloudflared` on macOS) — only needed for remote viewer mode
- Arduino Uno Wi-Fi Rev4 and sensor hardware — only needed for non-Demo use

---

## Quick start (local only, no remote viewers)

```bash
npm install
npm start
```

Open <http://localhost:3000>. This runs the React dev server with hot reload, which is fine for development. For the full operator experience (including phone viewers), use the demo command below.

---

## Running the full demo (operator + remote viewers)

Three commands, two terminals:

```bash
# Terminal 1 — build the app and run the relay on :3001
npm run demo

# Terminal 2 — open a public HTTPS tunnel to the relay
npm run tunnel
```

Cloudflare prints a URL like `https://<random-words>.trycloudflare.com`. Operator opens <http://localhost:3001> on their laptop to drive the session; the app then shows a QR code that points at the tunnel URL. Anyone who scans the QR (or opens the tunnel URL directly) is auto-forced into the read-only viewer view.

**What remote viewers can and cannot do:** they only watch — no operator controls, no access to the underlying configuration UI. The tunnel is intentionally a one-way view.

---

## Scripts

| Script | What it does |
|--------|--------------|
| `npm start` | React dev server on :3000 (dev only, hot reload) |
| `npm run build` | Production build into `build/` |
| `npm run server` | Relay server on :3001 (expects `build/` to exist) |
| `npm run demo` | Build + start the relay in one command |
| `npm run tunnel` | Cloudflare quick tunnel pointed at :3001 |
| `npm test` | Jest test runner |

---

## Project structure

```
src/
├── App.js                 Top-bar mode switcher, force-viewer detection
├── index.js               React entry point
├── index.css              Shared styles (aviation palette, Tailwind)
└── modes/
    ├── Demo/              Simulated-sensor operator UI
    ├── USB/               Web Serial operator UI
    ├── LatencyTest/       Round-trip measurement tool
    └── Viewer/            Read-only dashboard for remote viewers

arduino/
├── lock_sensor_serial/
│   └── lock_sensor_serial.ino     Firmware for USB mode
└── lock_sensor_websocket.ino      Legacy Wi-Fi firmware (not used by current app)

server.js                  Express + Socket.IO relay and tunnel-detection layer
docs/                      Design documentation
```

---

## Aircraft configurations

The operator selects one of three cargo layouts when starting a session:

- **Side by Side (L/R)** — 28 positions (AR/AL through PR/PL) for PMC/PAG pallets
- **Center Load** — 14 center positions (A–P) for PMC pallets
- **Lower Deck** — 16 positions for PRA/PGA containers

---

## Arduino → app protocol

The Arduino emits one JSON object per line over USB Serial:

```json
{ "uldPosition": "AR", "lockIndex": 0, "engaged": true, "value": 1 }
```

| Field | Type | Description |
|-------|------|-------------|
| `uldPosition` | string | ULD position identifier (e.g. "AR", "BL") |
| `lockIndex` | number | Lock position: 0 = Fwd Left, 1 = Fwd Right, 2 = Aft Left, 3 = Aft Right |
| `engaged` | boolean | Lock state |
| `value` | number | Raw sensor value (1 = engaged, 0 = disengaged) |

Note: in the current firmware the sensor is wired with inverted logic — HIGH when the magnet is close (lock disengaged), LOW when the magnet is away (lock engaged). The sketch normalizes this before emitting JSON.

---

## USB mode setup

1. Flash `arduino/lock_sensor_serial/lock_sensor_serial.ino` to the Arduino.
2. Set `ULD_POSITION` and `LOCK_INDEX` at the top of the sketch to match the physical position the sensor monitors.
3. Connect the Arduino over USB.
4. In the app, select the **USB** tab, choose the baud rate (default: 115200), click **Connect USB**, and pick the Arduino port in the browser dialog.

---

## Further documentation

- [`docs/report.md`](docs/report.md) — Chapter 3 of the senior design report: software define / select / design / build / test / results / conclusions.
- [`docs/DEMO.md`](docs/DEMO.md) — Step-by-step guide for running the live presentation demo.
