# FAST CHARGING

**FAST CHARGING** is a universal Android charging optimization engine packaged as a Magisk / KernelSU / APatch module. It provides real hardware telemetry, intelligent monitoring profiles, battery safety awareness, and a premium AMOLED WebUI dashboard.

> **Developer:** CJ7xGAMING  
> **Version:** v1.0.2  
> **Module ID:** `cj7_fast_charging`  
> **Platform:** Android 12–17 (API 31+)  
> **Architecture:** ARM64 (arm64-v8a)

---

## Highlights

- Real-time charging telemetry from Linux power supply interfaces (`/sys/class/power_supply/*`)
- Smart charging profile selection (Normal / Balanced / Performance / Battery Protection)
- Battery safety monitoring (thermal, stability, sensor availability)
- Charger type detection (USB, USB-PD hint, AC, Wireless where exposed)
- Premium interactive WebUI dashboard (AMOLED black + crimson red + titanium silver)
- Root-manager aware installation (Magisk / KernelSU / APatch)
- Safe-by-design: **no forced unsupported voltage/current writes**, **no hardware protection bypass**

---

## Features

### Core
1. Smart charging optimization (monitoring/profile-driven behavior)
2. USB charging detection
3. USB-PD charger detection (based on exposed kernel/node hints)
4. Quick Charge detection (where supported/exposed by kernel)
5. Charging status monitoring
6. Battery temperature monitoring
7. Charging current monitoring
8. Charging voltage monitoring
9. Battery health monitoring (where available)
10. Intelligent charging profiles
11. Charging stability optimization (monitoring + safe fallback)
12. Background charging optimization (lightweight, low-overhead monitoring)
13. Automatic charger recognition
14. Charging event logging
15. Boot initialization management
16. Real-time charging analytics
17. Battery protection engine (alerts/monitoring, no bypass)
18. Hardware capability detection

### Smart Safety Engine
- Real-time battery temperature monitoring
- Thermal warning levels (configurable thresholds)
- Hardware overcurrent/overvoltage protection **preserved** (module does not override)
- Charging stability checks
- Abnormal condition detection
- Automatic safe fallback to defaults when readings/config are invalid
- Safe shutdown of monitor on errors/signals

> **Important:** FAST CHARGING never disables thermal restrictions, battery protection, BMS controls, or charging IC safety mechanisms.

---

## Screenshots

> Add screenshots of the WebUI here after installing on a supported device.

- `docs/screenshots/dashboard.png`
- `docs/screenshots/monitor.png`
- `docs/screenshots/profiles.png`
- `docs/screenshots/safety.png`
- `docs/screenshots/settings.png`

---

## Supported Platforms

### Android
- Android 12
- Android 13
- Android 14
- Android 15
- Android 16
- Android 17 (best-effort forward compatibility)

### Root Managers
- Magisk (v20.4+ recommended)
- KernelSU
- APatch

### Architecture
- ARM64 (`arm64-v8a`) primary target

### Device Compatibility
Universal by design (no hardcoded device charging paths). The module scans available `/sys/class/power_supply` interfaces and only reads attributes that exist.

Optional Xiaomi/POCO compatibility is handled through dynamic interface detection (common `battery`, `usb`, `bms` nodes), without device-specific forced values.

---

## Installation

1. Download the latest `FAST-CHARGING-v1.0.2.zip`.
2. Open your root manager (Magisk / KernelSU / APatch).
3. Install/flash the ZIP as a module.
4. Reboot your device.
5. Open the module WebUI (if your root manager supports module WebUI).

### Installation Notes
- The installer detects root manager, ABI, and Android version.
- Existing module runtime config is backed up (`charging.conf.bak`) during upgrade.
- Installation logs are written to:
  - `/data/local/tmp/cj7_fast_charging.log`

---

## WebUI Access Guide

The WebUI is included in `webroot/` and is compatible with root managers that support module WebUI.

### KernelSU / APatch
- Open the module in your manager and tap **Open WebUI** (or equivalent).

### Magisk
- WebUI availability depends on your Magisk/WebUI setup. If your manager supports module WebUI, open the module's WebUI entry.
- The module still runs and logs telemetry even if WebUI is not available.

### WebUI Dashboard Screens
1. **Main Dashboard** – status, battery ring, profile, charger, safety summary
2. **Live Charging Monitor** – voltage/current/power/temp telemetry + session trend chart
3. **Charging Profiles** – Normal / Balanced / Performance / Battery Protection
4. **Battery Information** – health, tech, cycle/capacity counters, paths
5. **Smart Safety Center** – thermal/overcurrent/overvoltage/stability + sensor availability
6. **Advanced Settings** – monitoring/logging/auto-profile/intervals/reset
7. **System Information** – device, kernel, root manager, detected interfaces
8. **About** – project and safety info

