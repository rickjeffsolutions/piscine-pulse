# PiscinePulse REST API Reference
**v2.3.1** — last updated June 2026 (probably, check with Fatima if this is stale)

Base URL: `https://api.piscinepulse.io/v2`

Auth header: `Authorization: Bearer <token>`

---

## Authentication

### POST /auth/token

Get a bearer token. Tokens expire in 3600s. Don't cache longer than that, Bertrand — I know you did this last time and it broke staging for a week.

**Request body:**
```json
{
  "client_id": "string",
  "client_secret": "string",
  "scope": "underwriter|farmer|readonly"
}
```

**Response:**
```json
{
  "access_token": "string",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

> NOTE: the `scope` param is validated server-side but right now the ACL middleware has a bug (#CR-2291) where farmer tokens can read underwriter endpoints. Kostas said he'd fix this week. That was three weeks ago.

---

## Biomass Valuation

### GET /valuation/pool/{pool_id}

Real-time biomass estimate for a single pool/tank/cage. This is the main thing. Everything else is basically plumbing.

**Path params:**
- `pool_id` — UUID of the pool asset (see asset register below)

**Query params:**
- `currency` — ISO 4217, default `USD`
- `species_override` — override species classification if sensor auto-detect is being wrong again (it is often wrong about tilapia vs catfish at low light, see JIRA-8827)
- `confidence_threshold` — float 0–1, default `0.72` (this number was calibrated against a specific dataset from Nile basin sites, do not change without talking to me first)
- `snapshot` — boolean, if true returns a point-in-time value rather than rolling 15min average

**Response:**
```json
{
  "pool_id": "uuid",
  "timestamp": "ISO8601",
  "biomass_kg": 4821.3,
  "valuation_usd": 28924.19,
  "confidence": 0.84,
  "species": "Oreochromis niloticus",
  "density_kg_m3": 18.4,
  "mortality_flag": false,
  "sensor_health": "ok|degraded|offline"
}
```

> **IMPORTANT:** `valuation_usd` uses the commodity price feed from AgriPriceStream. There is a ~40 second lag on that feed during EU market hours. Don't build anything that depends on sub-minute precision. يعني لو شغال بيانات حية، خذ هذا بعين الاعتبار.

---

### GET /valuation/farm/{farm_id}

Aggregated valuation across all pools on a farm. Calls the per-pool endpoint internally — yes, this means N+1, yes, I know, yes it's on the list (TODO: batch this, ask Dmitri about the query planner, blocked since March 14).

**Response:**
```json
{
  "farm_id": "uuid",
  "farm_name": "string",
  "total_biomass_kg": 98234.0,
  "total_valuation_usd": 589401.22,
  "pools": [ ... ],
  "as_of": "ISO8601",
  "coverage_pct": 0.97
}
```

`coverage_pct` is what fraction of pools returned valid readings. If this is below `0.80` the underwriter dashboard will show a warning banner. We had one incident where it hit 0.41 and someone nearly filed a claim — see post-mortem in Notion (ask Priya for the link, she moved it).

---

### POST /valuation/snapshot

Request an explicit snapshot for policy binding purposes. This creates an immutable record. Use this for underwriting, not polling. Don't poll this endpoint — Tariq had a script doing it every 5 seconds and it cost us $400 in compute.

**Request body:**
```json
{
  "farm_id": "uuid",
  "policy_ref": "string",
  "requested_by": "string",
  "notes": "optional free text"
}
```

**Response:**
```json
{
  "snapshot_id": "uuid",
  "status": "pending|complete|failed",
  "estimated_completion_ms": 4200,
  "webhook_url": "if configured"
}
```

Snapshots are retained for 7 years. Regulatory requirement — don't ask me which regulation exactly, Fatima added this requirement in October and I never got the full citation. It's in some EU aquaculture insurance directive apparently.

---

## Asset Register

### GET /assets/farms

List all farms the authenticated token has access to.

**Query params:**
- `country` — ISO 3166-1 alpha-2
- `species` — Latin binomial or common name (we normalize both, though the common name matching is... imperfect. "catfish" returns 12 different species. це відомо.)
- `page` / `page_size` — default page_size 50, max 200
- `active_only` — boolean, default true

**Response:**
```json
{
  "farms": [
    {
      "farm_id": "uuid",
      "name": "string",
      "country": "NG",
      "coordinates": { "lat": 6.45, "lng": 3.39 },
      "pool_count": 12,
      "primary_species": "string",
      "onboarded_at": "ISO8601",
      "sensor_version": "3.1.2"
    }
  ],
  "total": 847,
  "page": 1
}
```

---

### GET /assets/pools/{farm_id}

All pools/cages/tanks registered to a farm. Note: terminology is inconsistent throughout the codebase. We call them "pools" in the API, "tanks" in the mobile app, and "cages" in the sensor firmware. Je sais, c'est un bordel.

**Response:**
```json
{
  "pools": [
    {
      "pool_id": "uuid",
      "label": "string",
      "type": "earthen_pond|raceway|cage|recirculating",
      "volume_m3": 260.0,
      "species": "string",
      "stocking_date": "ISO8601",
      "sensor_ids": ["uuid"],
      "insured": true,
      "policy_id": "string|null"
    }
  ]
}
```

---

### POST /assets/pools

Register a new pool. Farmer-scoped tokens only.

**Request body:**
```json
{
  "farm_id": "uuid",
  "label": "string",
  "type": "earthen_pond|raceway|cage|recirculating",
  "volume_m3": 260.0,
  "species": "string",
  "stocking_date": "ISO8601",
  "initial_count": 15000,
  "initial_avg_weight_g": 45
}
```

`initial_count` × `initial_avg_weight_g` seeds the biomass model until sensors have 72h of calibration data. Get these wrong and the model takes a week to recover — we've had farmers estimate "about 10000 fish" when it was actually 32000. It's a whole thing.

---

## Webhooks

### POST /webhooks/register

We support webhooks for:
- `valuation.updated` — fires every 15min per active pool
- `mortality.alert` — fires when mortality_flag flips to true
- `sensor.offline` — fires after 8 minutes no data (847 seconds exactly, calibrated against carrier SLA agreements — do not change this threshold)
- `snapshot.complete` — fires when a policy snapshot finishes

**Request body:**
```json
{
  "url": "https://your-endpoint.example.com/hook",
  "events": ["mortality.alert", "snapshot.complete"],
  "secret": "string (for HMAC-SHA256 signature)"
}
```

Payload signature is in the `X-PiscinePulse-Signature` header. Verify it. Please. We had a thing.

---

## Errors

Standard HTTP status codes. Error body:
```json
{
  "error": "string",
  "code": "PP_ERR_XXX",
  "detail": "string",
  "request_id": "uuid (include this when emailing support)"
}
```

Notable error codes:
- `PP_ERR_001` — sensor data stale (>8min)
- `PP_ERR_002` — species unresolved
- `PP_ERR_003` — commodity price feed unavailable (AgriPriceStream is down, not our fault, but users blame us anyway)
- `PP_ERR_019` — snapshot limit reached (3 per policy per 24h — insurance requirement)
- `PP_ERR_044` — pool volume not set, valuation impossible

---

## Rate Limits

- Underwriter tokens: 1000 req/min
- Farmer tokens: 200 req/min
- Readonly: 60 req/min

Headers: `X-RateLimit-Remaining`, `X-RateLimit-Reset`

429 responses include a `Retry-After` header. Honor it. Please just honor it.

---

## SDK

Python SDK: `pip install piscinepulse-sdk` (v2.2.x, slightly behind this doc, #441 tracking the gap)

Node SDK: exists but nobody maintains it since Kevin left. Use at your own risk.

---

*Questions: ping #api-support in Slack or open a ticket. Do not email me directly. I will not respond.*