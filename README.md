# San Diego Sidewalk Repair — Capital Investment Case

> **The finding:** "sidewalk repairs pay for themselves through avoided
> lawsuits" does not survive arithmetic. Mitigation at scale is NPV **–$11.0M**
> and replacement acceleration **–$116.8M** over 10 years on avoided-claims
> economics alone — and no single assumption at its favorable extreme flips
> the sign. The honest case needs either unit cost under a **~$71/location**
> breakeven or **$1.29M/yr** of benefits beyond liability (ADA, asset
> preservation) — a quantified, clearable bar.
> **Start here → [Business case memo](04-business-case-memo.md)**

A self-directed finance analysis of a question the [San Diego 311 eval](https://github.com/sezgiozrn/sd-311-dedup-eval)
left open: its decision memo recommended a capital-assessment track for
sidewalk repair and flagged, as the first thing to validate, whether the
backlog is a capital-funding constraint. This project prices that constraint.

**The question:** The 2023/24 Grand Jury recommended proactive sidewalk
remediation but explicitly declined to size it — no crew count, no budget, no
scope. This model sizes it: which intervention mix (cheap mitigation vs.
replacement acceleration, at what funding level, targeted by backlog age vs.
claims density) minimizes the city's total cost of sidewalks — claims plus
repairs — in NPV terms?

**Deliverables:**
[Business case memo](04-business-case-memo.md) ·
[Assumptions log](02-assumptions-log.md) ·
[Model spec](03-model/model-spec.md) ·
Excel model (`03-model/sidewalk_capital_model.xlsx`)

**Stack:** Excel (model) · Python (scaffold + sensitivity)

## Why this exists

The 2023/24 San Diego County Grand Jury found the City has paid more in
trip-and-fall settlements in recent years than it invested in sidewalk capital
repair over the same period. That is a qualitative finding; this repo builds
the quantitative version — an NPV model with scenario toggles and sensitivity
analysis on every soft assumption — and wraps it in a business case addressed
to the city budget office.

**Update (Nov 2026):** the City expanded its Sidewalk Repair Program, cutting
permit costs for eligible property owners from up to ~$3,000 to $190, and
reported a 10-year average sidewalk injury claim of $46,000, below the ~$53,000
the model uses. The lower figure would make both NPVs more negative, so the
finding stands. The permit cut lowers property owners' costs, which this
city-side model doesn't price. See [assumptions log](02-assumptions-log.md) L7.

## A note on how this was built

**Self-directed analysis on public data and public records.** Not commissioned
by the City of San Diego or any employer. The addressee of the business case
is illustrative. Every model input is sourced or explicitly flagged as an
estimate in the [assumptions log](02-assumptions-log.md) — the log is the
audit trail, and no figure appears in the memo that is not in the log.
