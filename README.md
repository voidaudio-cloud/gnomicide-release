# Gnomicide v4.1.6 — WoW Forever Containment Tracker & Desktop App

Gnomicide is a WoW Forever (`Interface 16001`, client `1.60.1`) Horde PvP addon that tracks enemy gnome containments and syncs live Squad Cloud standings to [https://gnomicide.itzkore.cz](https://gnomicide.itzkore.cz).

## Getting Started (`Gnomicide.exe`)

1. Download **`Gnomicide.exe`** and verify its digest against `SHA256SUMS`:
   - PowerShell: `Get-FileHash Gnomicide.exe -Algorithm SHA256`
   - Command Prompt: `certutil -hashfile Gnomicide.exe SHA256`
   - *Windows Defender SmartScreen:* unsigned builds prompt once — click **More info** -> **Run anyway**.
2. Double-click **`Gnomicide.exe`** to open the 4-step Install Wizard:
   - **Welcome & Setup:** checks your `_forever_` folder (use `Change...` if needed) and enables Desktop shortcut, Start Menu shortcut, and Start with Windows.
   - **Live Install & Done:** backs up your old addon, installs addon + desktop app, registers Windows Apps & Features, and starts tray sync.
3. Manual addon-only option: extract `Gnomicide-<version>.zip` into `Interface\AddOns\`.

## Why Logout, Enter World & the Oath

- WoW loads SavedVariables when a character enters the world and writes kills on logout or `/reload`.
- Right after installing or updating, **log out to character select -> click Enter World -> click Seal Oath on the HUD (or type `/gnm wizard`) and seal the Oath** so tracking and Squad Cloud opt-in become active.

## How Sync & Shortcuts Work

- Double-clicking **Gnomicide** (Desktop, Start Menu, or `%LOCALAPPDATA%\Gnomicide\Gnomicide.exe`) or left-clicking the tray crest opens the control window (`Folder`, `Sync now`, `Open War Room`, `Pause`, `Check for updates`, `Manage`, `Quit`, and `Help` — Uninstall lives inside `Manage`).
- Watches `WTF\Account\*\SavedVariables\Gnomicide.lua` without reading game memory; zero player coordinates, whispers, bags, or passwords are ever collected.

## Troubleshooting

- **Tray window not opening?** Update to `4.1.6+`, or left-click the tray crest icon and check hidden tray icons near the clock.
- **Standings not updating?** Make sure Sync is not paused, check the WoW folder in `Manage` -> `Repair`, check logs in `%LOCALAPPDATA%\Gnomicide\logs\`, then `/reload` in WoW.

## Manage, Repair & Uninstall

- Open **`Manage`** in the app window (or select Gnomicide in **Windows Apps & Features**) to **Update**, **Repair**, or **Uninstall**. Uninstall lets you keep both your WoW AddOn folder and saved kill history.
