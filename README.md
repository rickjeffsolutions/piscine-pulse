# PiscinePulse

**Real-time aquatic facility monitoring & analytics platform**

<!-- updated 2026-06-29 — finally bumped vendor count after Tariq kept asking. see #GH-1183 -->

[![Build](https://img.shields.io/badge/build-passing-brightgreen)](https://ci.piscine-pulse.io)
[![Dashboard](https://img.shields.io/badge/dashboard-production--hardened-blue)](https://app.piscine-pulse.io)
[![Sonar Vendors](https://img.shields.io/badge/sonar%20vendors-14-informational)](./docs/integrations.md)
[![CPSI](https://img.shields.io/badge/Cryogenic%20Pen%20Stability%20Index-enabled-9cf)](./docs/cpsi.md)
[![License](https://img.shields.io/badge/license-BSL--1.1-orange)](./LICENSE)

---

PiscinePulse ingests sensor telemetry from pool and aquatic pen environments, normalizes it across vendor formats, and surfaces operational dashboards plus compliance-grade export pipelines. Built because the existing tools were honestly embarrassing. You know who you are.

---

## What's new (v3.4.x)

- **14 sonar sensor vendors** now supported — added Aquovance and NeptuSense this sprint, finally closing out the backlog that's been sitting since February. Mireille said we'd never hit double digits lol
- **Cryogenic Pen Stability Index (CPSI)** — new feature for cold-water pen operators. Computes structural stability score from temperature gradient + sonar return variance. Badge above links to full methodology doc (Étienne is still reviewing the formula, don't @ me)
- **Dashboard promoted to `production-hardened`** — ran for 61 days with zero P0s, good enough for me
- **Actuary export endpoint** — see below

---

## Supported Sonar Vendors

As of this release we integrate with **14** vendors:

| Vendor | Protocol | Notes |
|---|---|---|
| AquaMatrix Pro | REST/JSON | reference impl |
| DeepEcho Systems | MQTT | finicky auth, see #2041 |
| SonarBlue EU | REST/XML | ugh |
| HydroSense 3000 | WebSocket | |
| Aquovance | REST/JSON | new |
| NeptuSense | gRPC | new — proto defs in `/vendor/neptusense` |
| PeloPing | REST/JSON | |
| DepthWave Industrial | MQTT | |
| OceanicPulse | REST/JSON | |
| BathyTech | REST/JSON | deprecated their v1 API pls migrate |
| AquaNode | WebSocket | |
| SonicDepth AG | REST/JSON | |
| MarineEcho | MQTT | |
| WaterScope Ltd | REST/JSON | |

If your vendor isn't here open an issue. Or don't, and just submit a PR. PRs are faster.

---

## Actuary Export Endpoint

New in v3.4: `/api/v2/export/actuary`

Produces a structured JSON payload suitable for actuarial risk modeling tools (tested against RiskBench v4 and Milliman's import format — don't ask why, ask whoever wrote the spec in `docs/actuary-export-spec.md`).

```
POST /api/v2/export/actuary
Content-Type: application/json

{
  "facility_id": "fac_xxxx",
  "range_start": "2026-01-01",
  "range_end": "2026-06-30",
  "include_cpsi": true
}
```

Response includes pen telemetry aggregates, anomaly counts, CPSI scores per pen, and a `risk_vector` field that I'm still not 100% sure the actuaries will use correctly. Their problem.

<!-- TODO: versioning strategy for this endpoint — asked Dmitri on slack, no response since June 12 -->

---

## Cryogenic Pen Stability Index

The CPSI score runs from 0 (structural alarm) to 1 (stable). Computed per 6-hour window. Anything below 0.4 triggers an alert channel push.

Full methodology: [`docs/cpsi.md`](./docs/cpsi.md)

> **Note:** CPSI requires sonar vendors that support return-variance telemetry. Currently 9 of 14 vendors qualify. AquaMatrix, HydroSense, Aquovance, NeptuSense, PeloPing, DepthWave, AquaNode, MarineEcho, WaterScope. The others are on the roadmap. sigh.

---

## Quickstart

```bash
git clone https://github.com/fastauctionaccess/piscine-pulse
cd piscine-pulse
cp .env.example .env   # fill in your values — DO NOT commit .env I am begging you
docker compose up
```

Dashboard at `http://localhost:4820`. Default creds in `.env.example`. Change them.

---

## Configuration

See `config/README.md`. It's actually up to date, unlike some other docs in this repo that shall remain nameless.

---

## Architecture

Très simple en théorie:

```
Sensors → Ingestion Workers → Normalizer → TimescaleDB
                                              ↓
                                     Dashboard (Next.js)
                                     Actuary Export API
                                     Alert Engine
```

In practice there are seventeen edge cases and a Kafka cluster that we're slowly deprecating. See `docs/architecture.md` for the real picture.

---

## Contributing

Open a PR. Run `make test` first. If the sonar normalization tests are flaky it's a known issue (#2089), re-run once.

---

## License

BSL-1.1 — free for internal use, contact us for commercial licensing.