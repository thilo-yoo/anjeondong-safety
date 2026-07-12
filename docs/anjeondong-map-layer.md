# AnjeonDong map layer — 데이터 기반 안전 인지 지도 (제안)

## 1. Name

**AnjeonDong (안전동)** — working brand for a **safety-aware neighborhood mobility layer** on top of everyday map UX.

*Not a shipped product. A continuation of the Dongjak multisensory package into pre-trip / mid-trip information.*

## 2. Problem it solves

On-site devices (lenticular, projectors, handrails) help when you are **already at the curb**. They do not help when you:

- plan a walk past Sangdo / Noryangjin redevelopment,
- need a wheelchair-feasible detour,
- or want construction stage / expected congestion before leaving.

Static paper notices on fences also fail **phone-first** behavior.

## 3. Concept UX (from partnership draft)

Source concept: Naver Map-style partnership UX (`네이버지도 제휴 안`).

| Element | Behavior |
|---------|----------|
| Redevelopment markers | Color / icon by stage (planning → active → winding down) |
| Status card | Stage, expected timeline, congestion language |
| Deep link from QR / projector | Opens map context at the site without a new app install |
| Detour suggestion | Prefer existing map routing; inject **site awareness**, not a full new GIS stack |

## 4. Data principles

| Do | Don’t |
|----|-------|
| Use published construction / redevelopment status where available | Claim real-time hazard certainty without sensors |
| Aggregate, non-identifying mobility stats if AI footfall is used | Personal tracking for “age targeting” |
| Link to official report channels (e.g. safety report portals) | Replace emergency services |

## 5. Relationship to lenticular layer

```
Map layer (AnjeonDong)     →  decide whether / how to approach
On-site lenticular + kit   →  survive the last 15 m at the fence edge
```

Same philosophy: **right message, right moment**—one via GPS context, one via optical angle.

## 6. Portfolio use

- Frame as **civic UX + policy package**, not a full stack app.  
- Reuse stills: `assets/visuals/07_safety_map_ux_concept.png`.  
- Pair with lenticular docs when pitching “physical + digital” safety.
