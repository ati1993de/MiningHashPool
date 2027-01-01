# MiningHashPool Together — Bitcoin Cash community mining

**Status: development / isolated regtest; not yet open for mainnet mining.** / **Status: Entwicklung / isolierter Regtest; noch kein Mainnet-Mining.**

Together is a planned, separate BCH community pool. The existing BTC, BCH and VMESH SOLO services and their connection settings remain unchanged. Do **not** configure a miner for Together until its dedicated endpoints and launch status are published at [MiningHashPool Together](https://mininghashpool.com/together/).

## English

### Goal: find a BCH block together

Together is neither PPS nor SOLO. Participants combine genuine SHA-256d mining work. A share is a proof of work, not an individual payout. If a valid Together block is accepted and remains in the active Bitcoin Cash chain, the eligible round work is used to calculate each participant's proportional entitlement.

- Credit is based on the **assigned difficulty of unique, valid, accepted shares**. Lower-difficulty shares are not worth the same as higher-difficulty shares.
- Receiving addresses are normalized to their actual payout script; multiple worker names and equivalent address formats do not create extra entitlements.
- Work accumulated during a round is not erased just because a worker disconnects. No estimated hashrate, mere connection, rejected/duplicate share, or reported best share is a substitute for accepted work.
- A candidate is not a confirmed block. No payment is earned simply by joining or by reaching a particular best share.
- The intended pool fee is **0.5% of the actual block reward (subsidy and transaction fees)**. The actual reward, fee and payout transaction fees will be disclosed explicitly in verifiable records.
- Intended settlement uses a dedicated Together reward wallet, not existing SOLO wallets or user deposits. Automatic payouts will be enabled only after validation, coinbase maturity, active-chain checks, restart/reorg safety and exact accounting tests. No seed phrase or private key is requested from miners.

Example (illustration, not a prediction): three devices provide 1, 3 and 6 TH/s for the same duration, with corresponding measured accepted work. Their approximately 10%, 30% and 60% shares of work determine the proportions of the distributable reward. Actual payouts use exact recorded difficulty-weighted work, not this simplified nominal-hashrate example.

The probability of finding at least one block with hashrate H for time t at approximately constant difficulty D is approximately 1 − exp(−Ht/(D × 2^32)). Combining hashrate raises the probability for the *team*, not the expected amount per hash. A round can remain unsuccessful for a long time. No profit, block, timeline or payout is guaranteed. Consider energy costs.

### Planned dashboard

- Joint active workers, recent hashrate, best share and network difficulty.
- Individual address lookup and round share of actual accepted work.
- Candidate / accepted / mature / orphaned / payout status and block/transaction verification links.
- Clearly timestamped, separate Together metrics; unavailable data is not displayed as zero.

### Connection and security

Separate **Stratum V1** and native **Stratum V2** are intended; actual ports, Authority-Key and hardware support will be listed only after testing. Use only a public BCH receiving address you control, with an optional unique worker suffix. No account deposits or keys. Do not copy SOLO credentials to unannounced Together endpoints.

If you have questions, use the [project issue tracker](https://github.com/ati1993de/MiningHashPool/issues). Do not publish private contact details or security-sensitive information.

## Deutsch

Together ist ein geplanter, separater BCH-Gemeinschaftspool. Das Ziel ist ein gemeinsamer gültiger Block, dessen Belohnung nach **tatsächlich akzeptierter, difficulty-gewichteter Arbeit** verteilt wird. Eine reine Verbindung, Best Share oder Anzahl der Wallets erzeugt keinen Anspruch. Gleichwertige Adressen werden zu einem Auszahlungsziel zusammengefasst. Offline-Miner verlieren ihre bereits erfasste Rundenarbeit nicht.

Die geplante Poolgebühr beträgt **0,5 %** der tatsächlichen Blockbelohnung (Subsidy und Transaktionsgebühren); Auszahlungskosten werden separat nachvollziehbar gezeigt. Eine eigene Together-Wallet dient ausschließlich den Pool-Erlösen und gereiften Auszahlungen. Die automatische Auszahlungslogik bleibt bis zur erfolgreichen Sicherheitsprüfung deaktiviert. Keine Einzahlungspflicht, kein privater Schlüssel, keine garantierten Erträge. Ein Blockkandidat ist noch kein bestätigter Block.

Das Dashboard soll gemeinsame Hashrate, aktive Worker, Team-Best-Share, persönliche Anteile und überprüfbare Block-/Auszahlungsinformationen zeigen. Separate V1-/V2-Daten und Einrichtung erst nach Freigabe. **Die vorhandenen SOLO-Pools sind weiterhin eigenständig und unverändert.**

[Projektseite](https://mininghashpool.com/together/) · [SOLO-Dashboard](https://mininghashpool.com/) · [BCH-Protokoll: Block/coinbase](https://upgradespecs.bitcoincashnode.org/block/)
