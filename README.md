# AnjeonDong (안전동)

**Data-informed multisensory safety for redevelopment streets — Dongjak-gu case**  
*재개발 가로의 다감각 안전 · 동작구 정책 아이디어 리그 기반 포트폴리오*

[![GitHub](https://img.shields.io/badge/GitHub-thilo--yoo%2Fanjeondong--safety-1B4F72?style=flat-square)](https://github.com/thilo-yoo/anjeondong-safety)
[![Focus](https://img.shields.io/badge/Focus-Urban_safety_%C2%B7_Lenticular_design-5B9FD4?style=flat-square)](#)

---

## One-line pitch

**AnjeonDong** packages a Dongjak-gu (Seoul) student policy proposal into a portable project brief:  
**angle-responsive lenticular fencing** + **multisensory site kit** + a **map-layer safety narrative** (“data-informed detour / risk awareness”), with selected design visuals retained for reuse.

> 동작구 대학생 정책 아이디어리그 **안전팀** 작업(오감안전 동작)을 핵심만 압축한 저장소입니다.  
> 완공된 공공 서비스가 아니라 **정책·디자인 프레이밍 + 시각화 자산**입니다.

---

## Why Dongjak?

| Structural pressure | Implication |
|---------------------|-------------|
| High share of steep / high-grade terrain | Fall & conflict risk on slopes |
| Active redevelopment (e.g. Sangdo, Noryangjin) | Heavy equipment vs resident walkways |
| Aging population | Sensory and mobility vulnerability |
| Phone-distracted walking | Classic “eyes-down” failure of static signage |

Single-sense (loud color text on temporary fences) saturates the visual field and under-serves children, older adults, and wheelchair users. The proposal shifts from **noise-as-warning** to **context-triggered, multi-sensory cues**.

---

## Project arc (two layers)

```
[1] On-site kit — 오감안전 동작 (동작)
    Lenticular PETG panels · braille handrails · floor projectors
    interlocking tactile blocks · optional cooling fog · detour displays

[2] Map layer — 안전동 (AnjeonDong)
    Construction / risk awareness on familiar map UX
    (Naver/Kakao-style partnership concept · QR detours · stage markers)
```

Layer 1 reduces **street-edge behavior** without constant visual pollution.  
Layer 2 extends the same logic into **pre-trip and mid-trip routing** (“where is the messy site, how do I go around?”).

---

## Core asset: lenticular panels (why they matter here)

Lenticular optics interleave multiple images under a cylindrical lens array so the visible frame depends on **viewing angle**. In this project, angle is not a gimmick—it is the **trigger**:

| Track | Trigger | Design intent |
|-------|---------|----------------|
| **Macro (distance)** | Far (≈10–15 m) vs near (≈1–2 m) | Far: calm matte fence language. Near: high-impact STOP/DANGER flip when the approach angle steepens. |
| **Micro (eye height)** | Horizontal lens orientation | Adult downward angle: restrained typography. Child upward angle: high-chroma pictograms—**no AI age classifier required**. |
| **Terrain** | Uphill vs downhill approach | Slope-rich Sangdo streets: different messages by approach direction. |

**Material note (project draft):** PETG lenticular for outdoor modular fence panels; dual-track (macro/micro) to reduce ghosting by treating **distance as a spatial timeline** rather than packing too many frames into one panel.

Full design memo (EN): [`docs/lenticular-review.md`](docs/lenticular-review.md)  
Package overview (EN/KR): [`docs/project-overview.md`](docs/project-overview.md)  
Map layer: [`docs/anjeondong-map-layer.md`](docs/anjeondong-map-layer.md)

---

## Visual gallery (selected)

| # | File | Role |
|---|------|------|
| 01 | ![](assets/visuals/01_lenticular_fence_concept.png) | Fence / lenticular concept |
| 02 | ![](assets/visuals/02_lenticular_height_dual_message.png) | Height-split dual messaging |
| 05 | ![](assets/visuals/05_distance_triggered_warning.png) | Distance-triggered warning |
| 06 | ![](assets/visuals/06_petg_two_track_macro_micro.png) | PETG two-track logic |
| 07 | ![](assets/visuals/07_safety_map_ux_concept.png) | Safety map UX concept |
| 09 | ![](assets/visuals/09_hillside_approach_angles.png) | Hillside approach angles |

More files under [`assets/visuals/`](assets/visuals/).

---

## Six-device kit (summary)

| Device | Sense / mode | Role |
|--------|--------------|------|
| Lenticular panel | Vision (angle) | Context-gated visual warning |
| Braille handrail | Touch | Continuous guidance at equipment crossings |
| Sensor + floor projector + audio | Multi | Phone-walkers & night approach |
| Puzzle interlocking blocks | Touch / night glow | Wayfinding density near hazards |
| Cooling fog (optional) | Thermal comfort | Heat-vulnerable walkers near sites |
| Detour display + QR | Info | Stage / detour · map deep-link |

Legal framing in the original report leans on existing ordinances (construction site management, pedestrian safety, steep-slope disaster prevention) rather than inventing a new statute.

---

## 2026-12 follow-up: the omniphobic coating was tested, and the off-the-shelf route failed

This repository was written in 2026-07, while the omniphobic lenticular panel was
still a design proposal. It was afterwards carried into a separate single-author
coursework project (colloid & interface engineering, 2026-2) that built specimens
and measured them. **The result contradicts the optimistic reading of the concept
below, so it is recorded here rather than left in a private folder.**

| Claim as written in 2026-07 | What the 2026-12 experiment found |
|---|---|
| Omniphobic coating keeps a lenticular panel legible under street soiling | **Not achieved with commercial flat-surface coating (n = 1).** Oil wetted the grooves between the lenses instead of beading off. |
| Coating can only help | **Water performed worse on the coated face than on the bare one**: droplets held their shape and each one acted as a second lens, degrading the angular image. |
| Panel geometry is a free parameter | Geometry sets a hard entry condition. At 40 LPI (pitch 635 µm, groove depth 203 µm, half-angle φ = 65.1°), holding a Cassie–Baxter state needs an intrinsic contact angle **θc ≥ 114.9°**, which the commercial coating did not reach on this geometry. |

What the calculation says could work, and has **not** been built: a shallowly
embedded SiO₂ nanosphere texture (36 nm spheres, 90 nm spacing, embedment 0.2a)
holds the air layer for both water and oil on paper — apparent angle θ* 132–137°,
breakthrough pressure 2.6–3.8× the flat case. **Calculated only. No specimen, no
durability test** (rain, wiper, washing). Treat it as a hypothesis, not a solution.

Limits that bound every number above, stated so they are not read past:
- One specimen per condition (n = 1). Results are a direction, not a measurement.
- The lens radius R = 350 µm is an **assumption** — the vendor does not publish it;
  the geometry only constrains R ≥ 317.5 µm. Intrinsic contact angles of the
  specimens were likewise not measured directly.
- The oil test was run without the nano-repellent product, so it tests the plain
  commercial coating only.
- Reviewing faculty noted that any such coating has to be applied **inside the
  lenticular manufacturing process**, not onto a finished sheet; that constraint
  is not reflected in the 2026-07 concept drawings in this repository.

Nothing in `assets/visuals/` has been changed — those stills are the 2026-07
proposal as submitted, and are kept as a record of it.

---

## Status & non-claims

| Is | Is not |
|----|--------|
| Student policy-league proposal (Dongjak-gu, 2026) | Deployed municipal product |
| Design + visual system archive for reuse | Full engineering drawings / certified materials package |
| Map **concept** (AnjeonDong) | Live Naver/Kakao integration |
| Academic notes on lenticular use-cases | Peer-reviewed paper |
| Concept art for an omniphobic panel | A working omniphobic panel — see the 2026-12 follow-up above |

Team context (from report draft): safety team under the Dongjak university policy idea league; contribution includes lenticular/PETG two-track design and visualization work (Thilo Yoo / 유병철).

---

## Repository layout

```
anjeondong-safety/
├── README.md                 ← you are here
├── docs/
│   ├── project-overview.md
│   ├── lenticular-review.md  ← overseas-informed academic notes
│   └── anjeondong-map-layer.md
└── assets/visuals/           ← curated lenticular & package stills
```

Large original PDFs/Keynotes remain **local** under `5학기 숭실/정책 제안 동작구_유병철/` (not mirrored here—size/IP hygiene).

---

## Author

**Thilo Yoo (유병철)** · [github.com/thilo-yoo](https://github.com/thilo-yoo)

Related portfolio: [IDSX Lab](https://github.com/thilo-yoo/idsx-lab) (separate track: structural biology / IDS).
