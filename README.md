# AURA-TRACE

Multi-modal forensic side-channel intelligence workbench for locked or encrypted devices — built for the sub-₹3,000 ESP32 hardware prototype (zero-diode `LM358L` EM probe + `ADS1115` + `MLX90614` + `nRF24L01`).

## Repository Layout

- **`firmware/`** — Give this folder to whoever is assembling and flashing the ESP32 box.
  - `hardware_test/hardware_test.ino` — Bring-up sketch (scans I2C `0x48` / `0x5A` / `0x3C`, checks `1650 mV` LM358L bias, verifies nRF24L01 SPI).
  - `aura_trace_esp32/aura_trace_esp32.ino` — Production sensor firmware streaming ~5 Hz NDJSON (or CSV fallback) over USB Serial (`115200` baud).
  - `WIRING.md` — Exact pinout, resistor/capacitor layout, and Arduino library list.
- **`backend/`** — Python `FastAPI` server, WebSocket live telemetry hub, SQLite session storage, signal fusion engine, and real NIST FIPS 204 `ML-DSA-65` signing.
- **`frontend/`** — React + TypeScript Investigator UI (`@base-ui/react`, `liveline`, `recharts`, `cmdk`, `sonner`, `motion`, `@number-flow/react`, `zustand`, `cva`, bundled `IBM Plex Sans` & `IBM Plex Mono`).
- **`start.ps1`** — Launches the production server on `http://127.0.0.1:8000`.

## Quick Start

### 1. Run backend tests
```powershell
cd h:\Aura\backend
python -m unittest discover -s tests -v
```

### 2. Build frontend & launch
```powershell
cd h:\Aura\frontend
npm run build
cd h:\Aura
.\start.ps1
```
Open `http://127.0.0.1:8000` in your browser.

### 3. Connect real ESP32 hardware (when ready)
1. Follow `firmware/WIRING.md` and flash `hardware_test.ino`, then `aura_trace_esp32.ino`.
2. Close Arduino Serial Monitor.
3. Open **Acquisition**, pick your COM port (`115200`), and click **Connect ESP32**.
4. Keep the target device idle for 5–10 seconds and run **Baseline Calibration**.

### 4. Optional: Train Random Forest classifier on real captures
Export labeled frames CSV from **Analysis → Export Frames CSV**, then:
```powershell
cd h:\Aura\backend
python -m aura_backend.train_rf path\to\aura-trace-SES-XXXXXX-frames.csv
```
The trained model saves to `data/models/aura_rf.joblib` and unlocks the **Random Forest** mode in **Analysis**.

## Security & Demo Honesty Notes

- **Demo Simulator vs. Live Hardware:** When testing without the ESP32 plugged in, the **Start Demo** simulator stamps every frame and report block with `source="simulator"` and displays a `Demo Simulator` badge so synthetic playback is never confused with real sensor captures.
- **Post-Quantum Cryptography (`ML-DSA-65`, FIPS 204):** The backend performs genuine FIPS 204 lattice-based key generation, signing, and hash-chain verification. It automatically prefers native `liboqs-python` (`oqs`) when available; on Windows without C toolchains it falls back to pure-Python `dilithium-py` (real FIPS 204 math, but **not constant-time** — noted directly in the UI and exported reports).
