# MiningHashPool Desktop 1.0.0

A native Windows 10/11 x64 monitoring app for the BTC, BCH and VMESH (beta) solo pools. It is not a miner and does not change devices, pools, payouts or wallets.

## Download / Start

Use the [GitHub Releases](https://github.com/ati1993de/MiningHashPool/releases) Windows x64 portable ZIP. Extract it into a writable folder and run MiningHashPool.exe. The bundled .NET runtime requires no separate installation. The EXE is unsigned; verify SHA256SUMS before use. The ZIP contains portable.flag, so optional preferences are stored locally in the data folder; the EXE alone stores preferences in LocalAppData.

### English
- Live, per-coin dashboard, 1m/5m/1h/24h hashrate, active/connected sessions, VarDiff, shares, leaderboard, observed charts and canonical block records.
- Look up your complete public receiving address; optionally save one address for 60-second monitoring, including while minimized to the Windows tray.
- Confirmed-block alerts use only valid hash, positive confirmation count and a fresh verified API. Initial snapshots are baseline-only; persistent deduplication suppresses repeat alerts. Windows notification settings can suppress notifications.
- Links to account/2FA, Bitaxe guide, donations, VargaMesh and MiningHashRent. PowerMining is clearly marked as an affiliate link.
- No credentials, payment functionality or private-key handling. Address telemetry starts 30 December 2026 and can be incomplete. Never enter private keys/seed phrases.
- SOLO mining is probabilistic; shares do not earn payout. VMESH is beta. Block acceptance on standalone VMESH is not yet verified end-to-end.

### Deutsch
- Live-Cockpit mit BTC, BCH und VMESH (Beta), Hashrate-Zeitfenstern, Sitzungen, Shares, VarDiff, anonymisierter Bestenliste, Diagrammen und Blockfunden.
- Vollständige öffentliche Empfangsadresse abrufen oder eine Adresse lokal für die Überwachung alle 60 Sekunden speichern. Tray-Funktion beim Schließen; Beenden über Einstellungen oder Tray.
- Blockfund-Alarm nur bei aktueller Chain-Bestätigung, gültigem Hash und mindestens einer Bestätigung. Ausgangsstand ohne alte Alarme; bereits gesehene Hashes werden gespeichert. Windows kann Benachrichtigungen unterdrücken.
- Verbindungen, Bitaxe-Anleitung, Web-Konto/2FA, Spenden, VMESH, MiningHashRent und deutlich gekennzeichneter PowerMining-Partnerlink.
- Keine Seeds, privaten Schlüssel, Kontopasswörter oder Auszahlungen in der App. Adressstatistiken sind öffentliche Beobachtungen, kein Eigentumsnachweis. Historie vor dem 30.12.2026 kann unvollständig sein.
- SOLO-Mining ist Zufall; Shares sind keine Auszahlungen. VMESH ist Beta; Standalone-Blockannahme nicht vollständig Ende-zu-Ende nachgewiesen.

## Build on Windows
Install .NET 8 SDK. From this directory:
```powershell
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=None -p:DebugSymbols=false -o out
```
Run `out\MiningHashPool.exe --selftest` for the offline block-confirmation, freshness, address-format and persistent deduplication assertions. `--smoketest` exercises the real app and read-only public APIs on an interactive Windows system and saves its own rendered UI images to ui-test/. No actual mining or transactions are performed. The 60-second poll starts only while the normal app runs. 
