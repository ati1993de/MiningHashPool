# Together stability update / Together-Stabilitätsupdate

**2 January 2027 / 2. Januar 2027 — active on BCH and VMESH Together. / Aktiv bei BCH und VMESH Together.** BTC Together already had comparable normal-tip standby.

## English

The signed BCH and VMESH Together runtime updates reduce unnecessary gateway restarts during a short, verified normal native chain-tip transition. They do not relax any validation or payout rule.

- Only authenticated, specifically recognized short native tip transitions qualify. The public TCP listener may remain resident for a bounded standby of up to eight seconds.
- While in standby, the pool does not issue mining jobs or admit new mining sessions. Previous connections close; miners must reconnect and receive a newly verified job. A listening TCP socket alone is not proof of mining readiness.
- Stale or unverified jobs/shares are not accepted. Unsafe, malformed, unauthenticated, persistent or otherwise unverified states still fail closed; a gateway can restart where necessary.
- Each pool retains its existing durable accepted-work ledger, immutable payout snapshots and direct Coinbase rules. No historical earnings or block records are rewritten.

**Verification:** Both updated coins passed internal isolated native Stratum V1 and encrypted SV2 standard/extended channel tests, followed by live authenticated job connections without artificial mainnet share submissions. The last observed five natural VMESH tip changes completed without a gateway restart. Existing accepted-work history was preserved. These are scoped technical observations, not a guarantee of zero future restarts or an external security audit. The exact cause of every historical protective restart has not been conclusively established.

The [prospective 16% native-subsidy finder reward](FINDER-REWARD-PROPOSAL.md) is not part of this stabilization and remains inactive until separately signed and verified.

## Deutsch

Die signierten Aktualisierungen für BCH und VMESH Together reduzieren unnötige Gateway-Neustarts bei einem kurzen, verifizierten normalen Wechsel der nativen Blockspitze. BTC Together besaß bereits einen vergleichbaren Standby-Mechanismus. Prüfungen und Auszahlungsregeln wurden nicht gelockert.

- Nur authentifizierte, ausdrücklich erkannte kurze Blockwechsel kommen infrage. Der öffentliche TCP-Listener kann höchstens acht Sekunden im Standby bestehen bleiben.
- Im Standby werden keine Mining-Jobs ausgegeben und keine neuen Mining-Sitzungen zugelassen. Bestehende Verbindungen werden geschlossen; Miner müssen sich erneut verbinden und einen frisch verifizierten Job erhalten. Ein erreichbarer TCP-Port allein beweist keine Mining-Bereitschaft.
- Veraltete oder nicht verifizierte Jobs und Shares werden nicht akzeptiert. Unsichere, fehlerhafte, nicht authentifizierte, länger anhaltende oder anderweitig nicht verifizierte Zustände führen weiterhin zum sicheren Stopp; bei Bedarf startet das Gateway neu.
- Die dauerhafte Historie akzeptierter Arbeit, unveränderlichen Auszahlungssnapshots und direkten Coinbase-Regeln bleiben erhalten. Historische Vergütungen und Blockdaten werden nicht umgeschrieben.

**Prüfnachweis:** Beide aktualisierten Coins bestanden interne isolierte native Stratum-V1- sowie verschlüsselte SV2-Standard- und Extended-Channel-Tests; anschließend wurden echte authentifizierte Job-Verbindungen im laufenden Betrieb ohne künstliche Mainnet-Share-Einreichung geprüft. Bei den letzten fünf beobachteten natürlichen VMESH-Blockwechseln war kein Gateway-Neustart nötig. Die bestehende Historie akzeptierter Arbeit blieb erhalten. Diese begrenzten technischen Beobachtungen sind keine Garantie für künftig ausbleibende Neustarts und keine externe Sicherheitsprüfung. Die genaue Ursache sämtlicher historischer Schutz-Neustarts ist nicht abschließend belegt.

Der [geplante Finderbonus von 16 Prozent der nativen Blocksubvention](FINDER-REWARD-PROPOSAL.md) ist nicht Bestandteil dieser Stabilisierung und bleibt bis zur gesondert signierten und verifizierten Aktivierung inaktiv.
