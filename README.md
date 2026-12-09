# Walking Pad

A dependency-free web app for controlling a Bluetooth walking pad (under-desk treadmill) from your browser. It uses the Web Bluetooth API, so you don't need the vendor's phone app.

## Features

- **Two protocols**
  - **FTMS**: the standard Bluetooth Fitness Machine Service (`0x1826`), used by many treadmills.
  - **ESLinker**: the proprietary protocol (service `0xfff0`) used by ESLinker / Esang / Gymax-style pads. The app handles the handshake, pairing and keepalive itself.
- **Live dashboard** showing current and target speed, elapsed time, distance and calories.
- **Controls**: Start / Stop, ±0.5 km/h steps, and one-tap speed presets limited to the pad's supported range.
- **Auto-stop timer** from 15 minutes to 2 hours, with a "+15 min" extension button and a warning in the last minute.
- **Safety**: press `Esc` at any time to stop the belt. When the auto-stop timer fires, Stop is sent again if the belt keeps running.
- **Connection handling**: reconnects to the last device you picked, shows a banner when the connection drops, and has a "Show all devices" fallback for pads with unusual names.
- **Discovery and raw log** for reverse-engineering unsupported pads. It lists the device's GATT services and characteristics, lets you send raw hex bytes to any characteristic, and keeps a timestamped log in `localStorage` that you can copy.
- Light and dark themes that follow your system setting.

## Requirements

- A browser with Web Bluetooth (**Chrome** or **Edge**)
- [Node.js](https://nodejs.org/) LTS. The repo includes a [mise](https://mise.jdx.dev/) config.

## Getting started

```sh
mise run serve
# or
node server.js
```

Then open **http://localhost:8080**, turn on the pad, close the phone app (most pads accept only one connection at a time), and click **Connect to walking pad**.

> Web Bluetooth needs a secure context. `localhost` counts as one, so the bundled server listens on `127.0.0.1` only.

## Project structure

| File         | Purpose                                                       |
| ------------ | ------------------------------------------------------------- |
| `index.html` | The whole app: UI, styles, and the FTMS and ESLinker drivers  |
| `server.js`  | Minimal static file server with no dependencies (port 8080)   |
| `mise.toml`  | Node.js version and the `serve` task                          |
