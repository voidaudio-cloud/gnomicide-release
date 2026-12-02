# Gnomicide 4.1.6 Release Notes

- **Dossier Filter Pill & Header Alignment (`DossierDetail.lua`, `RegistryTab.lua`):** Fixed pill label collisions (`Combat`, `Zones`, `Squad`, `Tracked only`) and responsive layout inside the 300px dossier panel, plus chevron button text margins.
- **Squad Cloud Integrity & Health (`gnomicide_lib.php`, `gnomicide_board.php`, `gnomicide_ops.php`):** Rejects unauthenticated `OP:ANON` summary count inflation (`422 anon_kills_required`), reconciles aggregate board totals with operative/zone breakdowns, keeps dossier rank/XP consistent, and reports degraded health when storage is read-only.
- **War Room Copy Fallback, AddOn Sends & Share Cards, Installer Safety:** Adds textarea `execCommand("copy")` fallback for HTTP/restricted browsers, verifies `SendAddonMessage`/`SendChatMessage` returns, shares the selected Specimen/Case/Operative row card cleanly, and fails closed if embedded addon zip payload is missing.
- **Downloads:** Single `Gnomicide.exe`, `Gnomicide-4.1.6.zip` (addon only, `https://gnomicide.itzkore.cz`), and `SHA256SUMS`.
