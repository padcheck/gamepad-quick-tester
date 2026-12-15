# Gamepad & Stick Drift Quick Tester

[![License: MIT](https://img.shields.io/badge/License-MIT-146e3c.svg)](LICENSE)
[![Permissions: Zero](https://img.shields.io/badge/Permissions-None-2b4cff.svg)](manifest.json)
[![PadCheck.io](https://img.shields.io/badge/Web%20Suite-PadCheck.io-141416.svg)](https://padcheck.io/)

A lightweight, **100% local, zero-permission** browser extension built on the native W3C Gamepad API. Test **PS5 DualSense**, **Xbox Series X|S & One**, **Nintendo Switch Pro**, and USB/Bluetooth controllers directly from your browser toolbar—with zero network requests and zero data collection.

Built by **[PadCheck.io](https://padcheck.io/)**.

---

## Features

- **Dual Analog Stick Radar**: Live X/Y coordinates, resting magnitude, inner deadzone reference ring, outer circularity sweep trail, and automatic `PASS / WARN / ACTIVE` readout.
- **Analog Trigger Travel Bars**: Verify L2/LT and R2/RT smoothly reach full `0%–100%` travel.
- **16-Button Live Grid**: Instant visual confirmation for face buttons, shoulder bumpers, L3/R3 stick clicks, D-Pad, and menu buttons.
- **Polling Rate Readout (Hz)**: Displays browser-visible report rate from gamepad timestamp deltas.
- **Dual-Motor Rumble Check**: One-click vibration test where supported by the browser/driver.
- **Built-in Demo Mode**: Click **Demo** inside the popup to preview stick sweeps, triggers, and buttons without a physical controller attached.

---

## Privacy & Permissions

- `permissions: []` — Requests **zero** browser permissions.
- `data_collection_permissions.required: ["none"]` — Zero telemetry, analytics, or external requests.
- Runs 100% locally offline using `navigator.getGamepads()`.

---

## Need Deeper Diagnostics?

For full-screen controller layouts, dedicated [stick drift tests](https://padcheck.io/stick-drift-test), [deadzone & circularity tests](https://padcheck.io/deadzone-test), [button & trigger tests](https://padcheck.io/button-test), [vibration motor checks](https://padcheck.io/vibration-test), and [used-controller buying checklists](https://padcheck.io/guides/check-used-controller-before-buying), visit **[PadCheck.io](https://padcheck.io/)**.

---

## License

MIT License — see [LICENSE](LICENSE).
