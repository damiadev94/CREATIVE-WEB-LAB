# Technical Plan: COTA

- **Project ID:** P-001
- **Version:** 1.0
- **Status:** Approved
- **Last updated:** 2026-12-11
- **Depends on:** Specification v1.0 (Gate C approved)

---

## 1. Technical objectives

- **Hybrid architecture:** all public pages pre-rendered at build time (SSG); form submissions execute as Vercel serverless functions via Server Actions at runtime
- Animation performance: 60fps for all GSAP animations; no layout thrash
- Accessibility: WCAG 2.1 AA conformance
- Performance: Lighthouse Performance ≥ 90, LCP < 2.5s
- Maintainability: all content in typed data files — no content changes require component edits

---

## 2. Architecture overview

Hybrid Next.js site. No database, no auth, no dynamic routes.

**Static layer (build time):** All public pages (`/`, `/lote`, `/terreno`, `/pedir`) are statically pre-rendered using Next.js SSG (`force-static`). Content is sourced from `data/lot.ts` and `data/terrain.ts` at build time.

**Serverless layer (runtime):** Form submissions (`submitOrder()`, `submitNotification()`) execute as Vercel serverless functions via Next.js Server Actions. These require a server runtime — the site is not purely static. `RESEND_API_KEY` and `OWNER_EMAIL` are server-only environment variables that exist only in the serverless execution context, never in the client bundle.

```mermaid
flowchart TD
    subgraph BuildTime["Build time (SSG)"]
        DATA["data/lot.ts\ndata/terrain.ts"] --> PAGES
        PAGES["Next.js App Router\nforce-static pages"]
    end

    subgraph Runtime["Runtime (edge/serverless)"]
        ACTION["Server Action\nsubmitOrder()"]
        RESEND["Resend API\n(email notification)"]
        ACTION --> RESEND
    end

    PAGES --> Vercel
    PAGES -- form submit --> ACTION
```

---

## 3. Technology stack

| Layer | Technology | Version | Justification |
|---|---|---|---|
| Framework | Next.js (App Router) | 15.x | SSG, Server Actions, `next/font`, familiar stack |
| Styling | Tailwind CSS | 4.x | Utility-first, design token system via CSS vars |
| Animation | GSAP + ScrollTrigger | 3.x | Precise SVG path animation, scroll-driven reveals |
| SVG / charts | D3.js (path utilities only) `[PROPOSED — DR-022]` | 7.x | Contour path math for TopoMap; no DOM rendering. **Evaluate against hand-crafted SVGs first** — if the fictional paths can be drawn manually, D3 can be removed entirely. Add only if path math proves necessary. |
| Email | Resend | latest | Simple transactional email, generous free tier |
| Fonts | Google Fonts via next/font | — | IBM Plex Mono, Lora, Space Grotesk |
| Deploy | Vercel | — | Native Next.js integration |
| Type checking | TypeScript | 5.x | Strict mode |

**Rejected alternatives:**
- Framer Motion: less control over SVG `stroke-dashoffset` and sequential path animations
- Three.js: overkill for 2D SVG cartographic elements
- Contentful/Sanity CMS: unnecessary overhead for a single-lot static site
- CSS animations: insufficient control for GSAP ScrollTrigger scroll-scrubbing

---

## 4. Application structure

```
cota/
├── app/
│   ├── layout.tsx                  ← Root layout: fonts, global CSS, Nav
│   ├── page.tsx                    ← Home (/)
│   ├── lote/
│   │   └── page.tsx                ← /lote
│   ├── terreno/
│   │   └── page.tsx                ← /terreno
│   └── pedir/
│       ├── page.tsx                ← /pedir
│       └── actions.ts              ← submitOrder() Server Action
├── components/
│   ├── topo/
│   │   ├── TopoMap.tsx             ← Hero SVG map (D3 paths + GSAP animation)
│   │   └── ElevationProfile.tsx    ← Cross-section SVG with animation
│   ├── lot/
│   │   ├── DossierHeader.tsx       ← Lot code typewriter + data grid
│   │   ├── SensoryChart.tsx        ← Animated data bars
│   │   ├── ProcessData.tsx         ← Fermentation / drying / roast table
│   │   └── LotPreview.tsx          ← Home preview card (S-003)
│   ├── terrain/
│   │   └── ProcessTimeline.tsx     ← Horizontal/vertical 7-step timeline
│   ├── order/
│   │   └── OrderForm.tsx           ← /pedir form with Server Action
│   └── ui/
│       ├── Nav.tsx                 ← Fixed top navigation
│       ├── SectionReveal.tsx       ← Scroll-triggered fade-up wrapper
│       └── CoordinateText.tsx      ← IBM Plex Mono coordinate display
├── data/
│   ├── lot.ts                      ← Current lot data (typed)
│   └── terrain.ts                  ← Finca and process data (typed)
├── lib/
│   ├── topo-utils.ts               ← D3 path generation for contour lines
│   └── resend.ts                   ← Resend client singleton
├── styles/
│   └── globals.css                 ← Tailwind base + CSS custom properties
└── public/
    └── images/                     ← Optimized WebP landscape and macro photos
```

