Unofficial **LineageOS 24 (Android 17)** for the Samsung Galaxy Tab S5e. Install guide, status and known issues: [README](https://github.com/anton-scholten/lineageos-galaxy-tab-s5e#readme).

**Coming from 20261122, 20261120 or 20261116: update over the air** (*Settings → System → Updater*), no data is erased.

**What's new since 2026-11-22**
- **December 2026 Android security patch** (2026-12-01).
- **Kernel security fixes**: 8 fixes backported to the 4.9 kernel, including the actively exploited CVE-2025-38352 (CPU timers) and CVE-2024-36971 (network), USB audio and HID fixes, and Qualcomm GPU (CVE-2026-21385) and DSP driver fixes.
- **SD cards**: the exFAT fix for large cards (1 TB) is now LineageOS's own version, which also checks FAT32 cards that were not ejected cleanly and gives the check more time on large cards.
- Latest LineageOS updates (WebView 158, notification shade and recent apps fixes, Bluetooth, media).

Kernel `4.9.337-g4d88c14d44e2`, device tree `6150e11`. Fixes owed upstream: [UPSTREAM.md](https://github.com/anton-scholten/lineageos-galaxy-tab-s5e/blob/main/UPSTREAM.md).
