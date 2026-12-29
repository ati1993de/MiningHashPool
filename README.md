# MiningHashPool

[Live dashboard](https://mininghashpool.com/) · [Connect an ASIC](https://mininghashpool.com/connect/) · [Status JSON](https://mininghashpool.com/status.json) · [Report a problem](https://github.com/ati1993de/MiningHashPool/issues/new)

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