---

## 5. Components and responsibilities

| Component | Responsibility | Notes |
|---|---|---|
| `TopoMap` | Render fictional topographic SVG; animate contour lines on mount | Client component; GSAP on mount; `aria-hidden` |
| `ElevationProfile` | Render cross-section path; animate on viewport entry | Client component; IntersectionObserver + GSAP |
| `DossierHeader` | Display lot header data; typewriter animation on code | Client component |
| `SensoryChart` | Render 4 data bars; animate scaleX on viewport entry | Client component; fallback `<ul>` for no-JS |
| `ProcessData` | Render fermentation/drying/roast rows from data | Server component |
| `LotPreview` | Home section S-003 — static preview of current lot | Server component |
| `ProcessTimeline` | 7-step timeline; horizontal scroll on desktop | Client component (scroll behavior) |
| `OrderForm` | Controlled form; calls `submitOrder()` Server Action | Client component; inline success state |
| `SectionReveal` | Wraps any section; triggers fade-up on viewport entry | Client component; respects `prefers-reduced-motion` |
| `Nav` | Fixed top nav; 4 links + coordinate display | Client component (scroll-aware coordinate) |

---

## 6. Data architecture

No database. All content in TypeScript files imported at build time.

```typescript
// data/lot.ts
export type LotStatus = 'available' | 'sold_out'
export type ProcessType = 'Natural' | 'Washed' | 'Honey'
export type Format = 'whole' | 'espresso' | 'filter'

export interface Lot {
  code: string
  status: LotStatus
  coordinates: { lat: string; lng: string }
  altitude: number
  harvest: string
  process: ProcessType
  finca: string
  region: string
  fermentation: { method: string; duration: string; tempMin: number; tempMax: number }
  drying: { method: string; duration: string }
  roast: { profile: string; dtr: number; maxTemp: number; totalTime: string }
  sensory: { acidity: number; body: number; sweetness: number; aroma: number }
  sensoryNotes: string
  pricing: Record<string, number> & { currency: string }
}

export const currentLot: Lot = { ... }
```

```typescript
// data/terrain.ts
export interface Terrain {
  fincaName: string
  municipality: string
  department: string
  coordinates: { lat: string; lng: string }
  altitude: number
  precipitation: string
  avgTemp: number
  sunHours: number
  soilType: string
  soilPH: string
  variety: { name: string; species: string; description: string }
  processSteps: Array<{ id: number; name: string; description: string; keyData: string }>
}
```

---

## 7. API and integrations

| Integration | Purpose | Auth method |
|---|---|---|
| Resend | Order notification email to site owner | API key in `RESEND_API_KEY` env var |
| Resend | Sold-out notification email `[PROPOSED — DR-015]` | Same `RESEND_API_KEY` env var |

No other external APIs. No analytics in v1 (can be added via Vercel Analytics without code changes).

---

## 8. Form submission and security

### Server Actions

| Action | File | Purpose |
|---|---|---|
| `submitOrder(formData)` | `app/pedir/actions.ts` | Validates order request; sends order email via Resend |
| `submitNotification(formData)` | `app/pedir/actions.ts` | Validates notification signup; sends notification email via Resend `[PROPOSED — DR-015]` |

### Validation pattern

Both actions perform server-side validation **before** any external call:

