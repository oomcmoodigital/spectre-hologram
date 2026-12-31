# Spectre Holographic RF Map

**Project:** oOMCMOo / Spectre Holographic RF Map  
**Deployment:** https://oomcmoodigital.github.io/spectre-hologram/

A browser-first visualisation interface for Spectre sensor readings. The page can run in simulation mode without the Android bridge. It must only display **LIVE · SPECTRE DATA** after receiving and validating a message from the local bridge.

## Current status

- GitHub Pages frontend: deployed.
- Simulation mode: available for UI testing; all generated readings and device labels are synthetic.
- Android bridge: proposed patch is supplied separately and has not yet been built or installed.
- Real sensor feed: not verified.
- RFID/NFC and general IoT scanning: not implemented by the supplied bridge patch.

## Architecture

1. **Web frontend / PWA:** interactive visualisation and future history/export features.
2. **Optional Android bridge:** local sensor feed from a compatible Spectre Android build.
3. **Data layer:** normalised sensor messages, with explicit provenance (live, imported, or simulated).
4. **Security:** local-only bridge, strict origin validation, explicit consent for location and nearby-device data, and an authentication mechanism before production use.

## Local bridge contract

The current frontend expects JSON messages from `ws://127.0.0.1:8765` containing arrays named `sats`, `cells`, `wifi`, and `ble`. A successful WebSocket connection alone is not proof of live data; a valid sensor message is required.

## Privacy and security

The proposed Android bridge includes precise location and nearby Wi-Fi/Bluetooth observations. Keep streaming off by default. Do not expose this service beyond loopback. Before production use, add a per-install random token or equivalent authenticated handshake, retain a narrow exact-origin allowlist, and make location sharing a clearly explained opt-in. Avoid collecting or displaying device identifiers that are not necessary.

## Build status

The supplied `holo-bridge.patch` and `holo-apk.yml` are not yet installed in this repository. No APK build or device test is claimed by this README. Build automation should only be added after the patch is committed and its upstream base is verified.
