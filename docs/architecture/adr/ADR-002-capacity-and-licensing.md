# ADR-002 — Capacity size and Power BI licensing model

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-29 |
| Decision makers | CIO, Budget owner (fictitious roles) |
| Related | Section 2, Section 13, QR11, ADR-001 |
| Supersedes / Superseded by | — |

## Context and problem

The platform needs a Fabric capacity and a Power BI licensing model for 49 report readers and 5 authors (3 data team members and 2 analysts). A pilot (fictitious) shows the load fits on an F8, not yet validated in production. The capacity runs 24/7 (nightly load, daytime reports). Below F64, every report reader needs a Power BI Pro license. From F64, readers with a free license can view reports shared through the Power BI app. Authors always need Pro.

**Decision drivers:** annual run cost (Section 13), budget commitment (a reservation is billed for one year, even when paused), sizing uncertainty, number of readers, and Pro licenses possibly already included in the Microsoft agreement (unknown).

## Options considered

Annual run costs below come from Section 13.2 (list prices, Canada Central, CAD, checked on 2026-11-29).

### Option A — F8 pay-as-you-go + Pro for all users

Capacity billed per hour, 54 Pro licenses. **Annual run cost:** 72,017.

- **Pros:** no commitment, the capacity can be resized or stopped at any time. Billed per second when running, so it becomes cheaper than a reservation below about 434 hours per month.
- **Cons:** the most expensive F8 option at 730 hours per month (7,982 more per year than option B).

### Option B — F8 reserved for one year + Pro for all users

Capacity billed monthly under a one-year reservation, 54 Pro licenses. **Annual run cost:** 64,035.

- **Pros:** lowest annual run cost (108.90 per reader per month). Capacity cost about 41% lower than pay-as-you-go at 730 hours per month.
- **Cons:** one-year commitment, billed even when the capacity is paused. A wrong size is paid for the full year unless the reservation is exchanged.

### Option C — F64 reserved for one year + free viewers

Capacity billed monthly under a one-year reservation, 5 Pro licenses for authors only. **Annual run cost:** 134,774.

- **Pros:** readers need no Pro license, so adding readers costs nothing. Large capacity headroom.
- **Cons:** more than twice the cost of option B with 49 readers. Only pays off from about 360 readers. Capacity far larger than the pilot load.

## Decision

**Option B, with a pay-as-you-go start.** The capacity runs on pay-as-you-go for the first 3 months until F8 sizing is confirmed with Capacity Metrics, then moves to a one-year F8 reservation. Option B has the lowest annual run cost for 49 readers (Section 13.2), and the pay-as-you-go start avoids committing for a year to a size that is not yet validated (QR11).

## Consequences and trade-offs

- **Easier:** the run cost is the lowest of the three options and is predictable once the reservation starts.
- **Harder:** the pay-as-you-go start costs 1,996 more over 3 months (included in the 3-year TCO, Section 13.3), and the reservation date must be planned and tracked.
- **Accepted:** every report reader needs a Pro license. If the Microsoft agreement already includes Pro, the annual cost drops by 12,312.
- **If the number of readers grows strongly:** option C becomes cheaper than option B from about 360 readers (Pro cost of B readers higher than the F64 capacity difference).
- **If the load exceeds F8:** moving to an F16 reservation adds about 11,700 per year (Section 13.2 range).

## Confidence level

**Medium** — Costs are well bounded, but F8 sizing is not validated and existing Pro licenses are unknown. Revisit this decision if Capacity Metrics shows the F8 is undersized, if the number of readers approaches 360, or if the capacity could be paused more than about 40% of the time (pay-as-you-go would then become cheaper).
