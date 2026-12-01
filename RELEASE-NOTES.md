# Gnomicide 4.1.0 Release Notes

- **1-Click Installer (`GnomicideSetup.exe`)**: Finds WoW Forever automatically, backs up and installs the addon into `Interface\AddOns\Gnomicide`, installs Gnomicide Sync to `%LOCALAPPDATA%\GnomicideSync`, registers tray autostart, and provides a clean Uninstall flow.
- **Seamless Sync Write-Back**: `GnomicideSync` / `GnomicideSyncTray` writes fresh Squad Cloud snapshots right after SavedVariables changes (with settle detection, sharing-lock retry, and `.bak` atomic replacement), avoids timestamp-only rewrite loops, and shows one plain tray message (`"Sync is on. Log out to character select and back for fresh Squad Cloud data."`).
- **SHA256-Verified Self-Update Channel**: Checks `https://gnomicide.itzkore.cz/api/gnomicide.php?a=version` (plus public GitHub release assets when configured) and only replaces addon files while WoW is closed.
- **AddOn Package**: Includes packaged `Gnomicide-4.1.0.zip` and `SHA256SUMS` verification manifest.
