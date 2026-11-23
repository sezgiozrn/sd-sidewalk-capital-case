# Problem Framing

*Self-directed analysis on public data. The stakeholders below are the real
City roles a decision like this would run through; nobody here commissioned
the work. Every figure traces to an ID in the
[assumptions log](02-assumptions-log.md).*

## The decision

The 2023/24 County Grand Jury recommended that San Diego move from reactive
sidewalk repair to proactive mitigation at scale (assessment plus
ramping/slicing), and then explicitly declined to size it: no crew count, no
budget, no scope (log §6). A recommendation that can't be priced can't be
funded.

**The decision this work supports:** should the City fund a proactive
sidewalk program, and if so, which one? Cheap mitigation at scale (Option B)
or replacement acceleration through the CIP (Option C), each measured against
doing nothing (Option A) on the City's total cost of sidewalks: claims plus
repairs, in NPV terms.

**The claim being tested:** "sidewalk repairs pay for themselves through
avoided lawsuits." It's the argument most often made for this spending, and
it's checkable.

## Why now

- The City pays ~$2.5M/yr in trip-and-fall claims (L1), $2.9M in FY2023 (L3),
  and is liable whether or not it owns the repair (L6).
- It invests ~$1.57M/yr in sidewalk CIP against a stated $16.1M/yr need
  (V1, V2), and the deficit rolls forward (V4).
- The replacement backlog is 8,000–9,000 City-responsibility locations moving
  at ~400/yr, a 20+ year queue (B2, B4). My own 311 analysis found a
  1,091-day median age on open sidewalk tickets (B8).

## Stakeholders

| Who | Stake | What they need from this |
|---|---|---|
| Office of the Independent Budget Analyst / ATI Committee staff | Recommends what gets funded | A number they can defend, and the assumptions it hangs on |
| Transportation Department | Owns repair: crews, ramping, CIP delivery (B4, B5) | A program sized to what they can actually deliver |
| City Attorney / Risk Management | Owns the claims (L1, L6) | Whether spend actually moves claims, not just repair counts |
| Residents and property owners | Use the sidewalks; owners carry ~50% of repair cost (B3) | Affected, but owner-responsibility policy is out of scope (below) |

## Scope

**In:**
- Citywide, three options (A/B/C), 10-year horizon (F2), real discounting at
  2/3/7% because the federal rate regime is unsettled (F1).
- Liability modeled on 100% of the hazard population, repair cost on the
  City's ~50% share. They're different populations (L6, B3).
- Targeting as a scenario axis: backlog age (D2/D7, B8) vs. claims density
  (5 ZIPs = 45% of claims, L5).
- Los Angeles as the comparator for whether repair spend moves claims at all
  (E1 evidence base).

**Out:**
- Changing who is responsible for sidewalk repair (the owner-responsibility
  policy). That's a policy fight, not a capital question, and the City is
  liable either way (L6).
- Benefits beyond avoided claims (ADA exposure, asset preservation, societal
  injury cost). They're deliberately excluded from the NPV and then
  **quantified as the bar the case has to clear**, so leaving them out makes
  the result conservative against investment, not for it.
- Upkeep and re-mitigation cycles. Not yet modeled; adding them makes Option B
  worse, not better.

## Success criteria

Criteria 2–4 are the [model spec](03-model/model-spec.md)'s rules, set before
any cells were built. 1 and 5 come from the question itself.

1. The question gets a signed NPV answer per option, not a qualitative one.
2. Every input traces to an assumptions-log ID with a source or an explicit
   ESTIMATE rating.
3. Every ESTIMATE-rated input appears in the sensitivity tornado. No
   exceptions.
4. The memo cites only figures that exist on the workbook's OUTPUT tab.
5. If the answer is "no," say what would have to be true to make it "yes," as
   a number.

Result: criterion 5 is where the work landed. The liability-only case fails
(B: –$11.0M, C: –$116.8M), and the honest case needs unit cost under
~$71/location or $1.29M/yr of benefits beyond claims. See the
[business case memo](04-business-case-memo.md).
