# MiningHashPool

> **New / Neu: MiningHashPool Desktop 1.0.0 for Windows x64** — [Download official release](https://github.com/ati1993de/MiningHashPool/releases/tag/desktop-v1.0.0) · [DE/EN app documentation](desktop/README.md). Live pool and address statistics, charts, tray and block notifications. / Live-Pool- und Adressstatistiken, Diagramme, Tray und Blockfund-Alarm.

[Live dashboard](https://mininghashpool.com/) · [Bitaxe setup (EN)](https://mininghashpool.com/guides/bitaxe/) · [Bitaxe-Anleitung (DE)](https://mininghashpool.com/de/ratgeber/bitaxe/) · [Status JSON](https://mininghashpool.com/status.json) · [Detailed statistics API](https://mininghashpool.com/stats-v2/status.json) · [Report a problem](https://github.com/ati1993de/MiningHashPool/issues/new)

Mine Bitcoin, Bitcoin Cash or VargaMesh with a SHA-256d ASIC. Each port serves **one network**. No account is required. The finder receives the block reward directly through the coinbase transaction, less a 0.5% pool fee including transaction fees. Rewards depend on the block remaining on the active chain and the network's maturity rules. Individual shares earn no payout.

## Bitaxe and ASIC setup

1. In AxeOS, enter `mininghashpool.com` as the Stratum host and choose a port below. Use Stratum V1 over TCP with TLS off. For a miner with a single URL field, copy the full URL.
2. Replace the placeholder with your own public receiving address on that network. Keep the BCH prefix. Choose a different worker suffix for each device.
3. Set the password to `x`, save and check for accepted shares. Difficulty adjusts automatically.

| Network | Stratum URL | Username example |
| --- | --- | --- |
| Bitcoin | `stratum+tcp://mininghashpool.com:4661` | `YOUR_BTC_ADDRESS.axe01` |
| Bitcoin Cash | `stratum+tcp://mininghashpool.com:4662` | `bitcoincash:YOUR_BCH_PAYLOAD.rig01` |
| VargaMesh (beta) | `stratum+tcp://mininghashpool.com:4663` | `YOUR_VMESH_ADDRESS.rig02` |

**VMESH beta** — End-to-end block acceptance on the standalone VMESH port is still unverified. For BTC and VMESH on a single connection, see [VargaMesh SOLO](#vargamesh-solo).

## Public status API

GET [status.json](https://mininghashpool.com/status.json). Check `updated` (Unix seconds) before displaying data. Choose an entry in `networks` by `symbol`. Each entry includes `stratum.url`, `stratum.listening`, `solo.workers`, `solo.accepted`, `solo.rejected` and `solo.hashrate`. The five-minute estimate can fall to zero between valid shares.

```sh
curl -fsS https://mininghashpool.com/status.json | jq '.networks[] | {symbol, workers: .solo.workers, hashrate: .solo.hashrate}'
```

## Wallet-address dashboard / Adress-Dashboard

- **EN:** [Miner dashboard](https://mininghashpool.com/miner-dashboard/?lang=en) — select BTC, BCH or VMESH and enter your full public receiving address to inspect recorded hashrate history, best share, accepted/rejected shares and confirmed blocks. Historical activity before address-specific recording began on 30 December 2026 may be incomplete. No account is required for mining or address lookup; this is public-address telemetry, not proof of wallet ownership.
- **DE:** [Miner-Dashboard](https://mininghashpool.com/miner-dashboard/?lang=de) — Coin und vollständige öffentliche Empfangsadresse auswählen. Zeigt aufgezeichnete Hashrate, Best Share, akzeptierte/abgelehnte Shares sowie bestätigte Blöcke. Historie vor dem 30.12.2026 kann unvollständig sein. Keine Anmeldung zum Mining oder zur Adressabfrage erforderlich; die Abfrage beweist keinen Wallet-Besitz.

Optional: [Account (EN)](https://mininghashpool.com/account/?lang=en) / [Konto (DE)](https://mininghashpool.com/account/?lang=de) for address templates and account security. Never enter private keys or recovery phrases.

## For home miners and pool monitoring

- **Bitaxe / SHA-256 ASICs:** automatic per-connection difficulty (VarDiff), Stratum V1, and version rolling; firmware compatibility can vary. A connected session alone does not prove a miner is submitting valid shares.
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