---

## Charging Profile Explanations

Profiles control **monitoring and module behavior only**. They do **not** force charging voltage/current.

### Normal Mode
- Standard charging behavior
- Minimal background monitoring
- Preserves stock charging configuration
- Default monitor interval: 10s

### Balanced Mode (Default)
- Balanced monitoring
- Charging stability optimization (monitoring/fallback logic)
- Moderate resource usage
- Default monitor interval: 5s

### Performance Mode
- Prioritizes stable charging performance monitoring
- Emphasizes fast-charging/protocol visibility where exposed
- Preserves hardware charging limits
- Default monitor interval: 3s

### Battery Protection Mode
- Closer temperature monitoring
- Preserves thermal protections
- Avoids unnecessary charging stress (monitoring/alerts focus)
- Protection-focused alerts
- Default monitor interval: 3s

---

## Fast Charge Engine (Real Control, Opt-In)

Unlike a pure monitoring module, FAST CHARGING includes a **Fast Charge Engine** that performs real charging-limit writes when the kernel exposes writable nodes.

How it works:
- **Performance profile** raises `input_current_limit` / `constant_charge_current` only up to the **kernel-advertised maximum** (never above it).
- **Battery Protection profile** lowers the charge current to a configurable percentage of stock.
- **Normal / Balanced** keep stock limits untouched.
- Every write is **verified by read-back**.
- Original values are saved and **automatically restored** on unplug, thermal rollback, profile change, boot, and uninstall.
- Voltage, thermal, BMS, and charging-IC safety nodes are **never** written.

Honest limits:
- Real fast charging is negotiated by the charger IC, battery, cable and adapter. **No userspace module can guarantee a higher charging rate than the hardware/adapter supports.**
- Some kernels/devices expose read-only charging nodes or reject writes (SELinux/root domain/driver lock). In that case the engine reports `DENIED` or `NOT SUPPORTED` and changes nothing.
- Use the original charger and cable for the fastest supported charging.

The engine can be disabled in **Settings → Fast Charge Engine** (default: enabled). Disabling it restores stock values.

---

## Safety Information (Read Before Use)

FAST CHARGING is built to be conservative and device-safe:

- **No forced writes** above kernel-advertised limits; engine writes are bounded, verified, and reversible
- **No writes** to voltage, thermal, BMS, or charging-IC safety nodes
- **No bypass** of thermal restrictions
- **No bypass** of BMS / charging IC protections
- **No modification** of vendor charging protocols
- Reads only available attributes and validates values before displaying
- Displays `N/A` or `NOT SUPPORTED` when data is unavailable
- Power (W) is calculated only when voltage/current units look valid and is labeled as **estimated**

This module is an optimization/monitoring tool, not a replacement for hardware charging protection.

---

## Configuration & Runtime Files

Runtime config/state (created on install/boot):
- `/data/adb/cj7_fast_charging/state.env`
- `/data/adb/cj7_fast_charging/charging.conf`
- `/data/adb/cj7_fast_charging/thermal.conf`
- `/data/adb/cj7_fast_charging/profiles.conf`
- `/data/adb/cj7_fast_charging/status.json` (live snapshot for WebUI)

Module files:
- `/data/adb/modules/cj7_fast_charging/` (Magisk typical)
- Manager-specific module paths may vary for KernelSU/APatch

Logs:
- `/data/local/tmp/cj7_fast_charging.log` (main runtime/install log)
- `<module>/logs/charging.log` (module log copy, when available)

---

## Update Notifications

`module.prop` includes:

```text
updateJson=https://raw.githubusercontent.com/Hafiezanarman/FAST-CHARGING/main/update.json
```

For update notifications to work in Magisk/KernelSU/APatch:
1. Push `update.json` and `CHANGELOG.md` to the `main` branch.
2. Publish a GitHub Release matching the `zipUrl` in `update.json`.
3. Bump `version` and `versionCode` in both `module.prop` and `update.json` for each release.

---

## Troubleshooting

### WebUI shows "--", "No data", or "Connecting..."
1. Open the WebUI from the root manager (KernelSU / APatch / MMRL), not a plain browser. Live data needs a shell bridge.
2. Go to **System → WebUI Bridge Diagnostics** and check **Shell Bridge**, **Data Source**, and **Last Error**.
3. If the bridge is `None`, the page is showing only the packaged snapshot. Open it through the manager.
4. Tap **Re-test Bridge** after granting root or updating the manager.
5. If data is stale, make sure the monitor is running (`/data/adb/cj7_fast_charging/monitor.pid`) or reboot.


