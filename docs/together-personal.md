# Together — voluntary personal BCH dashboard / freiwilliges persönliches BCH-Dashboard

[Deutsch: persönliche Ansicht](https://mininghashpool.com/de/together/#personal) · [English: personal view](https://mininghashpool.com/together/#personal)

The animated Together cockpit reacts to actual accepted shares and verified block events. It illustrates logical mining sessions, not independently identified physical ASICs. No simulated block discovery or guaranteed progress is shown.

The optional personal profile is a separate, read-only statistics service. **It is publicly readable by anyone who knows the full eligible BCH receiving address, but only after its owner voluntarily opts in.** Mining participation does not opt a wallet in. A non-opted-in address receives no profile. There is no public list of opted-in addresses. The main mining core, its signed payout rules and the private raw ledger are unchanged.

## English

1. Enter your complete BCH receiving address (CashAddr or compatible legacy address). If the owner has opted in, the dashboard displays actual accepted shares, Best Share, five-minute hashrate and verified history, logical worker sessions when available, current eligibility/weight in the immutable PPLNS snapshot and verified personal candidate/coinbase results.
2. To volunteer your own P2PKH wallet, request the single-use consent message, sign that exact message in a compatible BCH wallet, and submit its compact signature. Read the domain, action and expiry before signing. **Never share your private key or seed phrase.** This is a message signature, not a transaction or funds transfer.
3. Opt-out uses the same ownership proof and takes effect immediately on accepted revocation; stale data cannot remain available. Wallets without compatible single-key message signing (e.g. P2SH) require a separately verified manual ownership process before opt-in. Unsupported signatures fail closed.
4. Conditional reward estimates describe the current exact snapshot if a block were found. They are not a balance, entitlement, prediction or payout. A real block is shown only when native canonical proof is available; operator-fee outputs are excluded from personal miner reward totals, even when they use the same script. Coinbase maturity and reorganizations still apply.

### API and privacy

Same-origin HTTPS JSON POST only. Addresses are never placed in the profile URL, page history, or public roster. The HTTP API is separated from the private ledger, consent registry, cryptographic keys and node credentials. Public lookup is bounded and rate limited, no-store, exact profile fields only, no raw worker names, source IP or identifying device data. Stale or missing proof is unavailable rather than an invented zero. Up to 128 opted-in wallets; challenges expire after 300 seconds, are single-use and bound to the exact address/action/domain.

| Operation | Exact path | Body fields |
|---|---|---|
| Profile | `/together-personal-api/v1/lookup` | `address` |
| Consent challenge | `/together-personal-api/v1/challenge` | `address`, `action` (`opt-in` / `opt-out`) |
| Confirm consent/revocation | `/together-personal-api/v1/commit` | `address`, `action`, `nonce`, `signature`, `consent: true` |

Do not automate repeated lookups of third-party wallets. Public lookup does not prove that the viewer owns a wallet. The chain itself is publicly visible. The separate opt-in service was tested using native BCH message-signature verification, expiry/replay and revocation tests, exact per-script native coinbase proof and real read-only live-profile checks. It is not a wallet or payout service.

## Deutsch

Der animierte Mining-Cockpit zeigt echte akzeptierte Shares und verifizierte Blockereignisse. Die kleinen ASIC-Darstellungen stehen für logische Mining-Sitzungen, nicht für unabhängig identifizierte physische Geräte. Es gibt keine simulierten Blockfunde oder garantierten Fortschrittsanzeigen.

**Das persönliche Dashboard ist nur für ausdrücklich freiwillig freigegebene Wallets sichtbar. Jeder, der die vollständige freigegebene BCH-Adresse kennt, kann danach die Mining-Statistik abrufen.** Mining allein ist keine Einwilligung; es gibt keine öffentliche Liste der freigegebenen Adressen.

- Vollständige BCH-Adresse eingeben und bei bestehender Freigabe echte persönliche Shares, Best Share, Hashrate, Verlauf, logische Sitzungen, PPLNS-Anteil und nachweisbare Block-/Coinbase-Ergebnisse ansehen.
- Eigene P2PKH-Wallet freiwillig freigeben: exakte einmalige Nachricht anfordern, in kompatiblem BCH-Wallet signieren und die Signatur einreichen. Domain, Aktion und Ablaufzeit prüfen. **Niemals privaten Schlüssel oder Seed eingeben.** Keine Transaktion oder Zahlung.
- Der Widerruf erfolgt ebenfalls mit nachgewiesenem Wallet-Besitz und wirkt unmittelbar. Bei P2SH oder inkompatiblen Signaturen ist ein separat geprüfter manueller Besitznachweis erforderlich; keine automatische Freigabe ohne Beweis.
- Ein möglicher Mineranteil am aktuellen Snapshot ist ausdrücklich nur bedingt, falls ein gültiger kanonischer Block gefunden wird. Kein Guthaben, keine zugesicherte Auszahlung. Betreibergebühren bleiben getrennt, auch bei gleichem Auszahlungsskript.
- Adressen stehen nicht in URL oder Browserhistorie; es werden keine Roh-Workernamen, IP-Adressen oder Geräteidentitäten ausgegeben. Der getrennte Dienst hat keine Zugriffsmöglichkeit auf Wallet-Schlüssel oder Auszahlungsfunktionen. Veraltete oder nicht belegbare Daten werden nicht als null ausgegeben.

[Gemeinsame Mining-Regeln](together.md) · [Exakte PPLNS-Aufteilung](DIRECT-ALGORITHM.md)


> **Prospective / Entwurf – not active / nicht aktiv:** [Proposed Together finder reward / Geplanter Together-Finderbonus](FINDER-REWARD-PROPOSAL.md). Current operating rules remain in effect; no change to existing SOLO or historical blocks.


> **Private display preferences / Private Anzeigepräferenzen:** [DE/EN documentation](miner-display-and-recognition.md). Three authenticated private coin cards explicitly save one global display for both SOLO and Together, preserving legacy separate values until explicit unification. Private display alone is not public consent; a fresh six-digit TOTP may relabel only an already verified exact current own session/group without new proof, expiry extension or membership change. The optional public signature-free single-session or explicit group (2–64) worker-claim recognition is live for SOLO only, not Together; all intended sessions must have exact accepted proof and membership. Together separately supports consent-backed operator-confirmed labels only for exact current signed wallet groups, never individual sessions. See the same guide for the distinction. The existing per-network Together personal wallet consent remains separately signature-based. / Private globale Kontoanzeige je Coin für beide Pool-Arten, bisher getrennte Werte nur ausdrücklich vereinheitlichen; öffentliche signaturfreie Einzel-/Gruppenerkennung (2–64) mit exaktem akzeptiertem Nachweis aller Sitzungen nur SOLO. Together unterstützt separat freigegebene Betreiber-Labels ausschließlich für exakt aktuell signiert verifizierte Wallet-Gruppen, niemals einzelne Sitzungen. Die eigene Together-Wallet-Freigabe bleibt separat und signaturbasiert.
