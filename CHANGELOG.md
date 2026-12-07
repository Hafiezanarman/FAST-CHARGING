# Changelog

## v1.0.2 - WebUI Data Bridge Fix
- Fixed WebUI showing no data / "Connecting..." on WebUI bridges that return command output synchronously.
- Added support for callback, promise, single-object, array, and JSON-string shell bridge responses.
- Added a fast one-shot telemetry fallback, so live data appears even when the monitor snapshot is missing or stale.
- Added a static `status.json` fallback for browser/static hosting, and removed device-specific test data from the package.
- Added a WebUI Bridge Diagnostics card (System screen) with bridge name, data source, last update, and last error.
- Profile changes and the Fast Charge Engine toggle now apply charging limits immediately.
- Faster failure recovery: timed-out bridges fall back to the static snapshot and auto-retry after 60 seconds.

## v1.0.1 - Real Fast Charge Engine
- Added opt-in Fast Charge Engine: real, bounded charging-limit control where the kernel exposes writable nodes.
- Performance profile raises input/charge current only up to the kernel-advertised maximum (never above).
- Battery Protection profile lowers charge current to a configurable percentage of stock.
- Writes are verified by read-back; no voltage or thermal nodes are ever written.
- Automatic restore on unplug, thermal rollback, profile change, boot, and uninstall.
- Engine reports OK / STANDBY / DENIED / NOT SUPPORTED honestly; no fake values.
- WebUI: Fast Charge Engine status card, dashboard/monitor engine status, engine on/off setting.
- Robust WebUI data bridge: snapshot fallback, one-shot telemetry, multi-root-manager shell adapters.

## v1.0.0 - Initial Release
- Initial release of FAST CHARGING (cj7_fast_charging).
- Real-time battery/charging telemetry from power supply interfaces.
- Smart charging profiles: Normal, Balanced, Performance, Battery Protection.
- Safety monitoring (thermal, stability, sensor availability) with hardware-protection-safe design.
- Premium AMOLED WebUI dashboard (Magisk/KernelSU/APatch compatible WebUI environments).
- Installation/runtime logging and safe uninstall cleanup.
