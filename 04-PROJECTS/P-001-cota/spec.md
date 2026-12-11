# Product and Experience Specification: COTA

- **Project ID:** P-001
- **Version:** 1.0
- **Status:** Approved
- **Last updated:** 2026-12-11
- **Depends on:** Brand Brief BB-001, Experience Architecture v1.0

---

## 1. Purpose and context

COTA is a conceptual specialty coffee brand built as a portfolio piece. The site demonstrates high-quality web craft: custom SVG topographic animations, data-driven product presentation, and a visual identity derived from cartographic language.

This document is the primary reference for building the site. All implementation decisions should trace back to a requirement here.

---

## 2. Goals and non-goals

**Goals:**
- Communicate the COTA brand premise immediately and credibly
- Present the lot dossier as a compelling, data-rich product page
- Demonstrate technical craft: SVG animation, typographic precision, scroll-driven interaction
- Be performant, accessible, and responsive

**Non-goals:**
- Real e-commerce (no payment processing, no inventory system)
- CMS or editorial workflow
- Multi-lot catalog
- User accounts or authentication
- Blog or content section

---

## 3. Audience and user context

Primary: analytically minded specialty coffee consumers. They distrust marketing language. They want specific, verifiable information. They are experienced in the category and do not need education on what specialty coffee is.

Interaction context: likely desktop-first (product research behavior), but mobile must be fully functional.

---

## 4. Business and conversion requirements

| ID | Requirement |
|---|---|
| BC-001 | The order form at `/pedir` must capture: name, email, format preference, weight preference, optional notes |
| BC-002 | Form submission sends a notification email (Resend or similar) — no backend DB required for v1 |
| BC-003 | A "sold out" state must exist for the current lot — changes the CTA from "Pedir" to "Notificarme" |
| BC-004 | All content (lot data, finca data) is controlled via TypeScript data files — no hardcoded copy in components |

---

## 5. Information architecture

See `experience-architecture.md` §2. Routes: `/`, `/lote`, `/terreno`, `/pedir`.

---

## 6. Creative direction

### 6.1 Creative concept

COTA exists for one place. The site is a field dossier: a geographic coordinate, an altitude, a harvest, a documented process. The brand borrows visual language from topographic cartography, not from artisanal craft or cold minimalism.

### 6.2 Visual principles

1. Precision over decoration — every graphic element has a function
2. Data is the design — charts and coordinates are primary content, not ornament
3. Typography carries the identity — the monospace/serif tension is the main visual system
4. Motion reveals, it does not perform — animations expose structure, they do not demand attention
5. The terrain is the hero — landscape over people, place over person

### 6.3 Typography

**Data / coordinates / labels:**
- Font: **IBM Plex Mono** (Google Fonts, free)
- Usage: lot codes, GPS coordinates, altitude values, measurement labels, nav items, form labels
- Style: uppercase, tracked (+0.08em), regular weight
- Size scale: 10px (micro labels) / 12px (data) / 14px (prominent data)

**Narrative / body:**
- Font: **Lora** (Google Fonts, free)
- Usage: section introductions, body text, long-form descriptions in /terreno
- Style: regular and italic; no bold in body
- Size scale: 16px base / 18px comfortable reading / 24px lead paragraphs

**Display / headlines:**
- Font: **Space Grotesk** (Google Fonts, free)
- Usage: section headings, page titles, the brand name "COTA"
- Style: medium (500) or semibold (600); never light
- Size scale: 32px / 48px / 64px / 96px (hero only)

**Loading:** All three families loaded via `next/font/google`. Subsets: latin. Display: swap.

### 6.4 Color system

