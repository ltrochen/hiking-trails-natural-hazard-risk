# Natural-hazard risk on hiking trails — Canton of Vaud

![Risk classification of hiking trails](map-global-risk.png)

**EPFL Design Project, Environmental Science & Engineering, 2026**
Team of 2 · Supervisor: Stéphane Joost (EPFL)
Partner: Direction générale de l'environnement (DGE), Canton of Vaud

## Objective
The Canton of Vaud has over 3,600 km of hiking trails exposed to rockfall,
torrential floods, landslides and falling trees, but no method existed to
rank them by risk. We developed a reproducible GIS multicriteria method to
identify the most exposed sections and prioritise interventions.

## Method
Risk follows the Swiss natural-hazard formula **R = A · Ps · E · V**
(hazard, spatial impact probability, exposure, vulnerability).

1. **Global approach (whole canton):** weighted combination of hazard maps
   and estimated hiker frequency (tourist itineraries + local population),
   then classification by trail category into *acceptable*,
   *under surveillance* or *unacceptable*.
2. **Local approach (critical sections):** detailed per-hazard risk
   computation using 2 m LiDAR microtopography, followed by expert review.

**Data:** cantonal hazard maps, LiDAR (2 m), accident records, visitor estimates
**Tools:** QGIS, multicriteria analysis, literature review

## Key results
- ~3,400 km classified as acceptable, ~114 km under surveillance
- Potentially unacceptable sections identified around Vallorbe, Lavaux
  and the Vaud Alps
- First cantonal ranking of trail sections, ready to guide field checks

## My contribution
Designed the risk assessment methodology (choice of hazards, criteria and
weights, justified by literature on Swiss natural-hazard practice) and led
the report. My teammate focused on QGIS implementation and mapping; we
interpreted the results together.

## Limitations
Indirect visitor estimates, hazard maps without return periods, partial
accident data; field validation needed before management decisions.

## Files
- [Poster (PDF)](poster.pdf)
