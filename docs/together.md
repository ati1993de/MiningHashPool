# MiningHashPool Together — direct BCH community mining

[Normal block-tip standby / Kontrollierte kurze Blockwechsel-Pause (DE/EN)](together-stability.md)

**Public mainnet release — 1 January 2027 / Öffentlicher Mainnet-Release – 1. Januar 2027.**

[Live dashboard (EN)](https://mininghashpool.com/together/) · [Live-Dashboard (DE)](https://mininghashpool.com/de/together/) · [Existing SOLO pools](https://mininghashpool.com/)

Together is a separate SHA-256d Bitcoin Cash community pool. Block rewards go directly to selected miners in the winning block's **coinbase transaction**. No operator wallet holds miner rewards; no deposits, account balance, withdrawal requests, or separate payout transactions.

## Connect / Verbinden

| Protocol | Endpoint |
| --- | --- |
| Stratum V1 TCP | `stratum+tcp://mininghashpool.com:4772` |
| Stratum V2 encrypted Noise | `stratum2+tcp://mininghashpool.com:5772/9amiFipC5s3Ks7SCesj2iGxKsXSmhtzMiPEV43c7oQf7hZhkH6Y` |
| V2 public authority key | `9amiFipC5s3Ks7SCesj2iGxKsXSmhtzMiPEV43c7oQf7hZhkH6Y` |

Use your **own BCH P2PKH or P2SH20 receiving address**, optionally with `.workername`. Password: `x` (V1). In AxeOS with separate fields, enter host `mininghashpool.com`, the respective port, your BCH address and (V2 only) the public authority key. V2 supports encrypted standard and extended mining channels. Check firmware support; some ASICs limit coinbase transaction size. Do not use a seed phrase or private key. The existing BTC/BCH/VMESH SOLO ports **4661–4663 and 5661–5663** are unchanged.

## English: direct Coinbase PPLNS rules

- Only unique valid accepted shares count, weighted by **assigned difficulty**. Equivalent addresses are aggregated by their actual payout script. Reported hashrate, mere connection, rejected/duplicate shares and Best Share do not create an entitlement.
- Rolling window: accepted work in the preceding 72 hours, capped at 2× the current native network difficulty. The oldest included share can be partially counted. Each job commits to its payout snapshot before issuance; later work, including the winning share, can affect only subsequent jobs.
- Fee: 0.5% of actual block reward (subsidy and included transaction fees), rounded down in sats, as a separate coinbase output. The operator may also contribute mining work separately.
- Minimum miner output: 546 sats; maximum 1,023 miner outputs plus one fee output. Eligibility uses the work denominator of the whole window. Eligible recipients are ranked by descending work, then deterministic tip/script hash tie-break. The selected recipients divide the net reward proportionally with deterministic largest-remainder rounding. Work below the threshold or beyond the cap may qualify in a later snapshot while within the window, or expire without payment. It is not a custodial cash balance, and the operator receives no extra fee from excluded work.
- When no recipient qualifies, explicitly identified direct SOLO bootstrap jobs pay the authenticated miner the net reward plus the same separate operator fee. No hidden redirection.
- A candidate is not a confirmed or spendable block. Canonical coinbase outputs mature after 100 confirmations, subject to BCH consensus and possible reorganizations. There is no separate pool payout. No profit, block, payment or timeline is guaranteed.

See [exact integer algorithm](DIRECT-ALGORITHM.md), [synthetic test vectors](DIRECT-ALGORITHM-VECTORS.json), and [full public DE/EN operating rules](DIRECT-PUBLIC-TERMS-DE-EN.txt).

### Availability and public verification

The public dashboard shows genuine accepted work, hashrate, active workers, Best Share and its ratio to current network difficulty (not progress or probability), block status and canonical coinbase TxIDs, miner-output totals, fee, confirmation count and maturity. The new wallet overview reports distinct connected and active receiving wallets, logical connected/active sessions, distinct worker labels, and verifiable five-minute work and hashrate per pseudonymous wallet. Wallet aliases are server-keyed, change daily at UTC midnight, and can be linked within that day only; they are not actual address fragments or physical miner counts. No public raw addresses, raw worker names, source IP or device identity; the blockchain itself is public. The mining core does not automatically expose individual address lookup. A separate [voluntary personal dashboard](together-personal.md) allows read-only full-address lookup only for wallets that explicitly opt in. Up to 50 wallet rows with exact total counts and pagination. Missing proof or stale data is reported as unavailable. Public statistics use `GET /together-api/v1/status`, paginated `GET /together-api/v1/blocks?page=1` (pages 1–5), and the anonymized wallet endpoint `GET /together-api/v1/wallets?page=1`; no custody payout endpoint. New mining jobs have the explicit BCH Together coinbase ScriptSig tag `/MiningHashPool.com/BCH/Together/`. Some ASIC dashboards use a generic BTC display label or legacy address encoding for BCH; the verified BCH chain, nBits and exact payout script determine the result.

Capacity: 256 V1 connections (64 per IPv4); 16 V2 connections/channels (16 per IPv4, max 8 channels per connection); 128 proof checks/s sustained with burst 256. New jobs pause if chain sync, storage, security or proof verification is uncertain.

### Validation

Native isolated BCHN regtest: V1 and encrypted V2 standard/extended channel jobs produced real multi-recipient coinbase blocks, exact outputs and fee, mature UTXOs and reorg checks. 2.2 million synthetic accepted-work records tested for deterministic window/restart behavior; 256 isolated V1 clients and 3,840 durable test shares processed in 30 seconds. On mainnet, external V1 subscribe/authorize/job and actual remote Noise-authenticated V2 standard/extended setup/channel/job/prevhash were verified from independent computers against the public endpoints without submitting test shares. Both gate processes remained stable over repeated receipt refreshes. The signed, scoped automatic recovery timer passed its first run; no live VPS reboot was performed. These are technical internal and independently repeated internal tests, **not an external security audit, legal authorization, proof of a real mainnet block, or guarantee of compatibility with every miner**. Qualified legal review is recommended.

## Deutsch: direkte Coinbase-PPLNS-Auszahlung

Together bündelt echte SHA-256d-Arbeit für BCH. Die ausgewählten Miner erhalten ihre Blockausgänge direkt aus der Coinbase-Transaktion; **keine Sammelwallet, Einzahlung, kein Guthabenkonto und keine separate Auszahlungstransaktion.**

- Nur eindeutige gültige akzeptierte Shares zählen, gewichtet nach zugeteilter Difficulty; gleichwertige Adressen werden per Auszahlungsskript zusammengefasst.
- Rollierendes Fenster: maximal 72 Stunden und höchstens das Zweifache der aktuellen nativen Netzwerk-Difficulty an Arbeit. Der älteste Share kann anteilig zählen. Jeder Job bindet vor Ausgabe den Verteilungssnapshot; spätere Shares beeinflussen nur spätere Jobs.
- 0,5 % Gebühr der tatsächlichen Blockbelohnung inklusive enthaltener Transaktionsgebühren, auf Satoshis abgerundet und als separater Coinbase-Ausgang. Auch der Betreiber kann separat mitminern.
- Mindestens 546 Satoshis je ausgewähltem Miner-Ausgang, maximal 1.023 Miner-Ausgänge plus Gebührenausgang. Berechtigung nach Arbeit im gesamten Fenster, Rangfolge nach absteigender Arbeit mit deterministischer Hash-Gleichstandsregel. Die ausgewählten Miner erhalten den verbleibenden Betrag nach gewichteter Arbeit mit exakter Satoshi-Rundung. Nicht ausgewählte Arbeit kann später im Fenster berücksichtigt werden oder ohne Auszahlung herausfallen. Sie ist kein auszahlbares Sammelguthaben, der Betreiber erhält daraus keine zusätzliche Gebühr.
- Ohne berechtigte Empfänger gibt es klar erkennbaren direkten SOLO-Bootstrap mit derselben Gebühr.
- Ein Kandidat ist kein bestätigter Block. Coinbase-Ausgänge werden nach 100 Bestätigungen unter Beachtung der BCH-Konsensregeln ausgabefähig. Reorgs können einen Block verwaisen lassen. Keine Garantie für Blockfund, Gewinn oder Auszahlung.

[Vollständige Betriebsregeln DE/EN](DIRECT-PUBLIC-TERMS-DE-EN.txt) · [Exakter Algorithmus](DIRECT-ALGORITHM.md) · [Synthetische Rundungs-Testvektoren](DIRECT-ALGORITHM-VECTORS.json)

Das Dashboard enthält echte Live-Statistiken, Best-Share-/Difficulty-Verhältnis, Blockstatus und transparente öffentliche Coinbase-Nachweise mit Höhe, Transaktions-ID, Gesamtbeträgen, Gebühren und Reife. Die neue Wallet-Übersicht zeigt verbundene und aktive Wallets getrennt von logischen Verbindungen/Kanälen, eindeutigen Worker-Labels und echter 5-Minuten-Arbeit/Hashrate. Die anonymisierten Wallet-Kennungen wechseln täglich um UTC-Mitternacht und sind innerhalb eines Tages verknüpfbar; sie sind keine echten Adressfragmente und keine physische Gerätezahl. Keine Rohadressen, Workernamen oder IPs, keine persönliche Adressabfrage im Mining-Kern. Eine separate [freiwillige persönliche Ansicht](together-personal.md) ermöglicht die Abfrage ausschließlich ausdrücklich freigegebener Wallets. Neue Jobs tragen den eindeutigen Coinbase-Tag `/MiningHashPool.com/BCH/Together/`. Sicherheits-, Speicher- und Sync-Probleme führen zum kontrollierten Anhalten neuer Jobs. Regtests und interne unabhängige Wiederholung bestanden; keine externe Sicherheitsprüfung oder rechtliche Zulassung behauptet.

[Projektseite](https://mininghashpool.com/de/together/) · [SOLO-Dashboard](https://mininghashpool.com/) · [BCH-Protokoll](https://upgradespecs.bitcoincashnode.org/block/) · [Issues](https://github.com/ati1993de/MiningHashPool/issues)

The signed tag/wallet-activity update preserved the existing immutable ledger and every recorded share, job and payout snapshot before the scoped restart. Native BCHN V1/V2 regtest and 256-session wallet-projection load testing passed.

## Interactive session measurements / Interaktive Sitzungsmessung

The cockpit visualizes actual accepted assigned work per currently connected Stratum session/channel. Hashrate is an estimate based on 300 complete seconds of observed work; shorter, stale or uncertain coverage has no rate or size band. Ten size tiers are visual categories, not physical ASIC model identification. Each session has a keyed daily pseudonym, renewed on reconnection/restart; distinctive rate patterns can still correlate, so this is not guaranteed anonymity. No wallet address, IP or worker label is published in this feed. At most 50 current sessions are shown, 10 per page across five pages. The public read-only endpoint is `GET /together-api/v1/sessions?page=1`; check readiness, coverage and timestamp before display. The separate six-step educational animation illustrates the mining process and never creates live shares, blocks or payouts. Existing payout rules and opt-in consent are unchanged.

Die Grafik zeigt tatsächlich akzeptierte gewichtete Arbeit je aktuell verbundener Stratum-Sitzung bzw. Kanal. Hashrate wird erst nach 300 vollständig beobachteten Sekunden geschätzt; bis dahin bleibt sie unbekannt. Zehn Größenklassen zeigen die Messwerte, nicht identifizierte ASIC-Modelle. Die täglich wechselnden Pseudonyme sind keine garantierte Anonymität, charakteristische Leistungsmuster können korrelieren. Maximal 50 aktuelle Sitzungen, 10 je Seite. Lehranimation und Live-Daten sind strikt getrennt; Auszahlungsregeln und freiwillige persönliche Freigaben bleiben unverändert.


> **Prospective / Entwurf – not active / nicht aktiv:** [Proposed Together finder reward / Geplanter Together-Finderbonus](FINDER-REWARD-PROPOSAL.md). Current operating rules remain in effect; no change to existing SOLO or historical blocks.


> **Private display preferences / Private Anzeigepräferenzen:** [DE/EN documentation](miner-display-and-recognition.md). Three authenticated private coin cards explicitly save one global display for both SOLO and Together, preserving legacy separate values until explicit unification. Private display alone is not public consent; a fresh six-digit TOTP may relabel only an already verified exact current own session/group without new proof, expiry extension or membership change. The optional public signature-free single-session or explicit group (2–64) worker-claim recognition is live for SOLO only, not Together; all intended sessions must have exact accepted proof and membership. Together separately supports consent-backed operator-confirmed labels only for exact current signed wallet groups, never individual sessions. See the same guide for the distinction. The existing per-network Together personal wallet consent remains separately signature-based. / Private globale Kontoanzeige je Coin für beide Pool-Arten, bisher getrennte Werte nur ausdrücklich vereinheitlichen; öffentliche signaturfreie Einzel-/Gruppenerkennung (2–64) mit exaktem akzeptiertem Nachweis aller Sitzungen nur SOLO. Together unterstützt separat freigegebene Betreiber-Labels ausschließlich für exakt aktuell signiert verifizierte Wallet-Gruppen, niemals einzelne Sitzungen. Die eigene Together-Wallet-Freigabe bleibt separat und signaturbasiert.

The Connection details / Verbindungsdaten hero shortcut jumps to the existing readiness-gated connection panel. It does not enable a protocol or change mining rules. / Der Sprunglink führt zu den bestehenden verifizierten Verbindungsdaten, ohne Protokolle oder Regeln zu ändern.
