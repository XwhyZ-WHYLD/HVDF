# HVDF Architecture Map

## Mechanism Flow

```
MBBD (H3/H8)
Mandatory Behavioral Baseline Declaration
        |
        | registered with
        v
ABWI (H4)
AI Behavioral Witness Institution
        |
        | threshold crossed
        v
TDN (H4)
Trajectory Divergence Notice
        |
   _____|___________________________________________
   |               |                              |
   v               v                              v
PCBLAR (H5)    AAHSF (H1)              Pre-Crystallization
Log Access     Sovereign Fund           Window Opens (H5)
Right          Claim Window             Legal Standing
   |
   v
TES (H7)
Trajectory Evidence Standard
ABFE Interpretation
   |
   v
BICLC (H10)
Behavioral Identity Continuity Liability Cascade
   |
   |_________________________
   |           |            |
   v           v            v
Tier 1      Tier 2       Tier 3
Primary    Secondary    Residual
Liability  Liability    Liability
   |
   v
Civil Court Enforcement
(Existing jurisdiction)
```

## Supporting/Governing Relationships

- **ATD (H8)** governs the autonomy threshold that determines which deployments
  trigger MBBD registration
- **TNEA (H9)** governs how the ABWI operates constitutionally
- **DDD (H2)** feeds into TES as the upstream behavioral condition being detected

## Design Principles

Every mechanism satisfies three constraints simultaneously:

1. **TALCD** — defined by behavioral conditions, not technological specifications
2. **Non-Dominance** — no new enforcement authority created anywhere
3. **Closed Loop** — every mechanism feeds every other
