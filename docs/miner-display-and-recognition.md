# Miner display preferences and verified active-session recognition / Miner-Anzeige und verifizierte aktive Sitzungen

**Live scope (2 January 2027):** private account display preferences for all six coin/mode combinations; public active-session recognition for the three SOLO pools only. Together's new public recognition hook is not active. The prospective Together finder reward remains inactive; its earliest conditional activation remains 5 January 2027 at 18:00 CET (17:00 UTC), subject to separate signed verification. No change to payout addresses, fees, mining work or custody model.

## English

### Private account preferences: six independent choices

Open [Account](https://mininghashpool.com/account/?lang=en) and select the coin and pool mode (BTC, BCH, VMESH × SOLO, Together). Each preference is independent: anonymous (default), abbreviated receiving address or freely chosen nickname. Explicitly save the selected preference in your authenticated account; it persists across reloads. Changing or saving this **private account display** does not publish an address or nickname, claim a session, prove wallet ownership, change a receiving wallet, or opt a wallet into a public Together lookup. No wallet signature is required for this choice. Mining itself still needs no account.

The [Miner dashboard](https://mininghashpool.com/miner-dashboard/?lang=en) separates SOLO and Together. SOLO lookup shows the existing recorded-address statistics; Together opens the network's separate personal view with its own voluntary consent. A browser-local display selector in a personal lookup remains local to that view; it is not the authenticated account's saved preference or a public label.

### Optional public SOLO recognition — proof of current mining session, not wallet ownership

The public SOLO miner list shows active logical mining sessions from accepted computational work rather than a historical ranking or a device inventory. Anonymous is the default. A miner may explicitly opt into a public label using the authenticated account's claim flow.

1. Choose the correct SOLO network and receiving address in the account, choose the public nickname or partial-address label explicitly, request the optional recognition challenge and copy the generated one-time 31-character worker suffix (`mhpclaim_` followed by 22 URL-safe characters).
2. Use that exact suffix as the worker label on the same supported SOLO connection (after your own receiving address, where the miner combines address and worker). Keep the receiving address, network and payout unchanged. The proof is one fresh, unique accepted share on the exact challenge-bound mining session after the challenge was issued, not a connection, displayed hashrate or generated hash count.
3. Check the recognition status in the account after the proof is accepted. The chosen label is public only under separate consent. The challenge is single-use and expires. Keep the same suffix and active session for named visibility. Recognition terminates on disconnect/reconnect, label change, counter rollback, stale evidence or expiry of the 24-hour grant; it can also be revoked at any time. It does not automatically rebind. A later recognition requires a fresh verified claim. A wallet message signature is not required for this session-recognition flow, but this proves control of an accepted mining session, **not ownership of a receiving wallet, identity, control of funds or authorization to transact**.

Do not enter a recovery phrase, private key or wallet password. No raw address, raw worker name, source IP, claim token or account identifier is published in the list. Only a consent-backed selected nickname or abbreviated address (first seven and last six characters separated by an ellipsis) can be shown; never infer or expose another person's full address. The public blockchain remains public, and activity patterns may correlate; anonymous UI labels are not a guarantee of absolute anonymity.

The direct public list is available on [BTC SOLO EN](https://mininghashpool.com/pool/btc/) / [DE](https://mininghashpool.com/de/pool/btc/), [BCH SOLO EN](https://mininghashpool.com/pool/bch/) / [DE](https://mininghashpool.com/de/pool/bch/) and [VMESH SOLO EN](https://mininghashpool.com/pool/vmesh/) / [DE](https://mininghashpool.com/de/pool/vmesh/). Active session measurements are not all-time wallet rankings, payouts or physical ASIC identifiers. A missing or stale feed must not be interpreted as zero work. This feature does not alter native block eligibility, VarDiff, payout addresses, or share validation.

Read-only public JSON:

| Network | Endpoint |
|---|---|
| BTC | `GET /account/public-miners/BTC/solo` |
| BCH | `GET /account/public-miners/BCH/solo` |
| VMESH | `GET /account/public-miners/VMESH/solo` |

The endpoint is read-only and no-store. The verified envelope includes `coin`, `mode`, `ready`, `fresh`, `sampled_at`, `rows`. Check the expected network/mode, readiness, freshness and sample time before displaying rows. Row fields include `label`, `style`, `active`, `accepted`, `hashrate_hs` and `best_share_diff`. These are current session statistics, not historical total work, payout predictions or a physical device count. Unavailable measurements remain unavailable. No public Together recognition is live; do not infer consent across networks/modes or reuse SOLO claims for Together.

### Together remains separate

The existing [Together voluntary personal wallet lookup](together-personal.md) remains available separately per network with the existing explicit wallet-message-signature ownership proof where supported. The signature-free SOLO session recognition cannot unlock Together wallet statistics or authorize a wallet's public lookup. The private account can remember display preferences for Together, but public naming/recognition for Together awaits the separate signed mining-hook activation. See the [prospective finder-reward notice](FINDER-REWARD-PROPOSAL.md); the existing rule remains in effect.

## Deutsch

### Private Anzeigepräferenzen: sechs unabhängige Einstellungen

Öffne das [Konto](https://mininghashpool.com/account/?lang=de) und wähle Coin und Pool-Art (BTC, BCH, VMESH × SOLO, Together). Jede Einstellung gilt separat: Anonym (Standard), Teiladresse oder eigener Spitzname. Die Auswahl wird ausdrücklich im angemeldeten privaten Konto gespeichert und bleibt nach dem Neuladen erhalten. Speichern veröffentlicht keine Adresse oder Namen, beansprucht keine Sitzung, beweist keinen Wallet-Besitz, ändert keine Empfangswallet und erteilt keine öffentliche Together-Wallet-Freigabe. Für die Anzeigeauswahl ist keine Wallet-Signatur erforderlich; Mining benötigt weiterhin kein Konto.

Das [Miner-Dashboard](https://mininghashpool.com/miner-dashboard/?lang=de) unterscheidet SOLO und Together. SOLO nutzt die bisherige aufgezeichnete Adressstatistik. Together öffnet die eigene freiwillig freigegebene persönliche Ansicht der jeweiligen Blockchain. Deren lokaler Anzeigemodus ist nicht mit der gespeicherten Kontoeinstellung oder einem öffentlichen Label gleichzusetzen.

### Freiwillige öffentliche SOLO-Erkennung — Nachweis der aktuellen Mining-Sitzung, kein Wallet-Eigentumsnachweis

Die öffentliche SOLO-Minerliste zeigt aktive logische Mining-Sitzungen anhand akzeptierter Arbeit, keine historische Rangliste und keine Hardwareinventur. Standardmäßig bleibt die Anzeige anonym. Ein Miner kann im angemeldeten Konto ausdrücklich eine freiwillige öffentliche Erkennung beantragen.

1. Richtiges SOLO-Netz und eigene Empfangsadresse im Konto auswählen, öffentliches Spitznamen- oder Teiladresslabel ausdrücklich wählen, freiwillige Erkennung anfordern und den erzeugten einmaligen 31 Zeichen langen Worker-Suffix kopieren (`mhpclaim_` gefolgt von 22 URL-sicheren Zeichen).
2. Diesen exakten Suffix als Worker-Label der entsprechenden unterstützten SOLO-Verbindung verwenden (bei kombinierten Feldern nach der eigenen Empfangsadresse). Adresse, Blockchain und Auszahlung bleiben unverändert. Entscheidend ist ein neuer, eindeutiger akzeptierter Share der exakt gebundenen Sitzung nach Ausstellung des Challenges, nicht nur eine Verbindung oder angezeigte Hashrate.
3. Nach akzeptiertem Nachweis den Erkennungsstatus im Konto prüfen. Ein öffentliches Label erscheint nur durch separate ausdrückliche Freigabe. Der Challenge ist einmalig und zeitlich begrenzt. Für die benannte Anzeige müssen Suffix und aktive Sitzung gleich bleiben. Die Erkennung endet bei Trennung/Wiederverbindung, Labeländerung, Zählerrückgang, veraltetem Nachweis oder Ablauf der 24-Stunden-Freigabe; Widerruf ist jederzeit möglich. Keine automatische Übertragung; eine neue Erkennung erfordert einen neuen Nachweis. Keine Wallet-Signatur erforderlich; dies beweist die Kontrolle der akzeptierten Mining-Sitzung, **nicht Eigentum an der Wallet, Identität, Kontrolle über Guthaben oder Ausgaberecht**.

Keine Seeds, privaten Schlüssel oder Wallet-Passwörter eingeben. Die Liste veröffentlicht keine Rohadressen, Workernamen, IPs, Claim-Tokens oder Konto-IDs. Nur ein ausdrücklich freigegebener und nachgewiesener Spitzname oder Teiladresslabel (erste sieben und letzte sechs Zeichen, durch Auslassungspunkte getrennt) kann erscheinen; keine Ableitung oder Veröffentlichung vollständiger fremder Adressen. Blockchain-Daten sind öffentlich und charakteristische Aktivitätsmuster können korrelieren. Anonyme Anzeigen sind keine Garantie vollständiger Anonymität.

Auf [BTC SOLO](https://mininghashpool.com/de/pool/btc/), [BCH SOLO](https://mininghashpool.com/de/pool/bch/) und [VMESH SOLO](https://mininghashpool.com/de/pool/vmesh/) ist die aktive Miner-Liste öffentlich verfügbar. Die JSON-Endpunkte stehen oben. Werte beziehen sich auf aktuelle Sitzungen, nicht auf historische Wallet-Ranglisten, garantierte Auszahlungen oder physische Mining-Geräte. Bei fehlenden/veralteten Nachweisen bleiben entsprechende Messwerte nicht verfügbar. Keine Änderung der Mining-Schwierigkeit, Share-Prüfung oder Auszahlung.

Die [freiwillige persönliche Together-Wallet-Abfrage](together-personal.md) bleibt je Netzwerk mit ihrer bestehenden ausdrücklichen Nachrichtensignatur-Freigabe verfügbar, soweit die Wallet diese unterstützt. Die signaturfreie SOLO-Sitzungserkennung schaltet keine Together-Walletdaten frei und erteilt keinen Wallet-Eigentumsnachweis. Private Einstellungen sind für alle sechs Kombinationen speicherbar; öffentliche Together-Erkennung wartet auf eine separat signierte Mining-Hook-Aktivierung. Die [Finderbonus-Vorankündigung](FINDER-REWARD-PROPOSAL.md) ist davon getrennt und weiterhin keine aktive Regel.

## Internal verification / Interne Prüfung

Internal and independently repeated isolated tests covered 24 preference saves and 24 reloads, 12 SOLO loads, real isolated PostgreSQL/TOTP/CSRF account-isolation checks, claim capacity boundaries (8,192 total / 2,048 active), four independent test suites and desktop/mobile Chromium views at 1,440 / 390 pixels. The scoped release checked all 45 existing running mining-service identities remained unchanged; only the approved account/public-list/UI scope was rolled out. Read-only public checks returned HTTP 200 on all three SOLO list APIs with the expected fresh/ready envelope. No real public claims or synthetic production shares were submitted by the verification. Together recognition adapter passed nine isolated native V1 and encrypted V2 standard/extended channel tests, but its hook was not activated on mainnet. This is internal test evidence, not an external security audit, legal clearance, or proof of a real block or payout.

Interne und unabhängig wiederholte isolierte Tests: 24 Speicherungsvorgänge und 24 erneute Seitenaufrufe, 12 SOLO-Aufrufe, echte isolierte PostgreSQL-/TOTP-/CSRF-Mandantentrennungsprüfung, Claim-Grenzen (8.192 insgesamt / 2.048 aktiv), vier unabhängige Prüfsuiten sowie Browseransichten mit 1.440 und 390 Pixeln. Bei der begrenzten Bereitstellung blieben alle 45 verifizierten laufenden Mining-Dienstidentitäten unverändert. Öffentliche Leseprüfungen lieferten HTTP 200 für alle drei SOLO-Listenendpunkte mit erwarteter aktueller Statusstruktur. Keine echten öffentlichen Claims oder künstlichen Produktions-Shares durch die Prüfung. Der Together-Erkennungsadapter bestand neun isolierte native V1-/verschlüsselte V2-Standard-/Extended-Kanaltests, ist aber nicht im Mainnet aktiv. Keine externe Sicherheitsprüfung, Rechtsfreigabe oder Nachweis eines realen Blocks/einer Auszahlung.
