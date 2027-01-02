# Compact BTC SOLO API for embedded displays (v1)

These public read-only endpoints are intended for BTClock and other memory-constrained displays. No firmware changes, account credentials, or wallet secrets are needed. They are separate from the existing full statistics and web dashboard APIs; existing integrations remain unchanged.

## Pool rate (GET)

```http
GET https://mininghashpool.com/btclock-api/v1/btc/solo
Accept: application/json
```

Example response (HTTP 200, approximately 66 bytes, uncompressed):

```json
{"hashrate_5m_hs":"1011550697553","fresh":true,"as_of":1798850688}
```

- `hashrate_5m_hs`: nonnegative base-10 **string** in H/s; convert to TH/s by dividing by 1,000,000,000,000. Do not parse it as a 32-bit integer.
- `fresh`: boolean. False means no currently trustworthy sample, not that mining stopped.
- `as_of`: UNIX UTC seconds at which the source was sampled, or null if unavailable. Pool data comes from the existing BTC SOLO 5-minute aggregate; the source must mark itself fresh and be no older than 180 seconds.
- Legitimate measured zero is the string `"0"` with `fresh:true`; unknown is null, never a fabricated zero.

## Own BTC receiving-address rate (POST)

Use the full **public** Bitcoin mainnet receiving address you are monitoring (no private key, seed, worker suffix, or account secret). This is an exact-address lookup in existing BTC SOLO public-address statistics, not an account API, not an ownership proof, and not a balance service. It has no list/search/enumeration operation, no other wallet fields, and no wallet mutation.

```http
POST https://mininghashpool.com/btclock-api/v1/btc/solo/lookup
Content-Type: application/json
Accept: application/json

{"address":"<YOUR_FULL_PUBLIC_BTC_RECEIVING_ADDRESS>"}
```

- HTTPS with normal certificate verification required. No API key, Cookie, Authorization, or browser Origin required for an embedded/native client. If a browser sends an Origin, only `https://mininghashpool.com` is accepted. No cross-origin browser CORS permission.
- Exact JSON object with one `address` string; BTC mainnet address validation and supported script types are the same as the existing dashboard. Do not supply an address in a URL, query, path, header or Referer.
- Response is the same three fields as above. The wallet source is a current, independently stored exact-address sum of connected session rates over their last up-to-300 seconds of accepted assigned work; a newly connected session uses its actual shorter elapsed interval during warm-up. It is not necessarily equal to or additive to the independently calculated pool aggregate. Source heartbeat and exact wallet snapshot must both be at most 15 seconds old. No current connected-session snapshot, unobserved address, or stale data is represented by null, not zero. No address is echoed.
- The compact gateway is intentionally separate from `/miner-dashboard-api/v1/lookup`, whose browser-origin requirement remains unchanged.

## Missing data / errors / polling

A valid request with no currently usable sample returns HTTP 200:

```json
{"hashrate_5m_hs":null,"fresh":false,"as_of":null}
```

Backend read failure may return HTTP 503 with the same shape. Missing/malformed body and invalid address return 400; inappropriate Origin or media type return 403; unsupported path/query returns 404; explicit OPTIONS returns 405. The gateway applies combined limits of six requests per rolling 60 seconds per client IP and 120 globally; 429 includes `Retry-After: 60`. Trusted client identity is set by the reverse proxy; clients should not set forwarding headers. Use **one request per endpoint per 60 seconds** maximum, stagger pool and own-address polling, and back off on 429/503. Keep the last reading visually marked stale; don't replace it with a fake zero.

The response is `application/json; charset=utf-8`, with `Cache-Control: no-store, private`. Lookup is POST-body-only, request bodies/query/referrer are excluded from the scoped access and audit logs, and the API response does not return the receiving address.

## Together BTC is separate

`GET https://mininghashpool.com/together-btc-api/v1/status` continues to provide its existing aggregate status. Together (direct-coinbase PPLNS) is not SOLO. The new compact paths above are specifically **BTC SOLO**, never aggregated together with Together, BCH, or VMESH.

## Validation (2027-01-02)

- Isolated fixtures: exact keyed BTC address matching, native integer H/s, legitimate zero, missing/stale/future data, invalid input and rate-limiter behavior passed.
- Real external HTTPS: compact pool and own configured BTC receiving-address lookup returned HTTP 200, 66-byte JSON each; invalid address 400, incorrect Origin 403, query path 404, request-rate excess 429 with Retry-After.
- A harmless synthetic query/body/referrer marker was absent from the inspected logs; path-only route status records existed. Existing full dashboard/aggregate and Together status remained available, and existing SOLO process IDs and restart counters were unchanged.
- No BTClock firmware or physical BTClock device was flashed or physically tested here; this is API contract/protocol validation.
