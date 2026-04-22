# Demo guide

Step-by-step reference for running the live presentation. Assumes `npm install` has been run, `cloudflared` is installed, and the Arduino (if used) is flashed with `arduino/lock_sensor_serial/lock_sensor_serial.ino`.

---

## 15 minutes before the presentation

1. Close unrelated tabs and background apps on the operator laptop.
2. Confirm you have a working internet connection (tunnel requires it).
3. Open two terminal windows in the project root.

---

## Starting the system

**Terminal 1 — relay:**
```bash
npm run demo
```
Expected output:
```
Boeing 777F Lock System — Relay Server
──────────────────────────────────────
  Local:    http://localhost:3001
  Network:  http://<lan-ip>:3001
```

**Terminal 2 — tunnel:**
```bash
npm run tunnel
```
Wait for the line that prints the public URL:
```
https://<random-words>.trycloudflare.com
```
Keep this terminal open — closing it kills the tunnel.

**Warm up the tunnel:** open the tunnel URL once in a browser. This is what tells the relay what the public URL is, so the QR code in the operator UI starts pointing at the right place.

---

## During the presentation

1. **Operator laptop:** open <http://localhost:3001> — this is the operator view, with the USB / Demo / Latency Test tabs.
2. **Pick a mode:**
   - **Demo** for a software-only run (no Arduino needed).
   - **USB** if the Arduino is connected — click *Connect USB* and pick the Arduino port.
3. **Select a layout** (Side by Side, Center Load, or Lower Deck) and start the session.
4. **Share the viewer link:** the operator UI shows a QR code and a shareable link — both point at the tunnel URL. Audience members scan the QR with their phone camera.
5. Any phone that opens the link lands in **viewer mode** automatically — read-only dashboard, live updates.

The operator can disengage or re-engage locks (in Demo mode) or move the magnet on the sensor (in USB mode) — every viewer sees the state change within a second.

---

## Common issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| QR points to `localhost` | Nobody has hit the tunnel yet, so the relay hasn't learned the public URL | Open the tunnel URL once in a browser, then refresh the operator view |
| Phone shows "ACCESS DENIED" or a blank page | Tunnel URL changed (cloudflared was restarted) | Restart the tunnel, warm it up, regenerate QR by refreshing |
| USB tab won't list the Arduino | Browser without Web Serial support (Safari, Firefox) | Switch to Chrome, Edge, or Opera |
| "Something is already running on port 3001" | Stale `node server.js` from a previous run | `kill $(lsof -ti :3001)` and rerun `npm run demo` |
| Phone shows the operator UI instead of viewer | Phone is on the same LAN as the laptop and opened `http://<lan-ip>:3001` directly | Have them scan the QR or use the `trycloudflare.com` URL |

---

## After the presentation

- Press `Ctrl+C` in the tunnel terminal to kill the public URL. The random subdomain is single-use; a new `npm run tunnel` gets a new URL.
- Press `Ctrl+C` in the relay terminal to stop the server.
- Nothing needs to be torn down on Cloudflare's side — quick tunnels are ephemeral by design.