| Token | Value | Usage |
|---|---|---|
| `color-paper` | `#F5F0E8` | Page background (light sections) |
| `color-ink` | `#1A1612` | Primary text, dark backgrounds |
| `color-terrain` | `#4A5C3F` | Contour lines, terrain accent, active states |
| `color-altitude` | `#C4832A` | Data highlights, elevation markers, accent |
| `color-ash` | `#8A8070` | Secondary text, borders, map detail lines |
| `color-dark-bg` | `#1E1A14` | Hero background, dark section backgrounds |
| `color-dark-surface` | `#2A2520` | Cards and surfaces on dark background |

**Section rhythm:** Dark (hero) → Light → Dark (lot preview) → Light → Dark (CTA). Alternating creates visual rhythm and prevents monotony.

### 6.5 Layout and grid

- **Max content width:** 1280px, centered
- **Horizontal padding:** 24px mobile / 48px tablet / 80px desktop
- **Base grid:** 12-column CSS grid on desktop, single column on mobile
- **Section vertical padding:** 80px mobile / 120px tablet / 160px desktop
- **Data sections:** tighter vertical rhythm — 24px between data rows

### 6.6 Imagery and asset direction

- Aerial and wide-angle landscape photography — terrain, not people
- Macro photography: coffee cherry, fermentation, drying beds, pergamino texture
- All images desaturated 15–20% from original — earthy, documentary treatment
- No lifestyle photography
- Topographic SVGs are generated/hand-crafted, not stock images
- Format: WebP with JPEG fallback; AVIF for critical above-fold images
- All images must have meaningful `alt` text

---

## 7. Page and section specifications

---

### S-001 · Hero — La Coordenada (/)

**Purpose:** Anchor the brand in a specific place. Establish the cartographic visual language immediately.

**Layout:** Full viewport height (100dvh). Dark background (`color-dark-bg`). Two-column desktop: map occupies 55% width left, text 45% right. Single column mobile: map fills width, text below.

**Content:**

```
[Map SVG — TopoMap component]

COTA                                    ← Space Grotesk, 96px desktop / 56px mobile
                                           color-paper

2°32'N  75°48'W  ·  1.850 m            ← IBM Plex Mono, 12px, tracked, color-ash

Una sola finca. Una sola cosecha.       ← Lora, 18px, color-paper at 80% opacity
Un expediente completo.

[Scroll indicator — animated line ↓]
```

**TopoMap SVG spec:**
- Fictional topographic map of a mountain ridge, 3–4 elevation bands
- Contour line colors: `color-terrain` at 20% opacity (outer bands) to 40% opacity (inner bands)
- One elevation spot marker at the peak: the COTA dot + "1.850" label in IBM Plex Mono
- Map is decorative but geographically plausible (Andean ridge profile)
- SVG is inline in the component (not an `<img>`) to enable animation

**Acceptance criteria:**
- AC-001: Hero renders in <1s on a 3G connection (image-free section, SVG only)
- AC-002: Brand premise is legible without scrolling on all breakpoints
- AC-003: TopoMap animation completes before the page title appears

---

### S-002 · El Concepto (/)

**Purpose:** State the brand premise with zero rhetorical padding.

**Layout:** Light section (`color-paper`). 65% max-width centered text column. No images.

**Content:**

```
LOTE HLA-24-1850-N                      ← IBM Plex Mono, 14px, color-terrain, uppercase

COTA existe para un solo lugar.         ← Lora, 24px lead, color-ink
No para "el mejor café de Colombia."
Para un lote específico, en una altitud
específica, en una cosecha específica.

Los datos están en el expediente.       ← Lora, 16px, color-ash
```

**Acceptance criteria:**
- AC-004: Lot code is visually prominent — immediately scannable before reading the paragraph
- AC-005: Section reads in under 10 seconds

---

### S-003 · Vista previa del Lote (/)

**Purpose:** Trigger curiosity about the dossier before navigation.

**Layout:** Dark section (`color-dark-bg`). Single centered column. Minimal — 4 data points and a CTA.

**Content:**

