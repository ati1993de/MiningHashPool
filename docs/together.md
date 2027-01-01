# MiningHashPool Together — direct BCH community mining

**Status: direct-coinbase release in development and isolated native validation; not open for mainnet mining.** / **Status: Direktauszahlungs-Release in Entwicklung und isolierter nativer Validierung; noch kein Mainnet-Mining.**

[Official project page](https://mininghashpool.com/together/) · [Deutsch](https://mininghashpool.com/de/together/) · [Existing SOLO pools](https://mininghashpool.com/)

## English — Direct Coinbase PPLNS

Together is a separate SHA-256d Bitcoin Cash community pool. The planned architecture pays block rewards directly as outputs of the winning block's **coinbase transaction**. There is no operator wallet holding miners' rewards, no deposit, no withdrawal request, and no separate payout transaction. Existing BTC, BCH and VMESH SOLO services are unchanged.

### Proposed reward rules being validated

- Weight comes from the assigned difficulty of unique valid accepted shares, not nominal hashrate, worker count, reported Best Share, stale or duplicate submissions. Equivalent receiving addresses are grouped by their actual payout script.
- The rolling PPLNS window includes up to twice the current network difficulty in accepted work, limited to the preceding 72 hours. The oldest included share can be partially weighted when needed to hit the exact work limit.
- Each mining job commits to a specific immutable payout snapshot **before it is issued**. Shares received afterwards can affect later jobs, not retrospectively change the winning coinbase. Disconnecting does not immediately erase work; it ages out according to the window.
- The operator fee is 0.5% of the actual native block reward (subsidy plus transaction fees), rounded down to whole satoshis. The remaining reward is apportioned deterministically in whole satoshis using largest-remainder rounding among eligible outputs.
- The proposed minimum miner output is 546 satoshis. The proposed cap is 1,023 miner outputs plus one operator fee output. If necessary, the highest eligible weighted work is selected, using a deterministic tie-break. Excluded work is not transferred to the operator; it remains eligible for later snapshots while inside the window. It can expire without payment. There is no accrued withdrawable balance.
- If the rolling window has no eligible recipients, explicitly identified bootstrap jobs use direct SOLO payment to the submitting miner's receiving address minus the same fee. No invented work or guaranteed reward.
- A candidate is not a confirmed block. A coinbase payment is spendable only following BCH's consensus maturity (100 blocks; wallet/node confirmation display can differ by one depending on counting). An orphaned block generates no surviving payout.

Deterministic policy details and test vectors will be finalized against the actual validated implementation before launch. The operator does not guarantee a block, profit, payout or timeline.

### Connection, live metrics and verification

Separate Stratum V1 and encrypted Stratum V2 endpoints are planned. Published connection details will include the real ports, authority key and supported hardware after verification. Do **not** configure miners for Together until the official project page confirms public availability. Use a public BCH address you control, optionally with a worker suffix. Never share a private key or seed phrase.

The public dashboard will report genuine accepted work, hashrate, active workers, Best Share and its ratio to network difficulty (not progress or probability), block status and verifiable canonical coinbase TxIDs, miner-output totals, operator fee, confirmations and maturity status. Individual address statistics remain separate from public worker labels. Missing data will not be represented as zero.

## Deutsch — PPLNS mit direkter Coinbase-Auszahlung

Together bündelt echte SHA-256d-Mining-Arbeit für BCH. Die Blockbelohnung wird direkt in der Coinbase-Transaktion des gefundenen Blocks an teilnehmende Miner verteilt. **Keine Sammelwallet für Miner-Guthaben, keine Einzahlung, kein Auszahlungsantrag, keine separate Auszahlungstransaktion.** Die bestehenden SOLO-Pools bleiben unabhängig.

### Vorgesehene Regeln in technischer Validierung

- Nur eindeutige, gültige, akzeptierte Shares zählen, gewichtet nach zugeteilter Difficulty. Gleichwertige Adressen werden anhand ihres Auszahlungsskripts zusammengefasst.
- Rollierendes PPLNS-Fenster: maximal das Zweifache der aktuellen Netzwerk-Difficulty an gültiger Arbeitsleistung, höchstens 72 Stunden zurück. Der älteste enthaltene Share kann anteilig berücksichtigt werden.
- Jede Job-Coinbase enthält vor Ausgabe verbindlich den jeweiligen Verteilungsschlüssel. Spätere Shares können nur kommende Jobs beeinflussen. Bei Verbindungsabbruch bleibt Arbeit im Fenster, bis sie alters- oder arbeitsbedingt herausfällt.
- Gebühr: 0,5 % der tatsächlichen Blockbelohnung einschließlich Transaktionsgebühren, auf ganze Satoshis abgerundet. Der Rest wird deterministisch nach gewichteter Arbeit mit größtem Rest auf ganze Satoshis verteilt.
- Vorgesehen sind mindestens 546 Satoshis je Miner-Ausgang und höchstens 1.023 Miner-Ausgänge plus ein Gebührenausgang. Bei Überbelegung wird nach höchster berechtigter Arbeitsleistung mit deterministischer Gleichstandsregel ausgewählt. Nicht berücksichtigte Arbeit wird nicht vom Betreiber vereinnahmt; sie kann in späteren Snapshots berücksichtigt werden, solange sie im PPLNS-Fenster liegt. Sie kann ohne Auszahlung herausfallen. Es entsteht kein auszahlbares Sammelguthaben.
- Ohne berechtigte Empfänger im Fenster werden die ausdrücklich gekennzeichneten Start-Jobs als direkte SOLO-Jobs mit gleicher Gebühr an die Adresse des jeweiligen Finders ausgegeben.
- Ein Blockkandidat ist kein bestätigter Block. Coinbase-Ausgänge werden erst nach der BCH-Konsensreife von 100 Blöcken ausgabefähig. Verwaiste Blöcke führen zu keiner dauerhaften Auszahlung.

Exakte Regeln, Testvektoren, geprüfte Stratum-Endpunkte und Schlüssel werden mit dem verifizierten Release veröffentlicht. Keine Ertrags-, Blockfund- oder Auszahlungsgarantie.

### Transparenz

Das Dashboard zeigt reale gemeinsame Hashrate, aktive Worker, gewichtete Arbeit, Team-Best-Share und dessen Verhältnis zur Netzwerk-Difficulty (kein Fortschrittsbalken für einen garantierten Block), Blockstatus und öffentliche Coinbase-Transaktionsnachweise mit Empfängersumme, Gebühr, Bestätigungen und Reife. Fehlende Daten werden nicht als null ausgegeben. Persönliche Adressdaten bleiben getrennt von öffentlichen Workernamen.

[Projektseite](https://mininghashpool.com/de/together/) · [SOLO-Dashboard](https://mininghashpool.com/) · [BCH-Protokoll: Block/coinbase](https://upgradespecs.bitcoincashnode.org/block/) · [Issues](https://github.com/ati1993de/MiningHashPool/issues)
