# Gnomicide — WoW Forever Containment Tracker & Gnomicide Sync

Gnomicide is a World of Warcraft Forever (`1.60.1`) addon that tracks Horde vs. Gnome PvP containments and syncs shared War Room standings via [Squad Cloud](https://gnomicide.itzkore.cz).

## 1-Click Install (Windows)

1. Download **`GnomicideSetup.exe`** and verify its SHA256 against `SHA256SUMS`.
2. Double-click **`GnomicideSetup.exe`**:
   - Auto-detects your WoW Forever `_forever_` folder (or lets you pick it).
   - Backs up any existing `Interface\AddOns\Gnomicide` folder and extracts the addon.
   - Installs **`GnomicideSync.exe`** and **`GnomicideSyncTray.exe`** into `%LOCALAPPDATA%\GnomicideSync`.
   - Registers autostart and starts **`GnomicideSyncTray.exe`** in your notification tray.
   - Only requests administrator permission if your WoW folder is inside a protected directory such as `Program Files`.
3. When WoW is already running, log out to character select and enter the world again for fresh Squad Cloud data (and use `/reload` or exit to flush local kills out).

Manual install alternative: unzip `Gnomicide-<version>.zip` into `Interface\AddOns\` and run `GnomicideSyncTray.exe` directly.

## What Gnomicide Sync Does & Privacy

- Watches `WTF\Account\*\SavedVariables\Gnomicide.lua` on your PC without touching game memory.
- Sends signed kill-summary packets to `https://gnomicide.itzkore.cz` over HTTPS (`anonymous` summary mode sends no character name or guild).
- Writes `pendingSnapToken` and `pendingSnapTokenV2` back atomically (with `.bak` backup) when standings change.
- Never collects passwords, private whispers, bags, or exact map coordinates.

## Security & SHA256 Verification

- The Windows `.exe` binaries are unsigned; Windows Defender SmartScreen may show a prompt — click **More info** -> **Run anyway**.
- Verify downloaded files against `SHA256SUMS` before running:
  - PowerShell: `Get-FileHash GnomicideSetup.exe -Algorithm SHA256`
  - Command Prompt: `certutil -hashfile GnomicideSetup.exe SHA256`

## Uninstall

Run **`GnomicideSetup.exe`** and click **Uninstall** (or pass `--uninstall` on the CLI). It removes Gnomicide Sync and its autostart registry entry and asks before deleting the WoW addon folder.
