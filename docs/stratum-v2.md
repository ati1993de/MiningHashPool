# Stratum V1 & V2 – MiningHashPool

[Normal block-tip standby / Kontrollierte kurze Blockwechsel-Pause (DE/EN)](together-stability.md)

[English](#english) · [Deutsch](#deutsch) · [Live connect](https://mininghashpool.com/connect/#sv2) · [Verbindungsdaten](https://mininghashpool.com/de/verbinden/#sv2) · [JSON endpoints](https://mininghashpool.com/stratum-v2.json)

## English

BTC, BCH and VMESH have separate Stratum V1 and authenticated Stratum V2 Mining Protocol endpoints. V2 is a beta service; existing V1 mining remains unchanged.

| Coin | V1 TCP port | V2 Noise port | Public authority key |
| --- | ---: | ---: | --- |
| BTC | 4661 | 5661 | `9axgQicKiy9r5k1siKd3bB8MwJZVMco3QP3u6WL9y8zaQ3hLuRD` |
| BCH | 4662 | 5662 | `9asXT2MQcnf1Dr84rqDLRj4g7tw8F2ekpxvw1C47gfxw1YVZXrE` |
| VMESH | 4663 | 5663 | `9bsDWEUxHdD4S7vNA6QZLcMiRsaGCQG93BpDBuFpwcqHqEVbs3h` |

### Full Stratum V2 URLs

**BTC**

```text
stratum2+tcp://mininghashpool.com:5661/9axgQicKiy9r5k1siKd3bB8MwJZVMco3QP3u6WL9y8zaQ3hLuRD
```

**BCH**

```text
stratum2+tcp://mininghashpool.com:5662/9asXT2MQcnf1Dr84rqDLRj4g7tw8F2ekpxvw1C47gfxw1YVZXrE
```

**VMESH**

```text
stratum2+tcp://mininghashpool.com:5663/9bsDWEUxHdD4S7vNA6QZLcMiRsaGCQG93BpDBuFpwcqHqEVbs3h
```

Select the protocol as **SV2** in your compatible miner. If separate settings are offered, enter host `mininghashpool.com`, the coin-specific port and authority key above. Require certificate authentication. SV2 uses Noise NX rather than TLS. Never disable verification to work around an authority-key mismatch.

Use your **own public mainnet receiving address** as the user identity, optionally with a unique worker suffix:
- BTC: `YOUR_BTC_ADDRESS.bitaxe01`
- BCH: `bitcoincash:YOUR_BCH_PAYLOAD.bitaxe01`
- VMESH: `YOUR_VMESH_ADDRESS.bitaxe01`

SV2 does not use a pool password; if the firmware requires a password field, use `x` (not any account password). Keep V1 for legacy firmware and MRR: TCP ports 4661/4662/4663, password `x` or the supported V1 difficulty options.

### Bitaxe / AxeOS

1. Confirm your firmware actually offers Stratum V2 (SV2).
2. Choose Extended or Standard channel. Extended is appropriate for a compatible Bitaxe and allows the miner to see coinbase data.
3. Enter the matching coin, V2 port, public authority key and your wallet identity. Enable certificate verification.
4. Save, restart the device if required, and check accepted shares on the device and in the [address dashboard](https://mininghashpool.com/miner-dashboard/?lang=en).
5. If SV2 is unavailable on your firmware, use the same coin's V1 port. Do not mix protocols or networks.

### Verified capabilities and limits

- Authenticated Noise NX transport, Standard and Extended Mining Channels, BIP323 version rolling and per-channel VarDiff. Extended Extranonce2 size: four bytes.
- Initial V2 capacity: 16 channels per coin, up to 8 per V2 connection; the existing 256 V1 connections per coin are preserved.
- V1 and both V2 channel types verified against live mainnet jobs for all three networks.
- Real BCH and VMESH shares successfully submitted and accepted with Bitaxe 203 and Bitaxe 602 running AxeOS 2.15.4. BTC live job handshake is verified; an actual BTC V2 hardware share remains to be demonstrated.
- Job Declaration, custom block templates, and aggregated worker identity extensions are not enabled. Use independent channels/worker identities.
- VMESH is AuxPoW parent work. Its parent coinbase may show zero sats or unknown outputs in a Bitcoin-focused miner UI. The validated VMESH **child** coinbase determines VMESH payout; this is not a BTC reward. Mainnet block acceptance is distinct from accepted shares.
- The 0.5% solo pool fee and optional verified donation settings are unchanged. Shares themselves earn no payout. A block candidate or an accepted share is not a confirmed block.
- [Status JSON](https://mininghashpool.com/status.json) and [statistics API](https://mininghashpool.com/stats-v2/status.json) report pool and worker telemetry. [Stratum V2 JSON](https://mininghashpool.com/stratum-v2.json) documents configured capabilities, not real-time V2 availability.

## Deutsch

BTC, BCH und VMESH sind über jeweils eigene Stratum-V1- sowie authentifizierte Stratum-V2-Mining-Ports erreichbar. V2 ist zunächst Beta; die bestehenden V1-Ports bleiben vollständig verfügbar.

| Coin | V1 TCP port | V2 Noise port | Public authority key |
| --- | ---: | ---: | --- |
| BTC | 4661 | 5661 | `9axgQicKiy9r5k1siKd3bB8MwJZVMco3QP3u6WL9y8zaQ3hLuRD` |
| BCH | 4662 | 5662 | `9asXT2MQcnf1Dr84rqDLRj4g7tw8F2ekpxvw1C47gfxw1YVZXrE` |
| VMESH | 4663 | 5663 | `9bsDWEUxHdD4S7vNA6QZLcMiRsaGCQG93BpDBuFpwcqHqEVbs3h` |

Die vollständigen V2-URLs findest du oben. Wähle im Miner **SV2**, Host `mininghashpool.com`, passenden Port sowie öffentlichen Authority-Key. Zertifikatsprüfung aktivieren. V2 verwendet Noise NX und **kein TLS**. Die Prüfung niemals abschalten, um eine nicht passende Authority zu umgehen.

### Einrichtung und wichtige Hinweise

1. Firmware auf Unterstützung für Stratum V2 prüfen. In AxeOS den Kanaltyp Extended oder Standard wählen.
2. Deine eigene öffentliche Mainnet-Adresse des passenden Coins eintragen; optional pro Gerät einen eindeutigen Worker-Namen anhängen, z. B. `.axe01`. Bei BCH die Vorsilbe `bitcoincash:` beibehalten.
3. V2 benötigt kein Pool-Passwort. Falls die Oberfläche ein Passwortfeld verlangt, `x` eingeben, nicht dein Kontopasswort.
4. Speichern, bei Bedarf den Miner neu starten und angenommene Shares im [persönlichen Dashboard](https://mininghashpool.com/miner-dashboard/?lang=de) prüfen.
5. Ältere Miner und MRR weiterhin über V1 betreiben: BTC 4661, BCH 4662, VMESH 4663, TCP ohne TLS und Passwort `x` bzw. bestehende V1-Difficulty-Optionen.

**Technik:** Noise NX mit Zertifikatsprüfung, Standard- und Extended-Channels, BIP323-Version-Rolling und VarDiff je Kanal, vier Byte Extranonce2. V2-Beta: 16 Kanäle je Coin, maximal 8 je V2-Verbindung. V1 behält 256 Verbindungen je Coin. Keine Job Declaration, eigenen Blockvorlagen oder aggregierten Worker-Identity-Erweiterungen.

**Praxistest:** Alle drei Coins lieferten echte Mainnet-Jobs über V1 und beide V2-Kanaltypen. BCH und VMESH lieferten zusätzlich echte akzeptierte Shares mit zwei Bitaxe-Geräten und AxeOS 2.15.4. BTC-V2-Handshake und Jobs sind geprüft, der physische BTC-Share-Test steht noch aus. Fehlende oder null Ausgänge bei VMESH im Bitcoin-Miner sind beim AuxPoW-Parent erwartbar: Die VMESH-Auszahlung steht in der validierten Child-Coinbase.

0,5 % SOLO-Poolgebühr unverändert; einzelne Shares sind keine Auszahlung oder Blockfundgarantie. Keine privaten Schlüssel, Seeds oder Kontopasswörter eingeben.

- [DE: Verbindung und Authority-Keys](https://mininghashpool.com/de/verbinden/#sv2)
- [DE: Bitaxe-V2-Anleitung](https://mininghashpool.com/de/ratgeber/bitaxe/#sv2-setup)
- [EN: Bitaxe V2 setup](https://mininghashpool.com/guides/bitaxe/#sv2-setup)
- [Stratum V2 Mining Protocol specification](https://stratumprotocol.org/specification/05-mining-protocol/)
- [Official AxeOS API docs](https://github.com/bitaxeorg/ESP-Miner/blob/master/readme.md#axeos-api)


> **Prospective / Entwurf – not active / nicht aktiv:** [Proposed Together finder reward / Geplanter Together-Finderbonus](FINDER-REWARD-PROPOSAL.md). Current operating rules remain in effect; no change to existing SOLO or historical blocks.
