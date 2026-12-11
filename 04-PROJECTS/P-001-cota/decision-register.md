# Decision Register: COTA

- **Project ID:** P-001
- **Created:** 2026-12-11
- **Purpose:** Single authoritative reference for decisions that affect multiple documents. Consult this register before editing any project document to identify the canonical value for any shared data point or architectural decision.

---

## Status convention

| Status | Meaning |
|---|---|
| `CONFIRMED` | Established by the available project documentation or user decision. Use this value. |
| `PROPOSED` | A recommendation that requires explicit user approval before treating as final. |
| `APPROVED` | Explicitly accepted by the project owner after being PROPOSED. |
| `PENDING` | Cannot be resolved from available evidence. Requires user input before proceeding. |
| `SUPERSEDED` | An earlier decision replaced by a newer approved decision. Do not use. |

---

## Decision register

| ID | Decision area | Canonical value | Conflict found | Resolution | Status | Affected documents |
|---|---|---|---|---|---|---|
| DR-001 | Coffee variety | **Caturra** (*Coffea arabica* var. Caturra) | `experience-architecture.md` listed "Gesha / Caturra (fictional)" without selecting one | `spec.md` §7 defines Caturra definitively. `experience-architecture.md` corrected. | `CONFIRMED` | experience-architecture.md, spec.md |
| DR-002 | Processing method | **Natural (cereza entera)** — no depulping, no washing | Process timeline (S-014) in both `experience-architecture.md` and `spec.md` listed "Despulpado" and "Lavado" (washed-process steps), contradicting "Natural" stated in S-006, S-008, S-004, FR, and lot code suffix "-N" | Natural confirmed as authoritative. Both process timelines corrected to remove washed-process steps. | `CONFIRMED` | spec.md, experience-architecture.md |
| DR-003 | Fermentation and drying duration | **22 días** — simultaneous (fermentation occurs during drying in natural process) | Brand voice examples in `brand-brief.md` §8 and §10 used "14 hours" as a hypothetical example, inconsistent with the actual 22-day natural process | Brand voice examples updated to match actual product data. Clarifying note added to S-008. | `CONFIRMED` | brand-brief.md, spec.md |
| DR-004 | Country | **Colombia** | None | — | `CONFIRMED` | All documents |
| DR-005 | Region / department | **Huila** | None | — | `CONFIRMED` | All documents |
| DR-006 | Reference zone | **Macizo de Huila** | None (mentioned in brand-brief; consistent with Pitalito location) | — | `CONFIRMED` | brand-brief.md |
| DR-007 | Municipality | **Pitalito** | None | — | `CONFIRMED` | All documents |
| DR-008 | Farm | **Finca La Cima** | None | — | `CONFIRMED` | All documents |
| DR-009 | Coordinates | **2°32'N 75°48'W** | None | — | `CONFIRMED` | All documents |
| DR-010 | Altitude | **1,850 m** (Spanish format: 1.850 m) | None | — | `CONFIRMED` | All documents |
| DR-011 | Lot code | **HLA-24-1850-N** | None | Code structure: H=Huila · L=La Cima · A=Area/lote · 24=year · 1850=altitude · N=Natural | `CONFIRMED` | All documents |
| DR-012 | Harvest | **Octubre 2024** | None | — | `CONFIRMED` | spec.md |
| DR-013 | Lot area | **Lote Norte — 2.4 hectáreas** | None | — | `CONFIRMED` | spec.md |
| DR-014 | Lot status model | **`available` / `sold_out`** controlled via `data/lot.ts` | None | — | `CONFIRMED` | spec.md, technical-plan.md |
| DR-015 | Sold-out notification flow | **PROPOSED** — see §Proposed decisions below | No prior definition: existing docs only specified CTA changes to "Notificarme" and "links to email capture" without defining the form, submission, or error handling | Full PROPOSED spec written in spec.md FR-007–FR-012, S-015 (sold-out mode). Awaiting user approval. | `PROPOSED` | spec.md, technical-plan.md |
| DR-016 | Available coffee formats | **3 formats:** `whole` (Grano entero), `espresso` (Molido espresso), `filter` (Molido filtro) | S-010 (Pedido inline in /lote) showed only 2 formats; S-015 (/pedir form) and data model defined 3 | S-010 corrected to include all 3 formats | `CONFIRMED` | spec.md |
| DR-017 | Pricing | **250g ARS $4.800 · 500g ARS $9.200** | None | Fictional placeholder prices. No format-specific pricing — all formats cost the same per weight. | `CONFIRMED` | spec.md |
| DR-018 | Form submission architecture | **Server Action + Resend API** — `submitOrder()` for order requests; `submitNotification()` for sold-out notifications (PROPOSED) | None | — | `CONFIRMED` / `PROPOSED` | spec.md, technical-plan.md |
| DR-019 | Runtime architecture | **Hybrid:** SSG for all public pages + serverless execution for Server Actions | `technical-plan.md` §1 stated "no server runtime required" while §2 described a Server Action — direct contradiction | §1 corrected: pages are SSG; Server Actions execute as Vercel serverless functions at runtime | `CONFIRMED` | technical-plan.md |
| DR-020 | Animation library | **GSAP + ScrollTrigger** for all scroll-driven and SVG path animations | None | — | `CONFIRMED` | spec.md, technical-plan.md |
| DR-021 | Horizontal process timeline mechanism | **CSS `overflow-x: scroll` with `scroll-snap`** on desktop; GSAP animates step opacity/translateX on viewport entry via IntersectionObserver | Mechanism not previously specified; ambiguous between native CSS scroll and GSAP pin + horizontal movement | Native CSS scroll chosen for simplicity and accessibility. GSAP handles step reveal animation only, not the scroll axis. | `CONFIRMED` | spec.md |
| DR-022 | D3.js usage | **PROPOSED** — see §Proposed decisions below | `spec.md` A-001: "Hand-crafted / D3-generated" (undecided); `technical-plan.md` committed to D3 utilities; both are inconsistent | Evaluation and recommendation written in `technical-plan.md` §3. Awaiting user approval. | `PROPOSED` | technical-plan.md, README.md, spec.md |
| DR-023 | Brand claims classification | Competitive claims in `brand-brief.md` are **strategic positioning statements**, not verified factual claims | §5, §7, §9 of brand-brief presented competitive comparisons as facts | Claims reclassified with explicit labels. Reformulations preserve positioning without asserting unverified competitive facts. | `CONFIRMED` | brand-brief.md |
| DR-024 | Privacy and personal data | Form collects **name + email** (order) or **email + optional name** (notification); data transmitted to Resend; **no data stored**; for portfolio use only | Not previously specified | Defined in spec.md §14 and technical-plan.md §8 | `CONFIRMED` | spec.md, technical-plan.md |
| DR-025 | Rate limiting and anti-spam | **Accept risk for v1** — portfolio site, no real commerce | Not previously specified | Acceptable for portfolio scope. Documented as known limitation. | `CONFIRMED` | technical-plan.md |
| DR-026 | Duplicate notification submissions | **Not prevented in v1** | Not previously specified | Portfolio scope — owner filters duplicates manually. | `CONFIRMED` | spec.md, technical-plan.md |

