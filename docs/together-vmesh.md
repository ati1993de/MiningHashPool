# VMESH Together — VargaMesh community mining / VargaMesh-Gemeinschaftspool

[Normal block-tip standby / Kontrollierte kurze Blockwechsel-Pause (DE/EN)](together-stability.md)

[Dashboard (EN)](https://mininghashpool.com/together/vmesh/) · [Dashboard (DE)](https://mininghashpool.com/de/together/vmesh/) · [VargaMesh explorer](https://mempool.vargamesh.com/)

VMESH Together is an independent non-custodial VargaMesh mainnet mining service using rolling difficulty-weighted PPLNS with direct VMESH child-coinbase outputs. No deposit, pool wallet, withdrawable balance or separate payout transactions. Existing VargaMesh SOLO and merged pools remain unchanged.

[Public direct mining terms (DE/EN)](DIRECT-VMESH-PUBLIC-TERMS-DE-EN.txt)

## Connection / Verbindung

| Setting / Einstellung | Value / Wert |
| --- | --- |
| Stratum V1 | `stratum+tcp://mininghashpool.com:4773` |
| Encrypted Stratum V2 | `stratum2+tcp://mininghashpool.com:5773/9cHXimmZ8r1mqx4x4fJiGKFm8zvbK3gNpBh4ZDwNSQBznohrB2w` |
| SV2 authority key | `9cHXimmZ8r1mqx4x4fJiGKFm8zvbK3gNpBh4ZDwNSQBznohrB2w` |
| Username / Benutzer | Your own VMESH mainnet address, optionally `.workername` |
| V1 password | `x` |

Require SV2 certificate verification, standard and extended Mining Protocol channels, no Job Declaration. Use a native-validated VMESH mainnet receiving address (P2PKH version 70, P2SH20 version 50, `vm` Bech32 P2WPKH/P2WSH or Bech32m P2TR) and a same-coin fallback. Never enter private keys or seed phrases.

## Native AuxPoW

VargaMesh Core v0.3.3 uses mandatory AuxPoW from height 1, chain ID 22093, SHA-256d parent proof and native ASERT per-block difficulty with 120-second target. This service produces a VMESH-only synthetic parent header and coinbase proof committed to the VMESH child. It does **not** mine or submit a BTC/BCH parent block and does not pay BTC/BCH rewards. Parent PoW is compared to the native VMESH child target. The child coinbase carries VMESH payouts; the accounting never attributes the parent coinbase output as VMESH income. Explicit child/parent proof IDs and canonical verification are distinct. A pruned unknown canonical parent is marked unavailable, not guessed.

## Allocation

- Each issued job commits to an immutable valid unique assigned-work snapshot, refreshed within 15 seconds. The window is at most 72 hours and twice the native network difficulty, with partial oldest assigned work counted exactly. Later shares only affect later jobs. Going offline does not remove retained work.
- The operator receives 0.5%, rounded down in integer VMESH base units, as a separate output even if the same script also mines.
- At most 1,023 eligible miner outputs, minimum 546 base units per miner output. Select by descending work with deterministic ties; allocate by largest remainder. Excluded work can become eligible while it remains in the window. No accrued wallet balance or forfeiture to the operator.
- If no recipient qualifies, an authenticated miner receives direct bootstrap-SOLO reward less the fee.
- Native template transactions, subsidy, fees, witness commitment, weight and sigops are independently checked. The template guard reserves 178,448 weight units and 4,096 sigop cost for full child and synthetic parent; a dependency-closed native ordered prefix is selected and excluded fees/gross/witness commitment recomputed, with an empty template fallback if necessary. The public status distinguishes excluded transaction fees from the distributed block reward.
- A native block must remain canonical; coinbase outputs mature at 100 confirmations. A candidate is not a guaranteed payment. Best Share percentage is relative to network difficulty, not the probability of a future block.

## Verification

Stock installed VargaMesh Core v0.3.3 accepted a read-only mainnet proposal of a VMESH child with direct multi-output coinbase and synthetic parent proof; no mainnet block submission. Native consensus-path tests used an isolated exact-source build with test-only low proof-of-work difficulty: actual V1 and encrypted V2 standard/extended channel AuxPoW child blocks, witness transactions, exact payouts, maturity, restart, reorg, and malformed parent/child proof rejection. The low-PoW build is not production software, and this is not evidence that a stock binary has mined an actual mainnet or stock testnet block. Capacity fixture: 256 isolated authenticated V1 sessions, 3,840 synthetic durable ACKs over 30 seconds; exact 256-output snapshot, backup and restore, duplicate rejection. Separate external mainnet V1 and encrypted SV2 standard/extended channel jobs are verified; no shares were artificially submitted and no test block counts appear on mainnet. Internal tests and review are not an external audit or legal approval. Mining pauses on node or storage uncertainty. No guaranteed block, profitability, uptime or earnings.

## Personal dashboard (optional)

[Personal VMESH dashboard](https://mininghashpool.com/together/vmesh/#personal) is live. Explicit consent and native compact P2PKH message-signature ownership proof are required; VMESH message magic is used, Bitcoin magic is rejected. Challenge action and nonce are bound and single-use; opt-out is supported. P2SH, SegWit and Taproot do not have automatic opt-in here. BTC/BCH consent is never copied. Unconsented addresses return a generic not-found response. No owner address was pre-enrolled. The exact HTTPS POST endpoints are `/together-vmesh-personal-api/v1/lookup`, `/challenge`, `/commit`; no addresses in URLs or GET requests.

## Deutsch

VMESH Together verteilt eine gültige VMESH-Blockbelohnung unmittelbar durch die Child-Coinbase-Transaktion. Die 0,5%-Gebühr ist ein separater Output. Es gibt keine Pool-Wallet, Einzahlungen, Guthaben oder gesonderten Auszahlungstransaktionen. Das PPLNS-Fenster umfasst maximal 72 Stunden und zweimal Netzwerk-Difficulty. Maßgeblich ist gültige gewichtete Arbeit, nicht die Anzahl der Geräte oder Wallets. Maximal 1.023 Miner-Outputs ab 546 atomaren Einheiten. Ohne qualifizierte Empfänger gilt Bootstrap-SOLO abzüglich Gebühr. Reife: 100 Bestätigungen, Reorganisation möglich. Die Best-Share-Prozentanzeige ist kein Fortschritt und keine Gewinnwahrscheinlichkeit.

Dieser Dienst nutzt das native VMESH-AuxPoW-Verfahren mit einem synthetischen SHA-256d-Parent. Es werden keine BTC- oder BCH-Parent-Blöcke eingereicht und keine BTC/BCH-Belohnungen ausgezahlt. Die Auszahlung ist ausschließlich im VMESH-Child enthalten. Der unveränderte installierte Core hat die lesende Mainnet-Blockvorlage akzeptiert; die nativen Blockfundtests erfolgten isoliert mit einem Test-Build mit niedriger PoW-Difficulty. Kein tatsächlicher Mainnet-Blockfund behauptet.

Dashboard und öffentliche Blocknachweise zeigen nur belegte Daten; tägliche pseudonyme Wallet-Kennungen. Das [persönliche VMESH-Dashboard](https://mininghashpool.com/de/together/vmesh/#personal) ist verfügbar, ausschließlich nach freiwilliger und separat verifizierter VMESH-Freigabe. Automatische kompakte Nachrichtensignaturen werden nur für klassische P2PKH-Adressen unterstützt; P2SH und Witness-/Taproot-Adressen werden im Selbstservice ausdrücklich nicht unterstützt. Nicht freigegebene Adressen liefern keine persönliche Statistik. Keine Übernahme einer BTC- oder BCH-Freigabe. Interne Tests ersetzen kein externes Sicherheitsaudit oder eine Rechtsprüfung. Keine Ertragsgarantie.

## Interactive session measurements / Interaktive Sitzungsmessung

The cockpit visualizes actual accepted assigned work per currently connected Stratum session/channel. Hashrate is an estimate based on 300 complete seconds of observed work; shorter, stale or uncertain coverage has no rate or size band. Ten size tiers are visual categories, not physical ASIC model identification. Each session has a keyed daily pseudonym, renewed on reconnection/restart; distinctive rate patterns can still correlate, so this is not guaranteed anonymity. No wallet address, IP or worker label is published in this feed. At most 50 current sessions are shown, 10 per page across five pages. The public read-only endpoint is `GET /together-vmesh-api/v1/sessions?page=1`; check readiness, coverage and timestamp before display. The separate six-step educational animation illustrates the mining process and never creates live shares, blocks or payouts. Existing payout rules and opt-in consent are unchanged.

Die Grafik zeigt tatsächlich akzeptierte gewichtete Arbeit je aktuell verbundener Stratum-Sitzung bzw. Kanal. Hashrate wird erst nach 300 vollständig beobachteten Sekunden geschätzt; bis dahin bleibt sie unbekannt. Zehn Größenklassen zeigen die Messwerte, nicht identifizierte ASIC-Modelle. Die täglich wechselnden Pseudonyme sind keine garantierte Anonymität, charakteristische Leistungsmuster können korrelieren. Maximal 50 aktuelle Sitzungen, 10 je Seite. Lehranimation und Live-Daten sind strikt getrennt; Auszahlungsregeln und freiwillige persönliche Freigaben bleiben unverändert.


> **Prospective / Entwurf – not active / nicht aktiv:** [Proposed Together finder reward / Geplanter Together-Finderbonus](FINDER-REWARD-PROPOSAL.md). Current operating rules remain in effect; no change to existing SOLO or historical blocks.


> **Private display preferences / Private Anzeigepräferenzen:** [DE/EN documentation](miner-display-and-recognition.md). Three authenticated private coin cards explicitly save one global display for both SOLO and Together, preserving legacy separate values until explicit unification. Private display alone is not public consent; a fresh six-digit TOTP may relabel only an already verified exact current own session/group without new proof, expiry extension or membership change. The optional public signature-free single-session or explicit group (2–64) worker-claim recognition is live for SOLO only, not Together; all intended sessions must have exact accepted proof and membership. Together separately supports consent-backed operator-confirmed labels only for exact current signed wallet groups, never individual sessions. See the same guide for the distinction. The existing per-network Together personal wallet consent remains separately signature-based. / Private globale Kontoanzeige je Coin für beide Pool-Arten, bisher getrennte Werte nur ausdrücklich vereinheitlichen; öffentliche signaturfreie Einzel-/Gruppenerkennung (2–64) mit exaktem akzeptiertem Nachweis aller Sitzungen nur SOLO. Together unterstützt separat freigegebene Betreiber-Labels ausschließlich für exakt aktuell signiert verifizierte Wallet-Gruppen, niemals einzelne Sitzungen. Die eigene Together-Wallet-Freigabe bleibt separat und signaturbasiert.

The Connection details / Verbindungsdaten hero shortcut jumps to the existing readiness-gated connection panel. It does not enable a protocol or change mining rules. / Der Sprunglink führt zu den bestehenden verifizierten Verbindungsdaten, ohne Protokolle oder Regeln zu ändern.
