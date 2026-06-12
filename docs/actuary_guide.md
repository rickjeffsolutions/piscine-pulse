# PiscinePulse Actuarial Reference Guide
**Biomass Valuation Methodology v2.3** *(last touched: 2026-04-07 — Renata plz update the changelog if you change this)*

---

## Overview

This doc exists because I keep having to explain the same things to the same underwriters at different Lloyd's syndicates. If you are reading this and you have questions, read the whole thing first. Seriously. Section 4 answers most of them.

PiscinePulse estimates the insurable value of live aquatic biomass in near-real-time using sensor telemetry, mortality models, and market price feeds. This is not a crystal ball. Do not treat the output as a crystal ball. We say *valuation estimate*, not *guaranteed value*, for a reason.

---

## 1. Core Valuation Formula

The headline number you see on the dashboard is:

```
V_biomass = N_est × W_avg × P_mkt × Δ_cond
```

Where:

- **N_est** — estimated live count (see Section 2, this is the hard part)
- **W_avg** — average individual weight in kg, interpolated from growth curve model
- **P_mkt** — current spot price per kg, pulled from EUMOFA feed + regional exchange adjustments
- **Δ_cond** — condition discount factor, range [0.62, 1.0], never above 1.0 *by design* (don't ask me to change this, CR-2291 is closed and stays closed)

The result is in EUR. Currency conversion happens downstream in the policy layer, not here.

---

## 2. Population Estimation (N_est)

This is genuinely the messiest part. We can't count fish. Nobody can count fish. What we do:

1. **Acoustic biomass scanning** — hydroacoustic pings, calibrated per pen geometry. Works okay for salmonids, worse for flatfish (see known limitations, Section 6).
2. **Sample trawl reconciliation** — manual sample counts reconciled against acoustic baseline on a schedule defined per farm in `farm_config.toml`. Default is weekly but some clients push back on this.
3. **Mortality delta adjustment** — subtract the mortality model output (Section 3) from running population estimate. Mortality is additive error so it compounds. This is why the confidence interval on N_est gets wide after ~6 weeks without a fresh sample trawl.

The confidence interval is reported as ± percentage in the UI. If it exceeds 18%, Renata's alert fires. If it exceeds 31%, the policy is flagged for manual underwriter review. These thresholds are in `config/valuation_thresholds.yaml` — do not edit them without going through the change process, I'm serious, we had an incident in January.

<!-- TODO: add diagram here, I had one somewhere in the old Confluence but I can't find it — #441 -->

---

## 3. Mortality Modelling

We use a compound hazard model. Inputs:

| Input | Source | Update Frequency |
|---|---|---|
| Water temperature | Sensor telemetry | Every 5 min |
| Dissolved oxygen | Sensor telemetry | Every 5 min |
| Feeding response index | Pellet dispenser feedback | Per feeding event |
| External disease alerts | AquaNet API + manual flags | Irregular |
| Lice burden score | Client-reported or sensor (where deployed) | Daily minimum |

The hazard function is:

```
h(t) = h_base × exp(β₁·ΔT + β₂·ΔO₂ + β₃·FRI + β₄·L)
```

Coefficients were fit against the NorShelter 2019-2022 dataset plus our own client telemetry. Don't ask me for the training data, there's an NDA. Dmitri has the coefficients file locked in the model registry if you need to audit them for Solvency II purposes — ping him directly.

**Important note for actuaries:** the model outputs a *daily expected mortality rate*, not a cumulative loss figure. Integration over the policy period to get expected loss requires using the `/api/v1/policy/expected_loss` endpoint, not just reading `h(t)` off the dashboard. I have seen people make this mistake. It gives wrong numbers.

---

## 4. The Condition Discount Factor (Δ_cond)

Everyone asks about this. Here it is.

Δ_cond is a multiplicative haircut applied to gross biomass value to account for:

- Fish that are alive but unsaleable (deformity, lice burden above market threshold, etc.)
- Partial harvests already removed but not yet reconciled
- Sensor dropout periods where we have incomplete data *(we don't reward uncertainty with optimistic estimates)*

The base formula is:

```
Δ_cond = min(1.0, Δ_health × Δ_data × Δ_mkt_grade)
```

Δ_health and Δ_mkt_grade are farm-reported with our own sanity checks. Δ_data is computed internally from sensor uptime logs.

The floor of 0.62 is not arbitrary — it's the empirical floor from the 2021 ISA outbreak dataset in western Norway. Below that number, honestly, you're looking at a total loss scenario and the individual factor model breaks down. Those cases go to manual review.

*N.B. — je sais que certains souscripteurs veulent un facteur minimum plus bas pour les fermes en eaux tropicales. On en discutera au Q3 review. Pour l'instant, 0.62 c'est 0.62.*

---

## 5. Market Price Feed (P_mkt)

Price data comes from:
- **EUMOFA** (European Market Observatory for Fisheries and Aquaculture Products) — primary
- **Fish Pool ASA** forward curves — for policies > 6 months
- **Urner Barry** — secondary, North America deployments only
- Regional exchange feeds where available (Chile, Tasmania — coverage is patchy, documented in `docs/market_feeds.md`)

Prices are refreshed every 4 hours during exchange operating hours. If a feed is stale by more than 12 hours, P_mkt falls back to the last-good-value with a staleness flag set. The dashboard shows a yellow ⚠ on the valuation card when this happens. Underwriters should not accept valuations with a staleness flag older than 48h without manual price verification.

We do **not** smooth prices or apply moving averages on the live valuation. That's an underwriting policy decision, not a data pipeline decision. If you want smoothed price exposure, use the `/api/v1/valuation/smoothed?window=7d` endpoint. Ask your account manager.

---

## 6. Known Limitations (read this)

- **Flatfish accuracy**: acoustic methods perform poorly with flatfish on substrate. Halibut and turbot farms have wider N_est confidence intervals than salmonid equivalents. We disclose this in the farm profile.
- **Cage fouling**: biofouling on acoustic sensors degrades signal. Client maintenance schedules are our main mitigation. If a farm has not reported a sensor clean in > 60 days, flag it.
- **Extreme events**: storm damage, harmful algal blooms, jellyfish incursions — these can cause rapid population collapse faster than our model can track. The policy should have an event notification clause. This is not a model problem, it's a contract problem.
- **Weight curve extrapolation**: growth curves are species and strain-specific. If a client switches stock mid-policy without notifying us, W_avg will be wrong. There's a stock change notification field in the client portal. Make sure it's in the contract that they have to use it.
- **Price regionality**: for non-European markets especially, P_mkt regional adjustments are less robust. See `docs/market_feeds.md` for per-region confidence ratings.

---

## 7. Audit Trail

Every valuation snapshot is stored immutably in the event log with:
- Timestamp (UTC)
- All raw inputs at time of calculation
- Model version hash
- Sensor uptime statistics for the preceding 24h
- Which price feed was active

Snapshots are retained for 10 years. The retention policy is in `infra/retention_policy.tf`. Do not touch it, it's there for regulatory reasons (MiFID II adjacent, also some Lloyd's market requirements Renata negotiated in 2024).

If you need a point-in-time valuation export for a claim — use the `/api/v1/audit/snapshot/{policy_id}/{timestamp}` endpoint. Do not try to reconstruct valuations from raw sensor logs. That way lies madness and I won't help you.

---

## 8. Glossary

| Term | Meaning |
|---|---|
| FRI | Feeding Response Index — ratio of feed dispensed to expected consumption |
| N_est | Estimated live count at time of valuation |
| W_avg | Population mean individual weight (kg) |
| P_mkt | Market price per kg, species-specific (EUR default) |
| Δ_cond | Condition discount factor |
| h(t) | Instantaneous hazard rate (daily mortality probability) |
| ISA | Infectious Salmon Anaemia — a notifiable disease, total loss scenario |
| EUMOFA | EU fisheries market data body, our primary price source |

---

*Questions: ping #piscine-pulse-underwriting on Slack or file a ticket. Do not email me directly, I have 400 unread emails and I am not getting to them.*

*— Søren*