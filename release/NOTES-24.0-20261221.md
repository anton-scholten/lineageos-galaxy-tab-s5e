Unofficial **LineageOS 24 (Android 17)** for the Samsung Galaxy Tab S5e. Install guide, status and known issues: [README](https://github.com/anton-scholten/lineageos-galaxy-tab-s5e#readme).

**Coming from 20261208, 20261122 or 20261120: update over the air** (*Settings → System → Updater*), no data is erased.

**What's new since 2026-12-08**
- **Settings no longer crashes for added users** ([#8](https://github.com/anton-scholten/lineageos-galaxy-tab-s5e/issues/8)). The rounded corners switch only allowed the owner's Settings to read it; it is now hidden for other users, where it has no effect.
- **Bluetooth audio**: no more dropouts when the audio codec settings change while music is playing.
- **Audio routing**: Google's fix for older audio drivers replaces LineageOS's interim patch.
- Latest LineageOS updates: time zone data 2026f, updated root certificates, launcher (3x6 home screen grid, app name toggle without restart), Settings, setup wizard, and the camera, music and calendar apps.

Kernel `4.9.337-g4d88c14d44e2` (unchanged), device tree `e675b4e`. Fixes owed upstream: [UPSTREAM.md](https://github.com/anton-scholten/lineageos-galaxy-tab-s5e/blob/main/UPSTREAM.md).
