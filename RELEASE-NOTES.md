# Gnomicide 4.1.3 Release Notes

- **Crash Logging & In-Window Recovery:** Captures unhandled UI/AppDomain/task exceptions into rolling `%LOCALAPPDATA%\Gnomicide\logs\gnomicide-<date>.log` files, fixes background tray balloon/IPC threading hazards, and renders an inline error screen with **Open log** and **Restart** instead of exiting silently.
- **Autostart & Keep-Alive Resilience:** Adds per-user `GnomicideKeepAlive` scheduled-task recovery alongside Startup Run registration and recovers abandoned IPC locks automatically.
- **In-Game AddOn Heartbeat Warning:** Stamps `appHeartbeatAt` + `appVersion` into SavedVariables and shows a dismissable amber note on the HUD & Sync tab when `Gnomicide.exe` has stopped for 24+ hours.
- **Downloads:** Single `Gnomicide.exe`, `Gnomicide-4.1.3.zip` (addon only, `https://gnomicide.itzkore.cz`), and `SHA256SUMS`.