```typescript
// submitOrder — representative validation
const name = formData.get('name')?.toString().trim()
const email = formData.get('email')?.toString().trim()
const format = formData.get('format')?.toString()
const weight = formData.get('weight')?.toString()

if (!name || name.length > 100) return { success: false, error: 'invalid_name' }
if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return { success: false, error: 'invalid_email' }
if (!['whole', 'espresso', 'filter'].includes(format ?? '')) return { success: false, error: 'invalid_format' }
if (!['250', '500'].includes(weight ?? '')) return { success: false, error: 'invalid_weight' }
```

### Environment variables

| Variable | Purpose | Scope |
|---|---|---|
| `RESEND_API_KEY` | Resend authentication | Server only — never in client bundle |
| `OWNER_EMAIL` | Recipient for order and notification emails | Server only |

### Error handling

- If Resend call fails: return `{ success: false, error: 'send_failed' }`
- Client renders an inline error message; never reveals API error details
- Server Actions must not throw unhandled exceptions

### Known limitations for v1

- **Rate limiting:** not implemented — portfolio site with no real commerce (DR-025)
- **Duplicate submissions:** not prevented — owner filters duplicates manually (DR-026)

---

## 9. Animation and interaction strategy

All scroll-driven animations use GSAP ScrollTrigger. Client components initialize GSAP in `useEffect` and clean up in the return function.

```typescript
// Pattern for all scroll-triggered animations
useEffect(() => {
  const ctx = gsap.context(() => {
    ScrollTrigger.create({ ... })
  }, containerRef)
  return () => ctx.revert()
}, [])
```

**Reduced motion:** All animation components read `window.matchMedia('(prefers-reduced-motion: reduce)')` before initializing GSAP. When true: SVGs render fully drawn, typewriter renders instantly, bars render at full width, section reveals use opacity only (no translate).

**SVG path animation technique (TopoMap, ElevationProfile):**
1. Measure path total length via `path.getTotalLength()`
2. Set `strokeDasharray` and `strokeDashoffset` to path length
3. GSAP tween `strokeDashoffset` to 0

This technique requires client-side rendering. SVGs must have a meaningful static fallback (fully drawn) for the no-JS case.

---

## 10. Asset management

| Asset type | Format | Optimization | Storage |
|---|---|---|---|
| Landscape photos | AVIF + WebP fallback | `next/image`, width 2400px max, quality 80 | `/public/images/` |
| Macro photos | WebP | `next/image`, width 800px, quality 85 | `/public/images/` |
| SVG maps | Inline SVG | Minified, no raster fallback | Component files |

---

## 11. Performance considerations

- **LCP target:** < 2.5s — hero is SVG-only (no image LCP element), so LCP is likely the brand headline text
- **Fonts:** `next/font/google` with `display: swap`; subset to `latin`; preloaded
- **Images:** `next/image` with explicit `width`/`height`; `priority` on the finca hero
- **GSAP:** imported only in client components; no tree-shaking issues with named imports
- **D3:** only `d3-shape` and `d3-path` imported — not the full D3 bundle
- **Bundle:** no dynamic imports needed given the small page count; all routes statically generated

---

## 12. Accessibility implementation

- **Conformance:** WCAG 2.1 AA
- **Semantic structure:** `<main>`, `<nav>`, `<section>` with `aria-label`, `<h1>`–`<h3>` hierarchy
- **SVG:** decorative SVGs have `aria-hidden="true"`; informative SVGs (ElevationProfile, SensoryChart) have `role="img"` and `aria-label` with text equivalent
- **SensoryChart:** bars are visual enhancement; underlying `<ul>` with values is always present in DOM
- **Forms:** all inputs have `<label for>`; error messages have `role="alert"`
- **Focus:** `focus-visible` ring: `2px solid var(--color-terrain)`, `outline-offset: 2px`
- **Keyboard:** all interactive elements reachable; modal/overlay (mobile nav) traps focus
- **Reduced motion:** see §9

---

## 13. SEO implementation

- **Metadata:** defined in `app/layout.tsx` and per-page `metadata` exports
- **Structured data:** `Product` JSON-LD on `/lote` with `name`, `description`, `offers`
- **Sitemap:** `app/sitemap.ts` — static, 4 URLs
- **Robots:** default allow all
- **Canonical:** Next.js default canonical per page
- **OG image:** static `/public/og.png` (map SVG rendered as 1200×630)

