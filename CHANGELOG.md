# Changelog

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