```
EXPEDIENTE ACTIVO                       ← IBM Plex Mono, 10px, color-ash, uppercase, tracked

HLA-24-1850-N                           ← Space Grotesk, 48px, color-paper

1.850 m          Cosecha 2024           ← IBM Plex Mono, 12px, color-ash
Proceso natural  Pitalito, Huila

──────────────────────────────          ← Thin rule, color-ash at 30%

Acidez media-alta · Cuerpo denso        ← Lora italic, 16px, color-paper at 70%

[→ Ver expediente completo]             ← Space Grotesk, 14px, color-altitude, underline on hover
```

**Acceptance criteria:**
- AC-006: CTA is clearly the primary action in this section
- AC-007: If lot status is `sold_out`, CTA changes to "Notificarme" and links to email capture

---

### S-004 · El Proceso (/)

**Purpose:** Show traceability as the core differentiator.

**Layout:** Light section. Three columns on desktop (each step), vertical stack on mobile.

**Content (3 columns):**

```
Column 1 — Recolección
01                                      ← IBM Plex Mono, large, color-ash
RECOLECCIÓN                             ← Space Grotesk
Selectiva manual, en madurez óptima.    ← Lora
Altitud: 1.850 m — densidad máxima.

Column 2 — Proceso
02
PROCESO NATURAL
Secado en camas elevadas, 22 días.
Sin despulpado. Fermentación aeróbica.

Column 3 — Tueste
03
TUESTE
Perfil de desarrollo: 22%. DTR: 18%.
Temperatura máxima: 198°C.
```

**Acceptance criteria:**
- AC-008: Each step has exactly one specific, verifiable data point
- AC-009: Columns collapse to full-width stack on mobile without data loss

---

### S-005 · CTA Final (/)

**Purpose:** Capture intent from full-page readers.

**Layout:** Dark section. Minimal. Centered.

**Content:**

```
[Coordinate decoration: 2°32'N 75°48'W in IBM Plex Mono, faint]

Un solo lote. Mientras dure.            ← Space Grotesk, 32px, color-paper

[Pedir el lote →]                       ← Button, Space Grotesk, color-ink bg color-altitude
```

---

### S-006 · Cabecera del Expediente (/lote)

**Purpose:** Introduce the lot as a technical document.

**Layout:** Full width. Dark background. Two rows: code/status row, then data grid.

**Content:**

```
EXPEDIENTE DE LOTE                      ← IBM Plex Mono, 10px, color-ash

HLA-24-1850-N                           ← Space Grotesk, 72px desktop / 40px mobile, color-paper

● DISPONIBLE                            ← IBM Plex Mono, 12px, color-terrain (green dot)
  AGOTADO (when sold_out)               ← IBM Plex Mono, 12px, color-ash

──────────────────────────────

COORDENADAS        ALTITUD              COSECHA            PROCESO
2°32'N 75°48'W     1.850 m              Octubre 2024       Natural
IBM Plex Mono      IBM Plex Mono        IBM Plex Mono      IBM Plex Mono
10px label / 14px value
```

**Interaction:** Lot code "types" in character by character on page load (see M-003).

**Acceptance criteria:**
- AC-010: Lot code is the visually dominant element on the page
- AC-011: Status (available / sold out) is immediately visible without scrolling
- AC-012: All 4 data fields visible above fold on desktop

---

### S-007 · El Terreno del Lote (/lote)

**Purpose:** Situate the lot geographically with visual evidence.

**Layout:** Light section. Left: map detail SVG (60%). Right: text + elevation profile (40%). Stacked on mobile.

**Content:**

```
[Topographic detail map — 300m radius around the fictional plot]
[ElevationProfile SVG — cross-section showing 1.400m → 1.850m → 1.650m]

Finca La Cima                           ← Space Grotesk
Pitalito, Huila                         ← IBM Plex Mono, color-ash

Lote Norte — 2,4 hectáreas             ← Lora
Suelo: franco-arcilloso volcánico
Pendiente: 28°
```

