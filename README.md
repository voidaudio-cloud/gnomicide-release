# Gnomicide — WoW Forever Containment Tracker & Desktop App

Gnomicide is a World of Warcraft Forever (`1.60.1`) addon that tracks Horde vs. Gnome PvP containments and syncs Squad Cloud standings to [Squad Cloud](https://gnomicide.itzkore.cz).

## One-File Windows Desktop App (`Gnomicide.exe`)

1. Download **`Gnomicide.exe`** and verify its SHA256 against `SHA256SUMS`.
   *(Windows SmartScreen may ask once on unsigned builds: click `More info -> Run anyway`.)*
2. Double-click **`Gnomicide.exe`** and click **Install & start sync**:
   - Auto-detects your WoW Forever `_forever_` folder (or lets you pick it).
   - Backs up any existing `Interface\AddOns\Gnomicide` folder and installs the addon.
   - Installs itself to `%LOCALAPPDATA%\Gnomicide\Gnomicide.exe`, migrates older installs if present, registers tray autostart, and starts tray sync in the background.
   - Left-click the tray crest icon anytime for status (`Sync now`, `Pause`, `Check for updates`, `Open War Room`, `Start with Windows`, `Uninstall`, `Quit`).
3. Log out to character select and enter world again to pull fresh Squad Cloud data; use `/reload` or exit to flush local kills out.

Manual install option: extract `Gnomicide-<version>.zip` into `Interface\AddOns\`.

## What Gnomicide Sends & Privacy

- Watches `WTF\Account\*\SavedVariables\Gnomicide.lua` without reading or hooking game memory.
- Sends signed containment summaries over HTTPS to `https://gnomicide.itzkore.cz` (`anonymous` mode sends zero character/guild names).
- Writes `pendingSnapToken` and `pendingSnapTokenV2` back safely via atomic replace and `.bak` backup only when standings change.
- Never collects passwords, private whispers, bags, or map coordinates.

## Security & SHA256 Verification

- `Gnomicide.exe` is unsigned; Windows Defender SmartScreen may show a prompt once — click **More info** -> **Run anyway**.
- Verify downloaded files against `SHA256SUMS` before running:
  - PowerShell: `Get-FileHash Gnomicide.exe -Algorithm SHA256`
  - Command Prompt: `certutil -hashfile Gnomicide.exe SHA256`

## Uninstall

Open **`Gnomicide.exe`** and click **Uninstall** (or run `Gnomicide.exe --uninstall`), then pick whether to keep or remove the WoW addon folder.
