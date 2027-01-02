# MiningHashPool

> **New / Neu: MiningHashPool Desktop 1.0.0 for Windows x64** — [Download official release](https://github.com/ati1993de/MiningHashPool/releases/tag/desktop-v1.0.0) · [DE/EN app documentation](desktop/README.md). Live pool and address statistics, charts, tray and block notifications. / Live-Pool- und Adressstatistiken, Diagramme, Tray und Blockfund-Alarm.

[Live dashboard](https://mininghashpool.com/) · [Bitaxe setup (EN)](https://mininghashpool.com/guides/bitaxe/) · [Bitaxe-Anleitung (DE)](https://mininghashpool.com/de/ratgeber/bitaxe/) · [Status JSON](https://mininghashpool.com/status.json) · [Detailed statistics API](https://mininghashpool.com/stats-v2/status.json) · [Report a problem](https://github.com/ati1993de/MiningHashPool/issues/new)

Mine Bitcoin, Bitcoin Cash or VargaMesh with a SHA-256d ASIC. Each SOLO port serves **one network**. No account is required. On the existing SOLO ports, the finder receives the block reward directly through the coinbase transaction, less a 0.5% pool fee including transaction fees. Rewards depend on the block remaining on the active chain and the network's maturity rules. Individual shares earn no payout.

## MiningHashPool Together — public BTC, BCH and VMESH community pools

> **Prospective notice / Vorankündigung (not active / nicht aktiv):** [Proposed 16% native-subsidy finder reward and contribution dashboard (DE/EN)](docs/FINDER-REWARD-PROPOSAL.md). Notice verified 2 January 2027, 17:09:25 CET; earliest conditional activation 5 January 2027, 18:00 CET, only after signed verification. Existing rules remain active. / Vorankündigung verifiziert am 02.01.2027, 17:09:25 MEZ; frühestmöglicher bedingter Start 05.01.2027, 18:00 MEZ, erst nach bestätigter signierter Aktivierung. Die bisherige Regel gilt weiter.

**Together stability update (2 January 2027) / Together-Stabilitätsupdate (02.01.2027):** [Normal block-tip standby (DE/EN)](docs/together-stability.md). Short verified chain transitions may keep the listener resident, but never permit stale jobs or new admissions during standby.

BTC, BCH and VMESH run independently. Select the corresponding mainnet wallet and ports; never combine payouts across coins.

| Network | V1 | Encrypted V2 | Dashboard / docs |
| --- | ---: | ---: | --- |
| BTC | 4771 | 5771 | [EN](https://mininghashpool.com/together/btc/) · [DE](https://mininghashpool.com/de/together/btc/) · [Bitcoin documentation](docs/together-btc.md) |
| BCH | 4772 | 5772 | [EN](https://mininghashpool.com/together/) · [DE](https://mininghashpool.com/de/together/) · [BCH documentation](docs/together.md) |
| VMESH | 4773 | 5773 | [EN](https://mininghashpool.com/together/vmesh/) · [DE](https://mininghashpool.com/de/together/vmesh/) · [VMESH documentation](docs/together-vmesh.md) |

BTC Together V1 and encrypted SV2 standard/extended channel jobs were verified from independent external hosts. Coinbase outputs are native Bitcoin outputs; BTC SegWit handling and direct payouts passed native isolated Core 32.1 Regtest. See the BTC guide for its exact authority key, output rules and test scope.

VMESH Together uses a synthetic SHA-256d parent for native VMESH-only AuxPoW; no BTC/BCH reward or parent submission. External V1 and encrypted SV2 standard/extended channel jobs are verified. The stock native mainnet proposal passed without PoW submission; actual native AuxPoW blocks passed on an isolated exact-source test-only low-PoW build, not a stock mainnet block. See the VMESH guide for precise test limits and payout proof.

### Interactive Together dashboards

Each coin has its own responsive DE/EN mining cockpit, original animated ASIC visualizations, ten measured wallet-group hashrate sizes, and the actual change in accepted shares over successive samples. An independent six-step interactive educational flow is explicitly a demonstration, not a live block or share. VMESH illustrates the synthetic parent and native child separately. Individual connected Stratum sessions/channels now have independently measured 5-minute work rates, ten visualization tiers, keyboard-accessible details and a filter. The measured rate remains unavailable until 300 complete seconds of observation; no wallet total is split into invented worker rates. Daily rotating session pseudonyms are not a physical hardware identifier or a guarantee of anonymity; distinctive rate patterns may correlate. The public session list covers at most 50 current sessions across five pages of ten (pool limits 256 V1 / 16 V2). API GET `/together-api/v1/sessions?page=1`, `/together-btc-api/v1/sessions?page=1` and `/together-vmesh-api/v1/sessions?page=1`, with fresh readiness and coverage checks. When stale, the visualization reverts to neutral count-only symbols. Optional personal statistics are separately opt-in per network. Each of the six Together DE/EN pages now has a direct Connection details / Verbindungsdaten shortcut to the existing readiness-gated connection panel; it does not enable a protocol or change payout rules.

### BCH Together

Together is publicly available on BCH mainnet with non-custodial, rolling difficulty-weighted PPLNS and direct coinbase outputs (0.5% fee). No pooled wallet, deposits or separate withdrawal transactions. Immutable before-job snapshots, 72h / 2× difficulty window, 546-sat minimum output, cap 1,023 miner outputs + fee, direct SOLO bootstrap when no recipient qualifies. No guaranteed earnings. Existing SOLO services are unchanged.

- V1: `stratum+tcp://mininghashpool.com:4772`
- Encrypted V2: `stratum2+tcp://mininghashpool.com:5772/9amiFipC5s3Ks7SCesj2iGxKsXSmhtzMiPEV43c7oQf7hZhkH6Y`
- User: your own BCH address (optional `.workername`), password `x` for V1.
- The live dashboard distinguishes active wallets from worker sessions with daily pseudonymous wallet identifiers. New jobs use the explicit BCH Together coinbase tag `/MiningHashPool.com/BCH/Together/`.
- [Exact allocation algorithm](docs/DIRECT-ALGORITHM.md) · [Public terms (DE/EN)](docs/DIRECT-PUBLIC-TERMS-DE-EN.txt) · [Test vectors](docs/DIRECT-ALGORITHM-VECTORS.json).

[Full Together documentation (EN/DE)](docs/together.md) · [Together project page](https://mininghashpool.com/together/)

## Bitaxe and ASIC setup

**Braiins OS:** [Independent setup guide / Einrichtungsanleitung (EN/DE)](docs/braiins-os.md), including BTC SOLO over authenticated SV2 and experimental BCH/VMESH notes. Protocol support is not a Braiins hardware certification.

1. In AxeOS, enter `mininghashpool.com` as the Stratum host and choose a port below. Use Stratum V1 over TCP with TLS off. For a miner with a single URL field, copy the full URL.
2. Replace the placeholder with your own public receiving address on that network. Keep the BCH prefix. Choose a different worker suffix for each device.
3. Set the password to `x`, save and check for accepted shares. Difficulty adjusts automatically.

| Network | Stratum URL | Username example |
| --- | --- | --- |
| Bitcoin | `stratum+tcp://mininghashpool.com:4661` | `YOUR_BTC_ADDRESS.axe01` |
| Bitcoin Cash | `stratum+tcp://mininghashpool.com:4662` | `bitcoincash:YOUR_BCH_PAYLOAD.rig01` |
| VargaMesh (beta) | `stratum+tcp://mininghashpool.com:4663` | `YOUR_VMESH_ADDRESS.rig02` |

**VMESH beta** — End-to-end block acceptance on the standalone VMESH port is still unverified. For BTC and VMESH on a single connection, see [VargaMesh SOLO](#vargamesh-solo).

## Stratum V2 (beta) / Verschlüsseltes Mining

The existing V1 ports remain fully available. For native SV2 firmware, use the separate authenticated Noise NX listeners below. Select your own receiving address and worker as before; use the **coin-specific authority key** and require certificate verification.

| Network | Stratum V1 | Stratum V2 | Public authority key (SV2) |
| --- | ---: | ---: | --- |
| BTC | 4661 | 5661 | `9axgQicKiy9r5k1siKd3bB8MwJZVMco3QP3u6WL9y8zaQ3hLuRD` |
| BCH | 4662 | 5662 | `9asXT2MQcnf1Dr84rqDLRj4g7tw8F2ekpxvw1C47gfxw1YVZXrE` |
| VMESH | 4663 | 5663 | `9bsDWEUxHdD4S7vNA6QZLcMiRsaGCQG93BpDBuFpwcqHqEVbs3h` |

[Complete bilingual V1/V2 setup guide](docs/stratum-v2.md) · [Copy V2 URLs and authority keys (EN)](https://mininghashpool.com/connect/#sv2) · [V2-Daten und Authority-Keys (DE)](https://mininghashpool.com/de/verbinden/#sv2) · [Machine-readable endpoints](https://mininghashpool.com/stratum-v2.json)

Supported: Mining Protocol, Standard and Extended Channels, BIP323 version rolling, per-channel VarDiff, 4-byte Extranonce2. Beta capacity: 16 V2 channels per coin alongside 256 V1 connections. No Job Declaration or custom templates. Both channel types were verified live for all three coins; real Bitaxe 203 and Bitaxe 602 devices with AxeOS 2.15.4 submitted accepted BCH and VMESH shares over SV2. BTC V2 live jobs and accepted physical Bitaxe hardware shares have also been verified (1 January 2027). VMESH work uses an AuxPoW parent; its parent coinbase cannot be used to verify the VMESH payout, which is in the validated child coinbase.

**Deutsch:** V2 auswählen, Host `mininghashpool.com`, passenden V2-Port und öffentlichen Authority-Key verwenden, Zertifikatsprüfung aktivieren. V1 bleibt für ältere Firmware und MRR verfügbar. Mehr dazu in der [Bitaxe-V2-Anleitung](https://mininghashpool.com/de/ratgeber/bitaxe/#sv2-setup).

## Public status API

GET [status.json](https://mininghashpool.com/status.json). Check `updated` (Unix seconds) before displaying data. Choose an entry in `networks` by `symbol`. Each entry includes `stratum.url`, `stratum.listening`, `solo.workers`, `solo.accepted`, `solo.rejected` and `solo.hashrate`. The five-minute estimate can fall to zero between valid shares.

```sh
curl -fsS https://mininghashpool.com/status.json | jq '.networks[] | {symbol, workers: .solo.workers, hashrate: .solo.hashrate}'
```

## Wallet-address dashboard / Adress-Dashboard

> **New / Neu (2 Jan 2027):** [Private display preferences and verified active-session recognition (DE/EN)](docs/miner-display-and-recognition.md). Three authenticated private account coin cards (BTC/BCH/VMESH) explicitly save anonymous (default), masked address or nickname globally for both SOLO and Together on that coin. Legacy per-mode choices remain private and unchanged until explicitly unified. A fresh six-digit TOTP can relabel only an already verified exact current own session/group, with no new proof, expiry extension or new member; anonymous hiding needs no code and preserves the existing proof until expiry. Ordinary public SOLO labels require a separate optional single-session or explicit group (2–64 logical sessions) claim, a fresh one-time worker suffix replacing the old worker name and genuine accepted-share proof from every intended session. Exact confirmed groups expire as a whole if membership changes; no auto-add or wallet ownership claim. No wallet signature needed. A separately audited operator-confirmed canonical recipient mapping with explicit consent is also supported for verified fresh SOLO sessions; this is not wallet ownership or self-service claim bypass. If exact safe joins are unavailable, ordinary verified claims are preserved and attested labels withheld. Active SOLO miner lists are live for BTC, BCH and VMESH. Together now separately supports consent-backed, operator-confirmed **grouped wallet labels** from exact signed current samples on all three coins; no per-session labels or public Together worker-claim activation. Its existing personal wallet lookup remains independently consent-based. / Anzeige je Coin für SOLO und Together im privaten Konto speichern; bisher getrennte Werte nur bewusst vereinheitlichen. Öffentliche Teiladresse/Spitzname nur mit frischem sechsstelligen TOTP und bereits exakt verifizierter eigener Sitzung/Gruppe; anonym ausblenden ohne Code, kein neuer Proof und keine Fristverlängerung; öffentliche SOLO-Einzel-/Gruppenerkennung (2–64 logische Sitzungen) nur freiwillig per exaktem akzeptierten Proof je Sitzung; alten Worker-Suffix ersetzen, keine automatische Gruppenerweiterung oder Wallet-Eigentumsnachweis. Zusätzlich ist eine separat geprüfte, ausdrücklich freigegebene Betreiber-Zuordnung zu einem kanonischen Empfänger für aktuell belegte SOLO-Sitzungen möglich; kein Wallet-Eigentumsnachweis oder Selbstbedienungs-Bypass. Bei nicht sicher zuordenbaren Daten bleiben reguläre Claims erhalten und diese Labels werden vorübergehend ausgeblendet. Zusätzlich sind separat bestätigte, einwilligungsbasierte Together-Wallet-Gruppenlabels bei exakt signierter aktueller Stichprobe verfügbar; öffentliche Together-Worker-Claims bzw. Einzelsitzungslabels noch nicht aktiv.

- **EN:** [Miner dashboard](https://mininghashpool.com/miner-dashboard/?lang=en) — select BTC, BCH or VMESH and enter your full public receiving address to inspect recorded hashrate history, best share, accepted/rejected shares and confirmed blocks. Historical activity before address-specific recording began on 30 December 2026 may be incomplete. No account is required for mining or address lookup; this is public-address telemetry, not proof of wallet ownership.
- **DE:** [Miner-Dashboard](https://mininghashpool.com/miner-dashboard/?lang=de) — Coin und vollständige öffentliche Empfangsadresse auswählen. Zeigt aufgezeichnete Hashrate, Best Share, akzeptierte/abgelehnte Shares sowie bestätigte Blöcke. Historie vor dem 30.12.2026 kann unvollständig sein. Keine Anmeldung zum Mining oder zur Adressabfrage erforderlich; die Abfrage beweist keinen Wallet-Besitz.

Optional: [Account (EN)](https://mininghashpool.com/account/?lang=en) / [Konto (DE)](https://mininghashpool.com/account/?lang=de) for address templates and account security. Never enter private keys or recovery phrases.

## For home miners and pool monitoring

- **Bitaxe / SHA-256 ASICs:** automatic per-connection/channel difficulty (VarDiff), Stratum V1 and encrypted SV2 beta, and version rolling; firmware compatibility can vary. A connected session alone does not prove a miner is submitting valid shares.
- **Independent verification:** [BTC](https://mininghashpool.com/de/pool/btc/), [BCH](https://mininghashpool.com/de/pool/bch/), [VMESH](https://mininghashpool.com/de/pool/vmesh/) dashboards and [statistics JSON](https://mininghashpool.com/stats-v2/status.json) publish freshness, hashrate windows, shares and block records. A blank block list means no verified block is recorded, not a missing payout.
- **Solo mining:** a low pool fee does not improve the odds of solving a network block. Most small miners may receive no reward for a long time. Check your own electricity costs and choose an appropriate same-coin fallback.

## Deutsch: Bitaxe und ASIC einrichten

MiningHashPool ist ein öffentliches SHA-256d-SOLO-Mining-Angebot für BTC, BCH und VMESH (VMESH-Beta, siehe oben). Ein Benutzerkonto ist fürs Mining nicht erforderlich; nutze deine eigene Empfangsadresse mit optionalem `.worker`-Namenszusatz. Die Poolgebühr beträgt 0,5 % einer gültigen Blockbelohnung. Es gibt keine Vergütung pro Share und keine garantierten Erträge.

In AxeOS: Host `mininghashpool.com`, Port **4661** (BTC), **4662** (BCH) oder **4663** (VMESH), Stratum V1, TLS aus, Passwort `x`. Trage nur deine öffentliche Adresse des passenden Netzwerks ein. Nach dem Speichern auf akzeptierte Shares achten. Bei BCH die `bitcoincash:`-Vorsilbe beibehalten.

[Ausführliche Bitaxe-Anleitung](https://mininghashpool.com/de/ratgeber/bitaxe/) · [Hashrate-Miete verstehen](https://mininghashpool.com/de/ratgeber/hashrate-mieten/) · [Live-Dashboard](https://mininghashpool.com/)

## VargaMesh SOLO

[Dashboard](https://mergedsolo.vargamesh.com/) · [Setup guide](https://mergedsolo.vargamesh.com/solo-en.html) · [API](https://mergedsolo.vargamesh.com/pool-api.html) · [Verified blocks](https://mergedsolo.vargamesh.com/live103/blocks.json)

This separate service combines Bitcoin solo mining with VMESH AuxPoW. Fees are **0.1% for BTC** and **1% for VMESH**. Merged mining does not increase Bitcoin block odds.

| Setting | Value |
| --- | --- |
| ASIC URL | `stratum+tcp://mergedsolo.vargamesh.com:3950` |
| AxeOS host and port | `mergedsolo.vargamesh.com` and `3950` |
| Username | `YOUR_BTC_ADDRESS.axe01` |
| Password | Your public VMESH receiving address |

> [!WARNING]
> For a new BTC address without a saved binding, an empty or missing password or lowercase `x` sends the entire VMESH reward to the operator. Existing bindings take priority across workers. Check the binding and latest job in **My miner**. A BTC-only job has no active VMESH template.

Use the [Miningcore feed](https://mergedsolo.vargamesh.com/live103/pools.json) for `pools[].poolStats.poolHashrate` and `connectedMiners`. BTC and VMESH use the same work. Do not sum their rates.

## Support

For connection problems, include the network, miner model, firmware, port, UTC timestamp and a redacted error message in an issue. Never share private keys, seed phrases, account credentials or unredacted logs.