**Acceptance criteria:**
- AC-013: Elevation profile clearly shows the altitude of the lot relative to surroundings
- AC-014: ElevationProfile animates on viewport entry (see M-004)

---

### S-008 · El Proceso (/lote)

**Purpose:** Document the full transformation from cherry to roasted bean.

**Layout:** Light section. Alternating rows: label left, data right. Full-width.

**Content:**

```
FERMENTACIÓN
─────────────────────────────────
Método            Natural (cereza entera)
Duración          22 días  *
Temperatura       14–18°C (noche) / 22–26°C (día)
Humedad final     11,5%

SECADO
─────────────────────────────────
Método            Camas elevadas africanas
Duración          22 días  *
Volteos           3 veces por día

* En proceso natural, la fermentación ocurre simultáneamente con el secado.
  Los 22 días cubren ambas etapas.

TUESTE
─────────────────────────────────
Perfil            Curva de desarrollo 22%
DTR               18%
Temperatura fin   198°C
Tiempo total      11 min 40 s
```

All labels in IBM Plex Mono, all values in Lora. Thin rules as row separators. The footnote `*` renders in IBM Plex Mono 10px, `color-ash`, below the SECADO block.

**Acceptance criteria:**
- AC-015: Every row has a label and a specific numeric or categorical value — no vague descriptions

---

### S-009 · Perfil Sensorial (/lote)

**Purpose:** Present tasting notes as measured data, not poetry.

**Layout:** Light section. 4 horizontal data bars with label + value.

**Content:**

```
PERFIL SENSORIAL                        ← IBM Plex Mono, 10px, uppercase, tracked

ACIDEZ          ████████░░  7.8 / 10
CUERPO          ███████░░░  7.1 / 10
DULZOR          █████████░  8.4 / 10
AROMA           ████████░░  7.6 / 10

Fermentación tropical. Fruta roja madura.    ← Lora italic, 14px, color-ash
Chocolate oscuro en el retrogusto.
```

Note: the two lines of Lora italic are the only concession to sensory description — kept minimal and factual.

**Interaction:** Bars animate from 0 to their value on viewport entry, staggered 100ms (see M-005).

**Acceptance criteria:**
- AC-016: Values are legible without the bar visualization (accessible fallback)
- AC-017: Animation completes in under 1s total

---

### S-010 · Pedido (/lote)

**Purpose:** Inline conversion — no navigation required.

**Layout:** Dark section. Centered column, 480px max-width.

**Content:**

```
PEDIR ESTE LOTE                         ← Space Grotesk

HLA-24-1850-N · 1.850 m                ← IBM Plex Mono, color-ash

[250g — $4.800]  [500g — $9.200]       ← Toggle buttons, Space Grotesk
[Grano entero]   [Molido espresso]  [Molido filtro]    ← Toggle buttons

[Pedir →]                               ← Primary CTA button → /pedir (pre-fills form)
```

**Sold-out state (when `status === 'sold_out'`):**

The entire section is replaced with:

```
LOTE AGOTADO

HLA-24-1850-N · 1.850 m                ← IBM Plex Mono, color-ash

[Notificarme →]                         ← CTA → /pedir (renders in notification mode)
```

Format and weight selectors are not shown when the lot is sold out.

**Acceptance criteria:**
- AC-018: Pre-selected state when available: 250g + grano entero
- AC-019: Clicking "Pedir →" carries selections as query params to `/pedir`: `?format=whole|espresso|filter&weight=250|500`; `/pedir` pre-fills the matching fields
- AC-019b: "Molido filtro" is a valid selection; query param value is `filter`
- AC-031: When `status === 'sold_out'`, section shows "Notificarme →" CTA linking to `/pedir`; format/weight selectors are hidden

---

### S-011 · La Finca (/terreno)

**Purpose:** Establish the place as the main character.

**Layout:** Full-width image (aerial landscape) with overlaid data.