---

## 14. Security considerations

See §8 for the full form validation and security specification.

Summary:
- **`RESEND_API_KEY`:** server-only env var; never exposed to client bundle
- **`OWNER_EMAIL`:** server-only env var; configures the email recipient
- **Server Actions:** validate all form inputs server-side before calling Resend; unexpected fields ignored
- **No user data stored:** form submissions go directly to email; no DB, no logs of PII
- **Third-party scripts:** none in v1; Vercel Analytics (if added) is privacy-first by default
- **Rate limiting:** not implemented in v1 — acceptable for portfolio scope (DR-025)
- **Privacy:** see spec.md §14 for the complete data handling specification

---

## 15. Deployment strategy

| Environment | Trigger | Branch |
|---|---|---|
| Development | Manual (`next dev`) | — |
| Preview | Vercel auto-deploy | Any non-main branch |
| Production | Vercel auto-deploy | `main` |

**CI:** Vercel runs `tsc --noEmit` and `next build` on every push. No additional CI pipeline needed for v1.

---

## 16. Testing strategy

| Type | Scope | Tool | When |
|---|---|---|---|
| Type checking | Full codebase | `tsc --noEmit` | On every commit (Vercel CI) |
| Build verification | Full build | `next build` | On every commit (Vercel CI) |
| Manual QA | All sections, all breakpoints, form submission | Browser | Before marking complete |
| Accessibility | WCAG 2.1 AA | axe DevTools (browser extension) | Before marking complete |
| Performance | Lighthouse | Chrome DevTools | Before marking complete |

---

## 17. Risks and trade-offs

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| TopoMap SVG complexity causes layout shift | Medium | High (CLS) | Set explicit `viewBox` and `width`/`height` on SVG; test CLS in Lighthouse |
| GSAP bundle size | Low | Medium | Import only used plugins: `gsap`, `ScrollTrigger` |
| Resend free tier limits | Low | Low | Portfolio site — volume negligible |
| Landscape photo not available as CC0 | Medium | Medium | Confirm Unsplash license before using; AI generation as fallback |

---

## 18. Implementation sequence

**Phase 1 — Foundation** (1–2 days)
- [ ] Init Next.js 15 project with TypeScript + Tailwind
- [ ] Configure `next/font` for IBM Plex Mono, Lora, Space Grotesk
- [ ] Define CSS custom properties (color tokens, spacing scale)
- [ ] Create `data/lot.ts` and `data/terrain.ts` with full typed content
- [ ] Build `Nav` and root layout

**Phase 2 — Home** (2–3 days)
- [ ] Build `TopoMap` SVG with D3 paths
- [ ] Implement GSAP contour draw-on animation (M-001, M-002)
- [ ] Build Hero section (S-001)
- [ ] Build El Concepto (S-002), LotPreview (S-003), El Proceso (S-004), CTA (S-005)
- [ ] Implement `SectionReveal` with ScrollTrigger
- [ ] Reduced motion handling for all Home animations

**Phase 3 — /lote** (2 days)
- [ ] Build `DossierHeader` with typewriter (M-003)
- [ ] Build `ElevationProfile` SVG with animation (M-004)
- [ ] Build `ProcessData` table (S-008)
- [ ] Build `SensoryChart` with animated bars (M-005, S-009)
- [ ] Build inline `Pedido` section (S-010)

**Phase 4 — /terreno + /pedir** (2 days)
- [ ] Build finca hero (S-011), microclimate grid (S-012), variety section (S-013)
- [ ] Build `ProcessTimeline` horizontal/vertical (S-014)
- [ ] Build `OrderForm` with `submitOrder()` Server Action and Resend integration (S-015)
- [ ] Implement success state and pre-fill from query params
- [ ] Implement sold-out notification mode in `/pedir` with `submitNotification()` Server Action (FR-007–FR-012) `[PROPOSED — DR-015]`

**Phase 5 — Polish and QA** (1–2 days)
- [ ] Full responsive pass: mobile, tablet, desktop
- [ ] Accessibility audit (axe DevTools)
- [ ] Reduced motion pass
- [ ] Lighthouse audit — resolve Performance and Accessibility findings
- [ ] SEO metadata and structured data
- [ ] Deploy to Vercel production