---

## Canonical origin data

> All project documents, SVG assets, map components, and UI copy must use these values. All data is **fictional** — created for a conceptual portfolio project. No real finca, coordinates, or verified production data are implied.

```
country:        Colombia
region:         Huila
reference zone: Macizo de Huila
municipality:   Pitalito
farm:           Finca La Cima
plot:           Lote Norte
plot area:      2.4 hectáreas
coordinates:    2°32'N 75°48'W
altitude:       1,850 m  (1.850 m in Spanish format)
soil:           Franco-arcilloso volcánico, pH 6.0–6.4
slope:          28°
```

---

## Canonical lot data

> Single source of truth for all current-lot values. All documents and components must derive from these values.

```
lot code:          HLA-24-1850-N
status:            available  (default; controlled via data/lot.ts)
variety:           Caturra  (Coffea arabica var. Caturra)
process:           Natural (cereza entera)
harvest:           Octubre 2024
fermentation:      Aeróbica en cereza entera, 22 días, 14–26°C
  note:            Fermentation occurs simultaneously with drying (natural process).
                   The 22-day period covers both. No depulping, no washing.
drying:            Camas elevadas africanas, 22 días, volteo 3×/día
moisture final:    11.5%
roast profile:     Desarrollo 22%, DTR 18%
roast max temp:    198°C
roast total time:  11 min 40 s
sensory acidity:   7.8 / 10
sensory body:      7.1 / 10
sensory sweetness: 8.4 / 10
sensory aroma:     7.6 / 10
sensory notes:     Fermentación tropical. Fruta roja madura. Chocolate oscuro en el retrogusto.
price 250g:        ARS $4.800
price 500g:        ARS $9.200
currency:          ARS
```

---

## Canonical microclimate data

```
precipitation:  1,800 mm/año
avg temp:       17°C
sun hours:      5.2 h/día
soil type:      Franco volcánico
soil pH:        6.0–6.4
```

---

## Natural process step sequence