**Content:**

```
[Aerial landscape image — wide, desaturated, Andean ridge]

FINCA LA CIMA                           ← Space Grotesk, overlaid on image, bottom-left
Pitalito · Huila · Colombia             ← IBM Plex Mono
1.850 metros sobre el nivel del mar
```

---

### S-012 · El Microclima (/terreno)

**Purpose:** Data that explains why this altitude produces this quality.

**Layout:** Light section. 4-column data grid on desktop, 2-column on mobile.

**Content:**

```
PRECIPITACIÓN    TEMPERATURA    HORAS DE SOL    TIPO DE SUELO
1.800 mm/año     17°C promedio  5,2 h/día       Franco volcánico
                                                 pH 6.0–6.4
```

---

### S-013 · La Variedad (/terreno)

**Purpose:** The plant as a species — not marketing, biology.

**Layout:** Light section. Two columns: text left, botanical illustration / macro photo right.

**Content:**

```
VARIEDAD: CATURRA                       ← Space Grotesk

Coffea arabica var. Caturra.            ← Lora
Mutación natural del Bourbon.
Introducida en Huila en los años 60.
Adaptada a alta altitud: grano denso,
acidez pronunciada, alta complejidad.
```

---

### S-014 · De la Cereza al Saco (/terreno)

**Purpose:** Show the full chain of custody without compression.

**Layout:** Horizontal scrollable timeline on desktop. Vertical stack on mobile.

**Steps (7) — Natural process sequence:**

```
01 Recolección selectiva    → 02 Clasificación      → 03 Fermentación en cama
04 Secado (22 días)         → 05 Reposo en pergamino → 06 Trilla y selección
→ 07 Tueste
```

> Steps 03 and 04 are simultaneous — fermentation occurs aerobically during drying. They are shown as separate steps for narrative clarity, not to imply a sequential washed process. Steps 02 Despulpado and 04 Lavado from earlier versions were washed-process steps and have been removed (DR-002).

Each step: IBM Plex Mono number, Space Grotesk name, Lora 1-sentence description, one key data point.

**Acceptance criteria:**
- AC-020: Timeline is not truncated on mobile — all 7 steps visible via scroll
- AC-021: Steps animate in on scroll (see M-008)

---

### S-015 · Pedir (/pedir)

**Purpose:** Minimal order form. Zero friction.

**Layout:** Light page. 480px max-width centered form.

**Content:**

```
PEDIR EL LOTE HLA-24-1850-N

Nombre *
Email *
Formato *    ○ Grano entero   ○ Molido espresso   ○ Molido filtro
Peso *       ○ 250g — $4.800   ○ 500g — $9.200
Notas        [optional textarea]

[Enviar pedido]
```

**Success state (inline, no redirect):**

```
✓ PEDIDO RECIBIDO

Te contactamos en menos de 24 horas
al email registrado.

HLA-24-1850-N · [selected format] · [selected weight]
```

**Acceptance criteria:**
- AC-022: Form validates name, email (required), format and weight (required) before submission
- AC-023: Email input validates format before submission
- AC-024: Submission triggers Resend email to `OWNER_EMAIL` (env var) with order details
- AC-025: Success state replaces the form inline — no page navigation
- AC-026: If pre-filled from `/lote`, format and weight fields are pre-selected

**Sold-out mode — `/pedir` when `status === 'sold_out'` `[PROPOSED — DR-015]`:**

```
NOTIFICARME — HLA-24-1850-N

Este lote está agotado.                 ← Lora, 16px, color-ink
Dejá tu email y te avisamos
cuando esté disponible.

Email *
Nombre       [optional]

[Notificarme]
```

**Success state (sold-out mode):**

```
✓ REGISTRADO

Te avisamos cuando el lote
esté disponible.
```

**Error state (both modes):** Inline error below the submit button: "Error al enviar. Verificá el email e intentá de nuevo."

