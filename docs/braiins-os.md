# MiningHashPool + Braiins OS / Einrichtungsanleitung

[English](#english) · [Deutsch](#deutsch) · [Current connection settings / Verbindungsdaten](https://mininghashpool.com/connect/) · [Braiins configuration](https://academy.braiins.com/braiins-os/configuration)

Independent configuration guide, checked 2 January 2027. Not an official Braiins integration, certification or hardware compatibility guarantee. No firmware changes are required for an already compatible device.

## English

### 1. Before you start

- Check your exact ASIC model, control board and Braiins OS version against the [official supported hardware table](https://academy.braiins.com/braiins-os/technical-resources).
- BTC is the recommended starting point: MiningHashPool publishes SHA-256d jobs over Stratum V1 and encrypted SV2 Mining Protocol. Existing clients have verified jobs and shares, including Bitaxe hardware; this is protocol-level compatibility evidence, **not an end-to-end Braiins OS device test**.
- BCH and VMESH are experimental choices with Braiins OS. Neither has been demonstrated on Braiins hardware by this guide; Bitcoin-focused firmware may reject them or display misleading reward information. VMESH requires native child AuxPoW; a parent job is not a Bitcoin payout.
- Record your current pool URLs, usernames and group priorities privately, so you can restore them. Test one device first. Do not change firmware, power, cooling or security settings merely to configure a pool.

### 2. Configure BTC SOLO

Open the miner's local management interface and select **Configuration → Pools** (labels may vary with release). Choose one available pool entry; keep your existing settings available for rollback.

| Field | Example |
| --- | --- |
| Pool URL (recommended, encrypted V2 beta) | `stratum2+tcp://mininghashpool.com:5661/9axgQicKiy9r5k1siKd3bB8MwJZVMco3QP3u6WL9y8zaQ3hLuRD` |
| User / worker | `YOUR_BTC_ADDRESS.asic01` |
| Password, if required by the interface | `x` |

Replace the entire wallet placeholder with your own valid public Bitcoin mainnet receiving address. The suffix is optional; use a different worker name on each device. Never enter a seed, private key or account password. No MiningHashPool account is required for SOLO.

The V2 URL syntax is documented in [Braiins Academy](https://academy.braiins.com/braiins-pool/btc-mining-setup). The final URL component is the pool's public authority key. Check it against the current [MiningHashPool endpoint JSON](https://mininghashpool.com/stratum-v2.json) before saving. Keep authentication enabled; do not strip the key or bypass a verification failure. SV2 uses its own encrypted transport (Noise NX), not Stratum V1 TLS. The pool supports standard and extended mining channels, not Job Declaration.

If your firmware requires V1, the BTC SOLO URL is `stratum+tcp://mininghashpool.com:4661`. V1 is **unencrypted and unauthenticated**. Do not set it as an automatic fallback for a security-sensitive V2 configuration: a broken V2 connection could otherwise cause an insecure downgrade. Do not assume the listed V1 port supports TLS.

### 3. Other networks — experimental on Braiins OS

| SOLO network | Plain V1 URL | Encrypted V2 beta URL | User example |
| --- | --- | --- | --- |
| BCH | `stratum+tcp://mininghashpool.com:4662` | `stratum2+tcp://mininghashpool.com:5662/9asXT2MQcnf1Dr84rqDLRj4g7tw8F2ekpxvw1C47gfxw1YVZXrE` | `bitcoincash:YOUR_BCH_PAYLOAD.asic01` |
| VMESH | `stratum+tcp://mininghashpool.com:4663` | `stratum2+tcp://mininghashpool.com:5663/9bsDWEUxHdD4S7vNA6QZLcMiRsaGCQG93BpDBuFpwcqHqEVbs3h` | `YOUR_VMESH_ADDRESS.asic01` |

Use the correct network's own receiving address; retain the BCH CashAddr prefix and use a VMESH mainnet address for VMESH. Both alternatives require a deliberate device trial; do not deploy to an entire fleet or silently switch across networks. If firmware rejects the job or fails to accept shares, restore the former pool. For VMESH, the parent coinbase may have unexpected or zero displayed rewards; only the validated native VMESH child coinbase establishes VMESH payment. Accepted work is not proof of block acceptance.

### 4. SOLO or Together?

SOLO and Together are separate services, not interchangeable ports.

- SOLO: 4661/4662/4663 (V1), 5661/5662/5663 (encrypted V2). The valid block finder's reward is assigned in the native coinbase, less a 0.5% pool fee; individual shares earn no payout.
- Together: BTC, BCH and VMESH each have their own difficulty-weighted PPLNS/direct native coinbase distribution rules and 0.5% fee. Eligibility, minimum outputs and bootstrap rules vary according to the published terms; accepted work does not guarantee a payment. Use the coin's own [BTC Together](https://mininghashpool.com/together/btc/), [BCH Together](https://mininghashpool.com/together/) or [VMESH Together](https://mininghashpool.com/together/vmesh/) settings and authority key. Do not reuse the SOLO key with a Together port. Braiins OS has not been independently hardware-tested for these modes by this guide.

Block rewards are subject to canonical chain confirmation and coinbase maturity; there is no guaranteed income. The Braiins OS firmware development fee is separate from the MiningHashPool pool fee. Consult [Braiins' current firmware fee and license information](https://braiins.com/os-firmware) for your hardware and version; do not assume any Braiins Pool promotion applies to this independent pool.

### 5. Confirm the connection

1. Save the selected pool configuration. If needed, use the firmware's normal apply/reconnect procedure.
2. Check that the intended pool becomes active and that accepted shares increase; local hashrate alone does not demonstrate pool acceptance.
3. Check your selected coin and full receiving address in the [MiningHashPool address dashboard](https://mininghashpool.com/miner-dashboard/?lang=en) and the [public status JSON](https://mininghashpool.com/status.json). A low hashrate estimate can be temporarily zero between shares.
4. If the pool is dead, verify the hostname, protocol, port, authority key, DNS and device clock. Inspect BOSminer logs and the official [troubleshooting guide](https://academy.braiins.com/braiins-os/faqs/troubleshooting). Restore your previous configuration if the trial remains unsuccessful. Report only redacted logs, miner model, firmware version, network, port and UTC timestamp via [issues](https://github.com/ati1993de/MiningHashPool/issues).

## Deutsch

### 1. Vor dem Start

Diese Anleitung ist unabhängig von Braiins und keine offizielle Zertifizierung. Prüfe Modell, Steuerplatine und Firmwareversion in der [offiziellen Kompatibilitätsliste](https://academy.braiins.com/braiins-os/technical-resources). BTC ist der empfohlene Einstieg: Verifizierte Pool-Jobs und akzeptierte Shares belegen die Protokollfunktion, nicht einen erfolgreichen Test mit einem physischen Braiins-OS-Gerät. BCH und VMESH sind mit Braiins OS experimentell und nicht hardwareseitig bestätigt. Bestehende Pooleinstellungen und Prioritäten privat sichern; zuerst nur einen Miner testen. Firmware-, Leistungs-, Kühlungs- und Sicherheitseinstellungen unverändert lassen.

### 2. BTC SOLO konfigurieren

Im lokalen Miner-Menü **Configuration → Pools** einen verfügbaren Pooleintrag wählen (Bezeichnungen können je nach Version abweichen). Verwende die vollständige BTC-V2-URL aus der Tabelle oben. Benutzername: `YOUR_BTC_ADDRESS.asic01` durch deine eigene gültige öffentliche Bitcoin-Mainnet-Empfangsadresse plus optionalen Gerätenamen ersetzen. Falls ein Passwortfeld erforderlich ist, `x` eintragen. Kein Konto beim MiningHashPool notwendig; niemals Seed, private Schlüssel oder Kontopasswort eingeben.

Der letzte URL-Teil ist der öffentliche Authority-Key. Vergleiche ihn vor dem Speichern mit den [aktuellen V2-Verbindungsdaten](https://mininghashpool.com/de/verbinden/#sv2) und [JSON-Endpunkten](https://mininghashpool.com/stratum-v2.json). Authentifizierung nicht deaktivieren. V2 nutzt Noise NX, kein V1-TLS. Falls V1 notwendig ist, lautet die BTC-SOLO-URL `stratum+tcp://mininghashpool.com:4661`. V1 ist unverschlüsselt und nicht authentifiziert; kein automatischer unsicherer Rückfall bei einer abgesicherten V2-Konfiguration.

### 3. BCH und VMESH

Die vollständigen experimentellen V1-/V2-URLs stehen in der englischen Tabelle. Für BCH eine eigene CashAddr mit `bitcoincash:` verwenden, für VMESH die eigene VMESH-Mainnet-Adresse. Keine BTC-Adresse auf einem BCH- oder VMESH-Port verwenden. Bei VMESH kann die Bitcoin-orientierte Firmware einen falschen oder null Reward anzeigen: Maßgeblich ist die validierte native VMESH-Child-Coinbase, nicht der AuxPoW-Parent. Ein akzeptierter Share ist kein Blockfund. Bei Problemen die bisherigen Einstellungen wiederherstellen.

### 4. SOLO oder Together?

SOLO-Ports sind 4661–4663 (V1) und 5661–5663 (V2), 0,5 % Gebühr bei gültigem Blockfund. Einzelne Shares werden nicht vergütet. Together ist je Coin ein separater Pool mit gewichteter PPLNS-Verteilung direkt in der nativen Coinbase, 0,5 % Gebühr sowie eigenen Teilnahme-, Mindestbetrag- und Bootstrap-Regeln. Die korrekten Ports und eigenen Authority-Keys stehen auf [BTC Together](https://mininghashpool.com/de/together/btc/), [BCH Together](https://mininghashpool.com/de/together/) und [VMESH Together](https://mininghashpool.com/de/together/vmesh/). Kein Braiins-Hardwaretest für diese Modi. Keine garantierten Einnahmen; Bestätigungen und Coinbase-Reife abwarten. Die [Braiins-Firmware-Entwicklergebühr](https://braiins.com/os-firmware) ist separat und richtet sich nach Hardware und aktuellen Lizenzbedingungen.

### 5. Verbindung kontrollieren

Speichern, bei Bedarf die normale Firmware-Neuverbindung auslösen und im Miner auf tatsächlich akzeptierte Shares achten. Den passenden Coin und die vollständige eigene öffentliche Adresse im [Adress-Dashboard](https://mininghashpool.com/miner-dashboard/?lang=de) bzw. [Poolstatus](https://mininghashpool.com/status.json) prüfen. Nur lokale Hashrate ist kein Nachweis akzeptierter Shares. Bei Fehlern DNS, Uhrzeit, Protokoll, Port, Key und BOSminer-Logs prüfen; die [offizielle Braiins-Fehlerhilfe](https://academy.braiins.com/braiins-os/faqs/troubleshooting) beachten. Bei Bedarf alte Einstellungen wiederherstellen und [Fehler melden](https://github.com/ati1993de/MiningHashPool/issues) (nur bereinigte Logs, Modell, Version, Port, Coin, UTC-Zeit).