> Authoritative 7-step sequence for the De la Cereza al Saco timeline. Replaces the previous washed-process sequence that incorrectly included Despulpado and Lavado.

| Step | Name | Key data point |
|---|---|---|
| 01 | Recolección selectiva | Altitud 1.850 m — densidad máxima |
| 02 | Clasificación de cerezas | Tolerancia de defecto < 5% |
| 03 | Fermentación en cama elevada | Cereza entera, aeróbica, 14–26°C |
| 04 | Secado (22 días) | Volteo 3 veces por día |
| 05 | Reposo en pergamino | Humedad objetivo: 11.5% |
| 06 | Trilla y selección | Lote Norte, 2.4 hectáreas |
| 07 | Tueste | 198°C, DTR 18% |

---

## Proposed decisions pending user approval

### DR-015 — Sold-out notification flow

**Decision required:** Define the complete behavior of the "Notificarme" CTA and notification form when the lot is sold out.

**Existing documentation:** BC-003 and AC-007 establish that the CTA changes to "Notificarme" and "links to email capture." No further definition exists.

**Proposed solution:** When `currentLot.status === 'sold_out'`:

- `/pedir` page renders in **notification mode** (determined at render time from `data/lot.ts`)
- Order form fields (format, weight, notes) are replaced by a simplified notification form
- **Heading:** "NOTIFICARME — HLA-24-1850-N"
- **Body:** "Este lote está agotado. Dejá tu email y te avisamos cuando esté disponible."
- **Fields:** email (required), name (optional)
- **CTA:** "Notificarme"
- **Submission:** separate `submitNotification(formData)` Server Action → Resend email to owner
- **Success state** (inline): "✓ Registrado. Te avisamos cuando el lote esté disponible."
- **Error state** (inline): "Error al enviar. Verificá el email e intentá de nuevo."
- **Duplicate prevention:** not implemented in v1
- **CTAs in sold-out mode elsewhere:** "Notificarme" in S-003 and S-010 navigate to `/pedir`; the page self-determines its mode from `currentLot.status`

**Alternative options:**

| Option | Approach | Trade-off |
|---|---|---|
| A (proposed) | /pedir renders in notification mode | Minimal code, reuses route, consistent with existing Server Action pattern |
| B | Modal inline on /lote | Avoids a page navigation but adds modal complexity and focus management overhead |
| C | `mailto:` link | Zero implementation cost but no UX control, no structured data, relies on user's email client |

**Recommendation:** Option A. Consistent with the established architecture, simple to implement, no new routes or modals required.

**Documents affected:** `spec.md` (FR-007–FR-012, S-015 extension), `technical-plan.md` (§4 actions.ts, §5 component table, §8)

---

### DR-022 — D3.js usage

**Decision required:** Confirm whether D3.js path utilities are needed for the topographic SVG assets, or whether hand-crafted SVGs are sufficient.

**Evaluation:**

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A — Hand-crafted SVG** | Topographic paths drawn in an SVG editor; animated with GSAP | No D3 dependency; full visual control; simpler | Manual work; editing requires SVG editor; not data-driven |
| **B — D3 path utilities (build-time only)** | Generate SVG path strings with `d3-shape`/`d3-path` during development or in a build script | Mathematically consistent contours; easier to adjust elevation bands | Adds dev dependency; overkill for 3–4 fictional, static contour bands |
| **C — D3 at runtime (client component)** | Generate paths in-browser | — | Unnecessary runtime bundle cost; no benefit over B for fixed fictional geometry |

**Recommendation:** Option A for the initial build. The maps are **fictional and static** — they will never be regenerated from real elevation data. D3's strength is data-driven path generation; for fixed fictional geometry, an SVG editor is more direct and removes a dependency. If path quality is unacceptable during production, add `d3-shape`/`d3-path` at that point.

**Mark as:** `PENDING VERIFICATION` — confirm after SVG production attempt.

**Impact:** If Option A is chosen, remove D3 from `technical-plan.md` §3 stack and `README.md`. The `topo-utils.ts` lib file would be removed. GSAP animation code remains unchanged.

**Documents affected:** `technical-plan.md` §3, `README.md`, `spec.md` asset table

---

## Fictional data notice

All geographic data (coordinates, altitude, farm name, municipality, production figures) is **invented for creative and technical demonstration purposes**. COTA is a fully fictional brand. No real farm, producer, traceability system, or geographic verification exists or is implied.

Specifically:
- Finca La Cima does not exist
- Coordinates 2°32'N 75°48'W are illustrative, not GPS-verified
- Altitude 1,850 m is illustrative
- Fermentation times, temperatures, and roast curves are invented

Do not present any of these values as independently verified in public-facing copy or external documentation.
