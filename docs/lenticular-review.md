# Lenticular panels — academic notes & overseas-informed applications

*English primary. Short Korean cues in italics.*  
*렌티큘러 패널: 광학 기반 각도 반응형 정보 전달에 대한 고찰과 적용 지점*

---

## 1. What a lenticular panel is (optical fact)

A **lenticular** display pairs an interleaved multi-frame image with a sheet of **cylindrical microlenses**. Each lens steers a narrow angular slice of the composite print to the viewer, so the perceived frame depends on **viewpoint** (flip, morph, zoom, or stereoscopic depth).

Key parameters:

| Parameter | Why it matters |
|-----------|----------------|
| LPI (lenses per inch) | Trade-off between resolution and number of frames / viewing distance |
| Lens orientation | Vertical vs horizontal flips change which motion triggers a frame change |
| Frame count | Too many frames in one panel → ghosting / ink bleed (project memo’s “distance-as-timeline” is a mitigation) |
| Substrate (e.g. PETG) | Outdoor durability, formability for modular fence skins |

*핵심: 전력·AI 없이, **시야각**만으로 다른 메시지를 걸 수 있다.*

---

## 2. Why cities and streets care (design theory, not gadgetry)

Street safety literature consistently treats **visibility, clarity, and multi-user design** as core levers—not only enforcement. Global street-design resources (e.g. NACTO *Urban Street Design Guide*; Global Designing Cities *Global Street Design Guide*; WRI *Cities Safer by Design*) emphasize:

- Safe, legible pedestrian space
- Reduced visual clutter that competes with critical cues
- Designs that work for diverse ages and abilities

Lenticular media sit in a **narrow but useful niche**:

> Deliver **high-salience messages only when the geometric relationship (distance / height / approach) says the risk is imminent**, while remaining quiet the rest of the time.

That maps onto contemporary problems: **phone-distracted walking**, **child eye-height**, **slope approach**, and **construction-edge conflict**.

---

## 3. Overseas / international reference points

These are **analogies for capability and precedent**, not claims that Dongjak already deployed the same systems.

### 3.1 Large-format lenticular in transit & civic space (US / commercial-public hybrids)

- **Transit / subway campaigns (e.g. large-format lenticular posters in New York systems)** — Industry portfolios document multi-foot lenticular posters engineered for moving viewers in stations and corridors. Lesson: **viewer motion is a feature**, not a bug; flip frames can be timed for approach paths.  
  (Trade case documentation: large-format lenticular galleries for transit and murals.)

- **Permanent multimodal installations (e.g. Chicago transit station art programs using backlit lenticular walls)** — Show that lenticular can leave the pure ad category and become **public-environment material** with controlled LPI and backlighting.  
  Lesson for safety fences: treat optics as **architectural finish**, not stickers.

### 3.2 Outdoor / OOH lenticular & 3D lens signage (EU / global print industry)

- **European lenticular print industry** positions sheets for retail, POP, and outdoor-facing campaigns with explicit guidance on **viewing distance, motion axis, and regulatory/safety datasheets for materials**.  
  Lesson: outdoor use is a **specification problem** (LPI, UV, mounting), not only a design joke.

- **Agfa and similar 3D lens technologies for printed signage** — Industrial path to depth/motion effects on large boards.  
  Lesson: municipalities already accept **optical attention devices** in the signage economy; the ethical task is redirecting them from pure commerce to **safety-critical timing**.

### 3.3 Computational / HCI research (viewpoint-dependent objects)

- **MIT HCI / SCF work on 3D-printed objects with lenticular surfaces** (viewpoint-dependent appearance; pose guidance examples such as exercise equipment that shows arrows vs checkmarks by viewing angle).  
  Lesson for AnjeonDong: **angle as interaction primitive** is academically established beyond print ads—usable for **instruction and error prevention**.

### 3.4 Construction-edge & temporary works (design-system analogies)

Not lenticular-specific, but framing precedents used in the Dongjak brief:

| Reference | Transferable idea |
|-----------|-------------------|
| **London Crossrail hoarding design guidelines** | Visual order, consistent temporary fence language, reduced visual pollution, integrated pedestrian-friendly detailing |
| **Tokyo Shibuya-area redevelopment practices (as cited in project notes)** | Sensor-assisted floor-level cues for smartphone walkers; low-noise information surfaces |
| **Modular temporary noise barriers (Singapore-style modular practice, as cited)** | Re-deployable modules—aligns with reusable lenticular fence skins |
| **Dalux / Work Wallet-style public safety observation via QR** | Open reporting loops for near-misses around sites (UK / global construction tech) |

*크로스레일·시부야 등은 “동일 제품을 복제”가 아니라 **임시 가로 경계의 정돈·행동 유도·모듈성** 레퍼런스.*

### 3.5 Domestic execution channel (budget realism)

- **Seoul integrated smart poles (S-Pole)** — Public smart-street hardware with reported child-zone safety effects in city materials; useful as a **budget/channel precedent**, not as optical identity.

---

## 4. Mapping optics → Dongjak design moves

| Optical lever | AnjeonDong / 오감안전 application |
|---------------|-------------------------------------|
| Distance-dependent flip | Far: quiet fence. Near: STOP / DANGER |
| Horizontal lenses | Child vs adult message without AI |
| Dual height bands | Two rows of panels for eye-height bands |
| Slope approach | Different copy for uphill vs downhill |
| PETG modular skin | Swap panels as site phases change |

Ghosting control: prefer **spatial sequencing of panels along the walk** (macro track) over stuffing many frames into one sheet.

---

## 5. Risks & design ethics

| Risk | Mitigation |
|------|------------|
| Distraction / novelty overload | Reserve high-chroma frames for **near-field only** |
| Wrong LPI for walking speed | Specify for pedestrian distance, not retail shelf |
| Material failure outdoors | PETG + UV + mounting specs; modular replacement |
| Equity | Pair with tactile/audio devices—never vision-only |
| Overclaim | Angle targeting ≠ guaranteed age detection; validate on site |

---

## 6. What to reuse next

1. **Two-track PETG memo** (macro distance + micro height) as a design pattern card.  
2. **Gallery stills** in `assets/visuals/` for decks and future proposals.  
3. **Ordinance-style attachment** (treat as *통행안전시설* language) when talking to municipalities.  
4. **Map layer** (AnjeonDong) when the next project needs pre-trip awareness, not only curb-side hardware.

---

## 7. Selected external pointers (starting set)

- NACTO — *Urban Street Design Guide*  
- Global Designing Cities Initiative — *Global Street Design Guide*  
- WRI — *Cities Safer by Design*  
- Industry: Lenticular Europe / DP Lenticular technical notes (viewing distance, LPI, regulations)  
- HCI: “Lenticular Objects” / viewpoint-dependent 3D-printed surfaces (MIT HCI / SCF demo literature)  
- Transit lenticular portfolios (large-format civic/transit installations)

*This note is a curated brief for portfolio and mentoring use—not a systematic literature review.*
