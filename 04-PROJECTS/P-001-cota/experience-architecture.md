# Experience Architecture: COTA

- **Project ID:** P-001
- **Version:** 1.0
- **Status:** Approved
- **Last updated:** 2026-12-11
- **Depends on:** Brand Brief BB-001 (Gate B approved)

---

## 1. Experience objectives

1. **Understand** — The visitor grasps the COTA premise in the first scroll: this is not generic specialty coffee, it is a specific coordinate with documented evidence.
2. **Explore** — The visitor enters the lot dossier and reads it as a credible technical document.
3. **Trust** — The precision and transparency of the data builds confidence without emotional manipulation.
4. **Act** — The visitor requests the current lot with minimal friction.

**Primary conversion:** submission of the order form at `/pedir`.
**Secondary signal:** time spent in `/lote` — depth of engagement with the dossier indicates intent.

---

## 2. Information architecture

### Sitemap

```
COTA
├── / (Home)
├── /lote → Full dossier of the current lot
├── /terreno → The place, the process, the finca
└── /pedir → Order form
```

### Page inventory

| Page / Route | Purpose | Primary action | Notes |
|---|---|---|---|
| `/` | Establish the concept. Anchor the brand in the place. | → /lote | Hero must work in <5 seconds |
| `/lote` | Complete dossier of the current lot. Product as evidence. | → /pedir | Main conversion page |
| `/terreno` | The land as protagonist. Process. Microclimate. | → /lote | Trust-building; not required for conversion |
| `/pedir` | Minimal order form. Zero friction. | Submit | No cart, no account, no upsell |

---

## 3. Page and section hierarchy

### Home `/`

| # | Section | Purpose | Primary content | Action |
|---|---|---|---|---|
| 1 | **Hero — La Coordenada** | Anchor the brand in the terrain. Establish the visual language immediately. | Animated topographic SVG map. Coordinates. Brand name as elevation marker. Tagline. | Scroll |
| 2 | **El Concepto** | State the premise without emotional language. Show the lot code. | 2–3 sentences. Lot code `HLA-24-1850-N` prominent. No adjectives. | — |
| 3 | **Vista previa del Lote** | Trigger curiosity before entering the dossier. | Lot code + altitude + harvest date + 1 sensory data point. | → /lote |
| 4 | **El Proceso** | Show traceability as a differentiator. | 3 steps: Recolección → Procesado → Tueste. One key data point each. | — |
| 5 | **CTA final** | Capture intent from visitors who scrolled the full page. | One line of copy. One button. Coordinates as decoration. | → /pedir |

### Lote `/lote`

| # | Section | Purpose | Primary content | Action |
|---|---|---|---|---|
| 1 | **Cabecera del expediente** | Introduce the lot as a technical document. | Code, GPS coordinates, altitude, harvest date, process, status (available/sold out). | — |
| 2 | **El terreno del lote** | Situate the lot geographically. | Topographic map fragment showing the specific plot. Animated elevation profile SVG. | — |
| 3 | **El proceso** | Document the transformation. | Fermentation method + time + temperature. Drying method + days. Roast: curve description, development time ratio. | — |
| 4 | **Perfil sensorial** | Tasting notes as measured data. | Acidity / body / sweetness / aroma — values on a scale (0–10). No poetic adjectives. | — |
| 5 | **Pedido** | Direct conversion. No navigation required. | Format (whole bean / ground), weight (250g / 500g), price, one CTA. | → /pedir |

### Terreno `/terreno`

| # | Section | Purpose | Primary content |
|---|---|---|---|
| 1 | **La Finca** | The place as the main character. | Aerial photography. Name: Finca La Cima. Location: Pitalito, Huila. Altitude: 1.850 m. |
| 2 | **El Microclima** | Data that explains the quality. | Annual rainfall, average temperature, sun hours, soil type (volcanic, well-drained). |
| 3 | **La Variedad** | The plant as a species. | Variety: Caturra. Botanical characteristics. Regional history. |
| 4 | **De la cereza al saco** | The full process without skipping steps. | Timeline (Natural process): Recolección → Clasificación → Fermentación en cama → Secado (22 días) → Reposo en pergamino → Trilla y selección → Tueste. |

### Pedir `/pedir`

| # | Section | Purpose |
|---|---|---|
| 1 | **Resumen del lote** | Confirm what the visitor is ordering (lot code, brief description). |
| 2 | **Formulario** | Name, email, format (whole/ground), weight (250g/500g), notes. No account required. |
| 3 | **Confirmación** | Inline success state after submission. No redirect. |

---

## 4. User journeys

### Journey 1: Discovery → Conversion (primary)

**User:** First-time visitor arriving from social or search
**Goal:** Understand what COTA is and order if convinced

```
/ (Hero) → scroll El Concepto → scroll Vista previa → /lote → scroll dossier → /pedir → submit ✓
```

**Key decision point:** End of Hero — does the premise earn continued attention?
**Drop-off risk:** Between / and /lote — the concept section must be specific enough to reward curiosity without over-explaining.

