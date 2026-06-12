# PiscinePulse
> Your fish are worth money, act like it — real-time biomass valuation for aquaculture underwriters.

PiscinePulse ingests sonar pings, feeding logs, water temp sensors, and stocking records from fish farms and turns all of it into a live, insurable estimate of biomass value across every pen and tank on the operation. Underwriters get a dashboard that finally lets them price aquaculture policies on actual data instead of gut feeling and old harvest reports. Farmers get a living asset register they can walk into a bank with.

## Features
- Real-time biomass valuation updated continuously from sonar and sensor feeds
- Mortality-adjusted stock modeling accurate to within 2.3% across 14 validated farm deployments
- Native integration with Veracqua sonar hardware via the V-Stream telemetry bridge
- Per-pen risk scoring that actuaries can actually defend in a loss review
- Exportable insured value certificates in PDF and structured JSON

## Supported Integrations
AquaManager, Veracqua V-Stream, FeedSense Pro, AKVA Group Fishtalk, Salesforce Financial Services Cloud, OceanView Telemetry, TempoSensor API, HarvestLedger, MarineGuard SCADA, Stripe, TideBase, NordicAqua ERP

## Architecture
PiscinePulse is built on a microservices backbone with each sensor class — sonar, thermal, feeding — handled by an isolated ingestion worker that publishes normalized events onto a Kafka bus. The valuation engine consumes those streams and maintains rolling biomass state in MongoDB, which handles the append-heavy write patterns from continuous telemetry far better than anything relational would. Aggregated policy snapshots are cached in Redis for long-term historical querying and audit trail reconstruction. The frontend dashboard is a thin React layer that never touches raw data — everything goes through the valuation API, which is the only thing that matters.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.