# Evaluation notes on RuView

A fork of `ruvnet/RuView`, taken 9 Dec 2026 to try WiFi sensing, then parked. Everything below was observed on
9 Dec 2026 against upstream `ac57340`; re-check before relying on it. This repository is public: notes about our own
machines and network are kept in our private infrastructure repository, not here.

## What RuView is, by its own README

WiFi Channel State Information (CSI) turned into presence, motion, breathing and heart rate, plus pose research.
MIT, Rust, about 106k stars.

- Real today: presence, motion and breathing from ESP32-S3 CSI nodes (US$9 each, 2 or more recommended).
- Not real on cheap hardware: the camera-free skeleton. On a single ESP32 the pose model scores PCK@20 of about
  3%, and its runtime path is still a stub returning confidence 0 (README "Model weights: what's real", ADR-187).
  The 82.69% figure is the MM-Fi lab dataset recorded with multi-antenna research NICs, not a live room.

## Running the demo safely

The published image, pinned by digest, no mounts, all capabilities dropped, bound to loopback:

```bash
RUVIEW_API_TOKEN=$(openssl rand -hex 32) docker run --rm --name ruview-sim --cap-drop ALL \
  --security-opt no-new-privileges -p 127.0.0.1:3310:3000 -p 127.0.0.1:3311:3001 -e RUVIEW_API_TOKEN \
  ruvnet/wifi-densepose@sha256:cc6ff031d66c04ea6cd652a629ee8d974bda226215d224117f36f5fc33eefdaa
```

- Dashboard: `http://localhost:3310/ui/index.html`. It shows nothing until the token is stored in the browser
  (localStorage key `ruview-api-token`, or Settings then API Access).
- With no hardware it serves simulated data and says so on every screen: room heatmap, signal strength,
  "present, still" classification, breathing band. The Live Demo pose canvas was mostly blank with overlapping text.
- At startup the server fetches `https://storage.googleapis.com/cognitum-apps/app-registry.json` (its edge module
  registry). Run it offline or block that host if that matters.

## Which hardware gives it real data

| Hardware | What RuView can get from it |
|---|---|
| ESP32-S3 (or ESP32-C6) boards | Full CSI. The path RuView is built for; works with the dashboard as shipped. |
| Raspberry Pi 3B+, 4 or 5 (BCM43455c0) | Full CSI through `seemoo-lab/nexmon_csi`. On recent Raspberry Pi OS kernels its `Makefile.rpi` path patches only the WiFi firmware, no driver (nexmon_csi discussion #395); undo by restoring the original `cyfmac43455-sdio.bin`. The sensing server cannot read Nexmon: its sources are `auto, esp32, wifi, simulated, mediatek, qualcomm, realtek, realtek_csi`. Needs a bridge (Nexmon UDP on port 5500 into ESP32 frames on UDP 5005) or rvCSI (`vendor/rvcsi`, `rvcsi-adapter-nexmon`). |
| A Linux PC's own WiFi card | Nothing. RuView has no Linux WiFi source (`--source wifi` on Linux runs the Windows `netsh` scanner), and ordinary cards expose no CSI. |
| A Mac or Windows laptop | Signal strength (RSSI) only (`--source wifi`). Coarse presence. |
| 60 GHz or 24 GHz radar kit | The Seeed MR60BHA2 (60 GHz: breathing, heart rate, presence) and LD2410 class (24 GHz: presence), over USB serial (`npx @ruvnet/ruview@0.9.1 mmwave --port /dev/ttyUSB0 --model auto`) or as an ESPHome kit on the LAN (`--source esphome --host <ip>`). Better than WiFi for vitals at 0.5 to 1.5 m; does not see through walls. |
| nRF24L01+ radios (including the USB PA+LNA adapters) | Nothing. A 2.4 GHz packet radio, not WiFi: it cannot receive WiFi frames or report CSI. RuView does not support it. |

## Security intake

- `sec repocheck`: clean.
- `sec scan`: no malware (ClamAV's one hit is an encrypted test zip inside the vendored `zip` crate); 412 known
  vulnerable dependency advisories (osv-scanner); Dockerfiles run as root (trivy); 29 semgrep findings, among them a
  possible double free in `firmware/esp32-csi-node/main/wasm_upload.c:190` (flagged, not verified).
- **Never open Claude Code or Codex with this folder as the project.** The repo ships `.claude/settings.json` hooks
  that run its own node helpers on every prompt, Bash call, edit and session start, and a `.mcp.json` that runs
  `npx -y @claude-flow/cli@latest`, unpinned, on every start. Work on it from another directory.
- 39 upstream GitHub Actions workflows came with the fork. They are upstream's CI; none runs any job of ours.