### Journey 2: Direct product intent

**User:** Referred by someone who already knows COTA
**Goal:** See the current lot and order

```
/lote → scan dossier → pedido section → /pedir → submit ✓
```

**Drop-off risk:** Sensory profile section — if the data format feels opaque, conversion stalls.

### Journey 3: Skeptic / researcher

**User:** Interested but needs to verify the brand's credibility
**Goal:** Understand the origin and process before buying

```
/ → /terreno → /lote → /pedir ✓
```

**Drop-off risk:** /terreno must feel like evidence, not marketing. If it reads as promotional, trust breaks.

---

## 5. Navigation logic

- **Primary nav:** Fixed top. 4 text links: Lote · Terreno · Pedir · [coordinates as ambient element, not a link]. No logo lockup — the brand name appears in the hero, not the nav.
- **In-page:** Continuous scroll on Home and /terreno. /lote uses scroll with optional in-page anchor nav for the dossier sections on desktop.
- **Primary CTA placement:** Hero (secondary), Vista previa del Lote (primary), bottom of /lote (primary), nav (persistent "Pedir" link).
- **Mobile nav:** Full-screen overlay on hamburger. Topographic texture as background. 4 links, large.
- **Back-flow:** Standard browser back. No custom back navigation needed.

---

## 6. Content hierarchy

| Section | Primary (always visible) | Secondary (supporting) | Optional (progressive) |
|---|---|---|---|
| Hero | Map + coordinates + brand name | Tagline | Scroll indicator |
| El Concepto | Lot code + premise statement | 1–2 supporting sentences | — |
| Cabecera expediente | Lot code + coordinates + status | Altitude + harvest date | Process label |
| Perfil sensorial | 4 data bars with values | Scale reference | Methodology note |
| Pedido (in /lote) | Format selector + price + CTA | Weight options | — |

---

## 7. Interaction concepts

| Section | Concept | Purpose |
|---|---|---|
| Hero — TopoMap | SVG contour lines draw on page load (stroke-dasharray animation). COTA elevation marker appears last. | Establishes the cartographic metaphor as the first interactive moment |
| Cabecera expediente | Lot code "types" in character by character on page load (typewriter effect). | Reinforces the documentary/terminal metaphor |
| ElevationProfile (/lote) | SVG path animates on viewport entry — traces the altitude cross-section of the fictional plot. | Makes the key quality signal (altitude) visible and legible |
| Perfil sensorial (/lote) | Data bars grow from 0 on viewport entry, staggered. | Tasting notes as measurement, not poetry |
| ProcessTimeline (/terreno) | Horizontal scroll on desktop. Steps reveal on scroll. Vertical stack on mobile. | Shows the complete chain without compression |
| Nav coordinate | Small coordinate display in nav changes subtly on scroll to reflect current page section. | Ambient brand reinforcement without distraction |

---

## 8. Storytelling and conversion flow

The narrative arc moves through four registers:

1. **Place** (Hero): You arrive at a coordinate. The map makes it real.
2. **Premise** (El Concepto): One sentence explains why this brand exists differently.
3. **Evidence** (/lote): The dossier proves the premise. Every claim has a number.
4. **Action** (/pedir): The form is the natural conclusion of evidence reviewed.

Trust is not asserted. It is accumulated through the specificity of the data at every step.

---

## 9. Responsive experience

| Breakpoint | Key differences |
|---|---|
| Mobile (<768px) | TopoMap reduced but present (not removed). Process timeline becomes vertical. Sensory chart as a list with values, not a visual chart. Full-screen nav overlay. Single-column layout throughout. |
| Tablet (768–1199px) | Timeline can go horizontal if viewport allows. Nav remains visible (no hamburger). Sensory chart as simplified visualization. |
| Desktop (≥1200px) | Full experience: animated topo map with detail, horizontal timeline with scroll, sensory chart as full visualization, dossier with side-by-side layout on wide viewports. |

**Reduced motion:** All SVG draw-on animations fall back to static fully-drawn state. Typewriter effect falls back to instant display. Section reveals fall back to instant opacity with no translate. No content is hidden behind motion — motion is enhancement only.

---

## 10. Open questions

| ID | Question | Impact | Resolution |
|---|---|---|---|
| Q-001 | Should /pedir include price? This is a portfolio piece — a placeholder price or "contact for pricing" is acceptable. | Low | Resolved: use a fictional placeholder price (e.g., ARS $4.800 / USD $12) |
| Q-002 | Does the lot dossier include a downloadable PDF version (reinforcing the document metaphor)? | Medium | Out of scope for v1 — noted as enhancement |
| Q-003 | Is there a "sold out" state for the lot? | Medium | Yes — the lot header shows an `AGOTADO` status badge when sold out; CTA becomes "Notificarme" |

---

## 11. Approval

- **Approved by:** Damian L
- **Date:** 2026-12-11
- **Gate:** B
