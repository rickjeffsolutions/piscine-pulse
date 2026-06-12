# CHANGELOG

All notable changes to PiscinePulse are documented here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-30

- Hotfix for biomass estimator blowing up on pens with partial sonar coverage — was dividing by echo return rate before validating it was nonzero, which, yes, obviously (#1337)
- Tweaked the feeding log ingestion parser to handle the timestamp format that one Norwegian supplier's equipment spits out (turns out not everyone uses ISO 8601, fun)
- Minor fixes

---

## [2.3.0] - 2026-03-14

- Underwriter dashboard now shows confidence intervals on pen-level valuations instead of just the point estimate — actuaries kept asking for this and they were right to (#892)
- Reworked the water temp sensor fusion layer to weight readings by recency and sensor reliability score; estimates were drifting on farms with flaky telemetry hardware
- Stocking record reconciliation finally handles mid-cycle restocking events without resetting the biomass baseline to zero (#441)
- Performance improvements

---

## [2.1.0] - 2025-11-03

- Added support for multi-species pens — the old model assumed monoculture which was fine for salmon but completely wrong for polyculture tilapia operations
- The lender export report now includes a 30-day trend line and flags pens where growth curves are diverging from the expected FCR model, which honestly makes it a much more useful document
- Fixed an edge case in sonar ping aggregation where overlapping sweep angles were being double-counted, was causing ~4% overestimation in dense stocking scenarios (#731)

---

## [1.9.2] - 2025-08-19

- Patched the asset register sync so it doesn't clobber manual mortality adjustments that farmers enter between automated ingestion cycles — lost a few corrections in the field before catching this one
- Improved cold-water correction factor for temperature-adjusted weight estimation; the previous coefficients were basically just copied from a 2019 Atlantic salmon study and didn't generalize well
- Minor fixes