# Commercial Real Estate Methodology

## Triggers (switch from residential)

Multifamily 5+, industrial, retail, office, mixed-use, hospitality, self-storage, mobile home parks, specialty.

## STEP 1 (CRE) — Property data

PropStream is thin for CRE. Supplement with CoStar (if available), LoopNet, Crexi, Reonomy, county recorder, prior CIM/OM.

Capture (additions to residential checklist):
- Total NRSF or unit count
- Occupancy
- Rent roll
- WALT (weighted average lease term)
- NOI (T12 actual + pro-forma)
- OpEx breakdown
- Last sale cap rate
- CapEx history + deferred maintenance

## STEP 2 (CRE) — Sale comps

Comp on cap rate, $/sqft, AND $/door (multifamily).

Filters: same submarket (1–5 mi), same asset class + grade (A/B/C), sold last 12–24 months, similar unit count or NRSF (±25%). Pull 5+.

For each: Address, Sale price, Sale date, NRSF/units, Cap rate, $/sqft, $/door, Year built/renovated, Condition.

Calculate: avg cap rate, median cap rate, avg $/sqft, avg $/door.

## STEP 3 (CRE) — Income approach

```
NOI = Gross Potential Rent
    − Vacancy & Collection (5–10%)
    − OpEx
        - Property taxes
        - Insurance
        - Mgmt (3–8% multifamily, 0–3% NNN)
        - Utilities
        - R&M (5–10% of EGI)
        - CapEx reserve ($250–400/door/yr multifamily)
        - Admin

Implied Value = NOI / Market Cap Rate

Conservative = NOI / (Market Cap + 50bps)
Market       = NOI / Market Cap
Aggressive   = NOI / (Market Cap − 50bps)
```

Sanity check vs. $/sqft and $/door comps. >15% divergence → dig in.

## STEP 4 (CRE) — Deal math

```
As-Is NOI            = T12 actual
Pro-Forma NOI        = post-renovation/lease-up (only with clear path)
Going-In Cap Rate    = As-Is NOI / Purchase Price
Stabilized Cap Rate  = Pro-Forma NOI / (Purchase + CapEx)
DSCR                 = NOI / Annual Debt Service (lender ≥1.20–1.25)
Debt Yield           = NOI / Loan Amount (lender ≥8–10%)
```

## STEP 5 (CRE) — Exits

| Residential | CRE equivalent |
|---|---|
| Wholesale | Wholesale to operator/syndicator |
| Wholetail | Buy + reposition + sell |
| Novation | Master lease + sell |
| SubTo | Loan assumption (formal) |
| Wrap | Master lease w/ option OR owner-financed sale |
| BRRRR | Value-add / repositioning play |

CRE-specific:
- **Cap-rate compression play** — buy at 7%, sell at 6%
- **Lease-up arbitrage** — buy 60% occupied, lease to 95%, refi/sell
- **NNN single-tenant trade** — replace weak tenant with credit tenant, sell to 1031 buyer at lower cap

## STEP 6–7 (CRE) — Capital stacks

- Senior debt: 65–75% LTV at 6.5–8% (interest-only first 1–3 yrs for value-add)
- Mezzanine / preferred equity fills gap
- Common equity: 20–30%
- EM: 1–3% of price, hard after DD
- Bridge → permanent agency at stabilization

Bryce/Morby works when seller wants 1031 out + preferred equity at LLC level.
Monique works when senior lender allows second + intercreditor okay.

## STEP 8 (CRE) — Additional risks

9. Tenant Concentration (any tenant >30% of NOI?)
10. Lease Rollover (% expiring yrs 1–3)
11. CapEx (roof, HVAC, parking, life safety backlog)
12. Submarket (vacancy, supply pipeline)
13. Cap-Rate (50bps move scenario)

## STEP 9 (CRE) — Grade thresholds

- **GREAT (CRE):** Going-in cap ≥8%, stabilized ≥9%, DSCR ≥1.30, debt yield ≥10%, 5yr IRR ≥18%
- **GOOD (CRE):** Going-in 6.5–8%, stabilized 7.5–8.5%, DSCR 1.20–1.30, IRR 12–18%
- **PASS (CRE):** Going-in <market by 50bps without value-add, DSCR <1.20, debt yield <8%

## CRE accuracy rules

- Trust rent roll, verify w/ leases. Note T12 actual vs. stated vs. pro-forma.
- Underwrite expenses conservatively. 40–50% expense ratio multifamily floor unless line-item proof.
- Don't credit pro-forma without a clear path (lease-up takes time, concessions kill year 1).
- CapEx is real money — don't bury in "value-add."