**Acceptance criteria for sold-out mode `[PROPOSED — DR-015]`:**
- AC-027: When `currentLot.status === 'sold_out'`, `/pedir` renders notification mode; order form fields are not shown
- AC-028: Email field validates format before submission
- AC-029: Submission triggers `submitNotification()` Server Action; owner receives Resend email with email, optional name, and timestamp
- AC-030: Success state replaces the notification form inline; no redirect

---

## 8. Motion and interaction system

| ID | Element | Trigger | Initial state | End state | Duration | Easing | Reduced motion fallback |
|---|---|---|---|---|---|---|---|
| M-001 | TopoMap contour lines | Page load | `stroke-dashoffset: full path length` | `stroke-dashoffset: 0` | 2000ms | ease-in-out | Static, fully drawn |
| M-002 | COTA brand name (hero) | After M-001 completes | `opacity: 0, scale: 0.97` | `opacity: 1, scale: 1` | 600ms | ease-out | Static, visible |
| M-003 | Dossier lot code | Page load (/lote) | Empty string | Full code character by character | 1000ms | linear (typewriter) | Static, fully visible |
| M-004 | ElevationProfile path | Viewport entry (top 80%) | `stroke-dashoffset: full` | `stroke-dashoffset: 0` | 1200ms | ease-out | Static drawn |
| M-005 | Sensory chart bars | Viewport entry | `scaleX: 0` (transform-origin: left) | `scaleX: 1` | 600ms total, 100ms stagger | ease-out | Static at full width |
| M-006 | Section reveals (all pages) | Viewport entry (top 85%) | `opacity: 0, translateY: 24px` | `opacity: 1, translateY: 0` | 400ms | ease-out | Instant — no translate, opacity only |
| M-007 | Process timeline steps | Viewport entry (each step) | `opacity: 0, translateX: -16px` | `opacity: 1, translateX: 0` | 350ms, 150ms stagger | ease-out | Instant reveal |
| M-008 | Terrain timeline steps (/terreno) | Viewport entry within the horizontal scroll container (IntersectionObserver on each step element) | `opacity: 0` | `opacity: 1` | 300ms, 150ms stagger | ease-out | All visible static |

**Implementation:** GSAP + ScrollTrigger for all scroll-driven animations. No CSS animation for complex SVG paths.

**Horizontal timeline mechanism (S-014):** The process timeline uses **CSS `overflow-x: scroll` with `scroll-snap`** on desktop — native horizontal scrolling, not a GSAP-pinned vertical-to-horizontal mapping. GSAP animates step reveal (opacity/translateX) via IntersectionObserver as each step enters the scroll viewport. This avoids scroll hijacking and preserves accessibility. See DR-021.

**Reduced motion:** Detect via `prefers-reduced-motion: reduce`. Disable all translate/scale transforms. Keep opacity fades at ≤200ms. SVGs render fully drawn.

---

## 9. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | All content (lot data, finca data, pricing) sourced from `data/lot.ts` and `data/terrain.ts` | P0 |
| FR-002 | Lot status (`available` / `sold_out`) in `data/lot.ts` controls CTA text and form availability | P0 |
| FR-003 | Order form submits via Server Action to Resend API | P0 |
| FR-004 | Form pre-fill from `/lote` via URL query params (`?format=whole&weight=250`) | P1 |
| FR-005 | No JavaScript required to read the dossier — animations are enhancement only | P1 |
| FR-006 | All routes statically generated at build time (`generateStaticParams` / `export const dynamic = 'force-static'`) | P0 |
| FR-007 | When `currentLot.status === 'sold_out'`, `/pedir` renders in **notification mode**: simplified form replacing the order form `[PROPOSED — DR-015]` | P0 |
| FR-008 | Notification form submits via `submitNotification(formData)` Server Action; sends Resend email to `OWNER_EMAIL` env var `[PROPOSED — DR-015]` | P0 |
| FR-009 | "Notificarme" CTAs in S-003 and S-010 link to `/pedir`; the page self-determines its mode from `currentLot.status` at render time `[PROPOSED — DR-015]` | P0 |
| FR-010 | Notification form success state: inline confirmation, no redirect `[PROPOSED — DR-015]` | P0 |
| FR-011 | Server Action `submitNotification` validates: email (required, valid format, max 254 chars), name (optional, max 100 chars) `[PROPOSED — DR-015]` | P0 |
| FR-012 | On Server Action failure (Resend error or network): return `{ success: false }` and render inline error; never silently fail `[PROPOSED — DR-015]` | P0 |