### Module installed but WebUI doesn't show
- Confirm your root manager supports module WebUI.
- Confirm the module is enabled and device was rebooted.
- Check that `webroot/index.html` exists in the module directory.

### Dashboard shows "No data" / "Stale data"
- Ensure the module booted and the monitor service is running.
- Check logs:
  - `/data/local/tmp/cj7_fast_charging.log`
- Verify snapshot exists:
  - `/data/adb/cj7_fast_charging/status.json`
- Some devices expose limited power-supply attributes; unavailable values will show as `N/A`.

### Values show N/A
This is expected when the kernel/vendor does not expose a specific attribute (e.g., cycle count, current max, wireless node). The module does not fake telemetry.

### Charger type looks generic
Charger classification depends on kernel-exposed nodes (`usb`, `wireless`, `pd_active`, `real_type`, etc.). The module uses safe heuristics and reports the best-known label.

### Battery temperature seems wrong
Different kernels report temperature in different units (tenths of °C or milli-°C). The module normalizes common formats, but if your device uses a nonstandard format, the raw value may be unavailable or unrecognized (shown as N/A).

---

## Diagnostic Commands

Run in a root shell (su):

```sh
# Module status (terminal view)
sh /data/adb/modules/cj7_fast_charging/scripts/status.sh /data/adb/modules/cj7_fast_charging

# Manual telemetry snapshot (one-shot)
sh /data/adb/modules/cj7_fast_charging/scripts/battery_monitor.sh /data/adb/modules/cj7_fast_charging

# Charger detection
sh /data/adb/modules/cj7_fast_charging/scripts/charger_detect.sh /data/adb/modules/cj7_fast_charging

# View logs
tail -n 100 /data/local/tmp/cj7_fast_charging.log

# Check runtime snapshot
cat /data/adb/cj7_fast_charging/status.json
```

> On KernelSU/APatch, the module path may differ. Use your manager's module directory.

---

## Uninstallation

1. Remove/uninstall the module from Magisk / KernelSU / APatch.
2. Reboot.
3. The module's uninstall script removes its runtime directory:
   - `/data/adb/cj7_fast_charging`

It does **not** modify unrelated system settings.

---

## Development / Build

### Project Structure

```text
FAST-CHARGING/
├── META-INF/
│   └── com/google/android/
│       ├── update-binary
│       └── updater-script
├── module.prop
├── update.json
├── CHANGELOG.md
├── customize.sh
├── service.sh
├── post-fs-data.sh
├── uninstall.sh
├── common/
│   ├── functions.sh
│   ├── detection.sh
│   └── compatibility.sh
├── config/
│   ├── charging.conf
│   ├── thermal.conf
│   ├── profiles.conf
│   └── fastcharge.conf
├── scripts/
│   ├── charging_monitor.sh
│   ├── battery_monitor.sh
│   ├── charger_detect.sh
│   ├── fast_charge_engine.sh
│   ├── safety_engine.sh
│   ├── status.sh
│   └── telemetry_once.sh
├── webroot/
│   ├── index.html
│   ├── css/style.css
│   ├── js/
│   │   ├── app.js
│   │   ├── dashboard.js
│   │   ├── monitor.js
│   │   ├── profiles.js
│   │   └── settings.js
│   └── assets/
│       ├── logo.png
│       └── icons/
└── logs/
    └── .gitkeep
```

### Build (Flashable ZIP)

From the project parent directory:

```sh
cd FAST-CHARGING
zip -r9 ../FAST-CHARGING-v1.0.2.zip .
```

### Validation Checklist
- Shell syntax check (`sh -n`) on all `.sh` scripts
- Verify ZIP contains `META-INF/`, `module.prop`, `service.sh`, `webroot/`
- Test on Magisk / KernelSU / APatch devices
- Confirm no unsupported sysfs writes are performed
- Confirm WebUI reads real telemetry and handles unavailable values safely

---

## Compatibility & Testing Transparency

This project is designed for broad compatibility, but **actual charging telemetry availability depends on device kernel/vendor power-supply drivers**. Some fields (current, cycle count, health, wireless status, PD hints) may be unavailable on certain devices.

Do not claim a specific fast-charging protocol is active unless your device exposes that information.

---

## Developer

**CJ7xGAMING**

- Project: FAST CHARGING
- Version: v1.0.2
- Mission: Power. Stability. Protection.

---

## License

Open-source project (add your preferred license file, e.g. MIT/GPL-3.0, before distribution).
