# BTC Together — Bitcoin community mining / Bitcoin-Gemeinschaftspool

[Normal block-tip standby / Kontrollierte kurze Blockwechsel-Pause (DE/EN)](together-stability.md)

[Dashboard (EN)](https://mininghashpool.com/together/btc/) · [Dashboard (DE)](https://mininghashpool.com/de/together/btc/) · [Existing SOLO pools](https://mininghashpool.com/)

BTC Together is an independent non-custodial Bitcoin mainnet mining service using rolling difficulty-weighted PPLNS with direct coinbase outputs. No deposit, pool wallet, withdrawable balance or separate payout transaction. The BTC SOLO pool is unchanged.

[Public direct mining terms (DE/EN)](DIRECT-BTC-PUBLIC-TERMS-DE-EN.txt)

## Connection / Verbindung

| Setting / Einstellung | Value / Wert |
| --- | --- |
| Stratum V1 | `stratum+tcp://mininghashpool.com:4771` |
| Encrypted Stratum V2 | `stratum2+tcp://mininghashpool.com:5771/9bHtJg56ioCNU8yHmTBzxN8NvhfwARqDb429LG8NmsM6pJfv5n6` |
| SV2 authority key | `9bHtJg56ioCNU8yHmTBzxN8NvhfwARqDb429LG8NmsM6pJfv5n6` |
| Username / Benutzer | Your own BTC mainnet address, optionally `.workername` |
| V1 password | `x` |

For V2, require certificate verification; both standard and extended mining channels are supported. No Job Declaration. Use a wallet under your control; P2PKH, P2SH20, P2WPKH, P2WSH and P2TR addresses require native validation. Choose a BTC-only fallback. Never enter private keys or seed phrases.

## Allocation

- Each issued job commits to an immutable valid, unique assigned-work snapshot, refreshed within 15 seconds. The window is at most 72 hours and twice the native network difficulty, with partial oldest work counted exactly. Later shares only affect later jobs. Going offline does not remove retained work.
- The operator receives 0.5%, rounded down in integer satoshis, as a separate output even if the same script also mines.
- At most 1,023 eligible miner outputs, minimum 546 sats per miner output. Select by descending work with deterministic ties; allocate by largest remainder. Excluded work can become eligible while it remains in the window. No accrued wallet balance or forfeiture to the operator.
- If no recipient qualifies, an authenticated miner receives direct bootstrap-SOLO reward less the fee.
- Native Bitcoin SegWit witness commitment is a distinct zero-value nonpaying output. Template selection retains the native dependency-closed ordered transaction prefix with a 48,000-byte coinbase and 4,096-sigop-cost reserve. Any excluded tail fees are deducted from the exact distributed reward and shown separately.
- A native block must remain canonical; coinbase outputs mature at 100 confirmations. A candidate is not a guaranteed payment. The Best Share percentage is the share difficulty divided by network difficulty, not the probability of a future block.

## Verification

Native Bitcoin Core 32.1 isolated Regtest: actual V1 and encrypted V2 standard/extended channel blocks accepted by the node, including witness transactions; exact miner and operator outputs, commitment, duplicate rejection, restart/reorg and maturity verified. Separate capacity fixture: 256 simultaneous V1 sessions, 11,520 synthetic durable ACKs over 90 seconds, exact 256-output snapshot, backup/restore and duplicate rejection. The synthetic capacity fixture is not a mainnet share/earnings record. Internal code/config/storage review is not an external audit or legal approval. Mining pauses on node or storage uncertainty. No guaranteed block, profitability, uptime or earnings.

## Personal dashboard (optional)

[Personal BTC dashboard](https://mininghashpool.com/together/btc/#personal) is live. A full address lookup is permitted only after voluntary, explicit, separately verified BTC consent. The challenge supports native compact P2PKH message signatures only; P2SH, SegWit and Taproot do not have automatic opt-in here. Challenge action and nonce are bound and single-use; opt-out is supported. A BCH or VMESH consent is never copied. Unconsented addresses return a generic not-found response. No owner address was pre-enrolled. The exact HTTPS POST endpoints are `/together-btc-personal-api/v1/lookup`, `/challenge`, `/commit` (no addresses in URLs or GET requests).

## Deutsch

BTC Together verteilt eine gültige native Bitcoin-Blockbelohnung unmittelbar durch die Coinbase-Transaktion. Die 0,5%-Gebühr ist ein separater Output. Es gibt keine Pool-Wallet, Einzahlungen, Guthaben oder gesonderten Auszahlungstransaktionen. Das PPLNS-Fenster umfasst maximal 72 Stunden und zweimal Netzwerk-Difficulty. Maßgeblich ist gültige gewichtete Arbeit, nicht die Anzahl der Geräte oder Wallets. Maximal 1.023 Miner-Outputs ab 546 Sats, darunter oder außerhalb der Auswahl entsteht kein Guthaben. Ohne qualifizierte Empfänger gilt Bootstrap-SOLO abzüglich Gebühr. Ausgeschlossene Transaktionsgebühren aus der nativen Template-Reserve werden transparent ausgewiesen. Reife: 100 Bestätigungen, Reorganisation möglich. Die Best-Share-Prozentanzeige ist kein Fortschritt und keine Gewinnwahrscheinlichkeit.

Dashboard und öffentliche Blocknachweise zeigen nur belegte Daten; tägliche pseudonyme Wallet-Kennungen. Das [persönliche BTC-Dashboard](https://mininghashpool.com/de/together/btc/#personal) ist verfügbar, ausschließlich nach eigener freiwilliger Freigabe und separatem Eigentumsnachweis. Native kompakte Nachrichtensignaturen werden im Selbstservice derzeit nur für klassische P2PKH-Adressen unterstützt; für P2SH, SegWit und Taproot wird die automatische Freigabe ausdrücklich nicht angeboten. Nicht freigegebene Adressen liefern keine persönliche Statistik. Keine Übernahme einer BCH-Freigabe. Interne Tests ersetzen kein externes Sicherheitsaudit oder eine Rechtsprüfung. Keine Ertragsgarantie.

## Interactive session measurements / Interaktive Sitzungsmessung

The cockpit visualizes actual accepted assigned work per currently connected Stratum session/channel. Hashrate is an estimate based on 300 complete seconds of observed work; shorter, stale or uncertain coverage has no rate or size band. Ten size tiers are visual categories, not physical ASIC model identification. Each session has a keyed daily pseudonym, renewed on reconnection/restart; distinctive rate patterns can still correlate, so this is not guaranteed anonymity. No wallet address, IP or worker label is published in this feed. At most 50 current sessions are shown, 10 per page across five pages. The public read-only endpoint is `GET /together-btc-api/v1/sessions?page=1`; check readiness, coverage and timestamp before display. The separate six-step educational animation illustrates the mining process and never creates live shares, blocks or payouts. Existing payout rules and opt-in consent are unchanged.

Die Grafik zeigt tatsächlich akzeptierte gewichtete Arbeit je aktuell verbundener Stratum-Sitzung bzw. Kanal. Hashrate wird erst nach 300 vollständig beobachteten Sekunden geschätzt; bis dahin bleibt sie unbekannt. Zehn Größenklassen zeigen die Messwerte, nicht identifizierte ASIC-Modelle. Die täglich wechselnden Pseudonyme sind keine garantierte Anonymität, charakteristische Leistungsmuster können korrelieren. Maximal 50 aktuelle Sitzungen, 10 je Seite. Lehranimation und Live-Daten sind strikt getrennt; Auszahlungsregeln und freiwillige persönliche Freigaben bleiben unverändert.


> **Prospective / Entwurf – not active / nicht aktiv:** [Proposed Together finder reward / Geplanter Together-Finderbonus](FINDER-REWARD-PROPOSAL.md). Current operating rules remain in effect; no change to existing SOLO or historical blocks.


> **Private display preferences / Private Anzeigepräferenzen:** [DE/EN documentation](miner-display-and-recognition.md). Three authenticated private coin cards explicitly save one global display for both SOLO and Together, preserving legacy separate values until explicit unification. Private display alone is not public consent; a fresh six-digit TOTP may relabel only an already verified exact current own session/group without new proof, expiry extension or membership change. The optional public signature-free single-session or explicit group (2–64) worker-claim recognition is live for SOLO only, not Together; all intended sessions must have exact accepted proof and membership. Together separately supports consent-backed operator-confirmed labels only for exact current signed wallet groups, never individual sessions. See the same guide for the distinction. The existing per-network Together personal wallet consent remains separately signature-based. / Private globale Kontoanzeige je Coin für beide Pool-Arten, bisher getrennte Werte nur ausdrücklich vereinheitlichen; öffentliche signaturfreie Einzel-/Gruppenerkennung (2–64) mit exaktem akzeptiertem Nachweis aller Sitzungen nur SOLO. Together unterstützt separat freigegebene Betreiber-Labels ausschließlich für exakt aktuell signiert verifizierte Wallet-Gruppen, niemals einzelne Sitzungen. Die eigene Together-Wallet-Freigabe bleibt separat und signaturbasiert.

The Connection details / Verbindungsdaten hero shortcut jumps to the existing readiness-gated connection panel. It does not enable a protocol or change mining rules. / Der Sprunglink führt zu den bestehenden verifizierten Verbindungsdaten, ohne Protokolle oder Regeln zu ändern.