---

## 10. Non-functional requirements

**Performance:**
- LCP < 2.5s on 4G
- CLS < 0.1
- INP < 200ms
- No render-blocking resources above fold

**Accessibility:**
- WCAG 2.1 AA
- All SVG elements have `aria-label` or `aria-hidden` as appropriate
- Form inputs have associated `<label>` elements
- Focus states visible on all interactive elements (2px solid `color-terrain` outline)
- Keyboard navigable: all interactive elements reachable via Tab
- Screen reader: all data charts have text equivalents in the DOM

**SEO:**
- `<title>`: "COTA — Lote HLA-24-1850-N · 1.850m · Huila"
- `<meta description>`: "Café de especialidad de un solo origen. Finca La Cima, Pitalito, Huila. 1.850 metros. Proceso natural. Lote HLA-24-1850-N."
- Open Graph: title, description, image (map SVG rendered as PNG at 1200×630)
- Structured data: `Product` schema on `/lote`

---

## 11. Responsive behavior

| Breakpoint | Key layout changes |
|---|---|
| Mobile (<768px) | TopoMap: full width, reduced detail. Hero: single column, map above text. Timeline: vertical stack. Sensory chart: text list with values. Nav: hamburger → full-screen overlay. |
| Tablet (768–1199px) | Hero: two columns if width allows. Timeline: horizontal if >900px. Nav: visible links, no hamburger. |
| Desktop (≥1200px) | Full experience. Map with detail. Horizontal timeline. Full sensory visualization. Dossier two-column on wide viewports. |

---

## 12. Asset production plan

| Asset ID | Usage | Description | Format | Source |
|---|---|---|---|---|
| A-001 | Hero TopoMap | Fictional Andean ridge topographic SVG | SVG inline | Hand-crafted / D3-generated |
| A-002 | Lot detail map | Topographic detail of the fictional plot (300m radius) | SVG inline | Hand-crafted |
| A-003 | Elevation profile | Cross-section SVG, 1400m–1850m–1650m | SVG inline | Hand-crafted |
| A-004 | Finca hero image | Aerial landscape, Andean ridge, desaturated | WebP 2400×1350 | Unsplash (license verified) or AI-generated |
| A-005 | Process macro images | Coffee cherry, drying beds, pergamino (optional) | WebP 800×800 | Unsplash (license verified) |

---

## 13. Content and SEO

All content text lives in `data/lot.ts` and `data/terrain.ts` — no hardcoded copy in components. This allows updating the lot without touching components.

```typescript
// data/lot.ts (shape)
export const currentLot = {
  code: 'HLA-24-1850-N',
  status: 'available', // 'available' | 'sold_out'
  coordinates: { lat: '2°32\'N', lng: '75°48\'W' },
  altitude: 1850,
  harvest: 'Octubre 2024',
  process: 'Natural',
  fermentation: { method: 'Natural', duration: '22 días', tempMin: 14, tempMax: 26 },
  drying: { method: 'Camas elevadas africanas', duration: '22 días' },
  roast: { profile: 'Desarrollo 22%', dtr: 18, maxTemp: 198, totalTime: '11 min 40 s' },
  sensory: { acidity: 7.8, body: 7.1, sweetness: 8.4, aroma: 7.6 },
  sensoryNotes: 'Fermentación tropical. Fruta roja madura. Chocolate oscuro en el retrogusto.',
  pricing: { g250: 4800, g500: 9200, currency: 'ARS' },
}
```

---

## 14. Form security and privacy

### Input validation

| Field | Form | Required | Format | Max length | Server-side check |
|---|---|---|---|---|---|
| `name` | Order | Yes | Any string | 100 chars | Strip whitespace, non-empty |
| `email` | Both | Yes | RFC 5322 email | 254 chars | Regex validation |
| `format` | Order | Yes | Enum: `whole` / `espresso` / `filter` | — | Must be in allowed set |
| `weight` | Order | Yes | Enum: `250` / `500` | — | Must be in allowed set |
| `notes` | Order | No | Any string | 500 chars | Strip only |
| `name` | Notification | No | Any string | 100 chars | Strip whitespace if present |

All validation occurs server-side in the Server Action **before** any external call. Client-side validation is an enhancement only and cannot be relied on for security.

Unexpected form fields are ignored — Server Actions read only declared field names from `FormData`.

### Abuse prevention

| Item | Approach |
|---|---|
| Rate limiting | Not implemented in v1 — portfolio site, no real commerce (DR-025) |
| Duplicate submissions | Not prevented in v1 — owner filters duplicates manually (DR-026) |
| Unexpected fields | Ignored — only declared fields are read from FormData |
| API key exposure | `RESEND_API_KEY` is a server-only env var; never referenced in client code |

### Email delivery

| Item | Value |
|---|---|
| Service | Resend |
| Auth | `RESEND_API_KEY` env var (server only) |
| Recipient | `OWNER_EMAIL` env var |
| Order email subject | `[COTA] Pedido — HLA-24-1850-N` |
| Notification email subject | `[COTA] Notificación — HLA-24-1850-N` |
| On delivery failure | Server Action returns `{ success: false }` → inline error shown; API error details never exposed to client |

### Privacy

| Item | Detail |
|---|---|
| Data collected (order) | Name, email, format preference, weight preference, optional notes |
| Data collected (notification) | Email, optional name |
| Purpose | Notify site owner of an order request or availability interest |
| Processing service | Resend (email delivery only) |
| Data stored | No — not persisted in any database; exists only in the email delivered to the owner |
| Retention | No system-level retention; determined by owner's email inbox |
| User disclosure | Form heading and success state make clear this is a request, not a completed transaction |

> **Portfolio notice:** COTA is a demonstration project. No real orders are fulfilled. For a real commercial deployment, a privacy policy covering applicable data protection regulations (GDPR, LGPD, or equivalent) would be required before collecting personal data.

---

## 15. Out of scope

- Payment processing
- User accounts or login
- Order history or tracking
- Multi-lot catalog or archive
- Blog or editorial section
- Multi-language support
- PDF export of the dossier (noted as future enhancement)

---

## 16. Assumptions

| ID | Assumption |
|---|---|
| A-001 | Resend free tier is sufficient for order notification volume on a portfolio site |
| A-002 | No real orders will be fulfilled — the form is a demonstration of the interaction |
| A-003 | Topographic SVGs will be hand-crafted to match the fictional finca geography |
| A-004 | Landscape photography will be sourced from Unsplash (CC0) or generated with AI tools |

---

## 17. Acceptance criteria summary

All section-level acceptance criteria are defined in §7. The build is considered complete when:

- All 15 sections render correctly on mobile, tablet, and desktop
- All motion requirements in §8 are implemented with reduced-motion fallbacks
- All functional requirements in §9 pass manual testing
- Form submission delivers an email to the configured address
- Lighthouse scores: Performance ≥ 90, Accessibility ≥ 95, Best Practices ≥ 90, SEO ≥ 90

---

## 18. Approval

- **Approved by:** Damian L
- **Date:** 2026-12-11
- **Gate:** C
