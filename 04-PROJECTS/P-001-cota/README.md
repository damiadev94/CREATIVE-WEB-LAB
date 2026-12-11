# P-001 — COTA

**Type:** Conceptual / Portfolio
**Status:** Specification
**Phase:** Specification → Ready for development
**Last updated:** 2026-12-11

---

## What is this project

COTA is a conceptual specialty coffee brand built as a portfolio piece. The brand premise: a single-origin coffee documented with cartographic precision. Everything — name, product, finca, process, data — is fictional and invented for creative and technical demonstration purposes.

The site is designed to showcase distinctive web craft: custom SVG topographic animations, data-driven product presentation, and a strong visual identity derived from cartographic language.

---

## Documents

| Document | Purpose | Status |
|----------|---------|--------|
| [brand-brief.md](brand-brief.md) | Brand strategy: positioning, personality, voice, visual direction | Approved |
| [experience-architecture.md](experience-architecture.md) | Site structure, page hierarchy, user journeys, interaction concepts | Approved |
| [spec.md](spec.md) | Full product and experience specification — primary build reference | Approved |
| [technical-plan.md](technical-plan.md) | Stack, architecture, component structure, implementation phases | Approved |

---

## Implementation

The site is built in a separate independent repository:

- **Local path:** `../WEB-PROJECTS/cota/` (sibling directory, outside CREATIVE-WEB-LAB)
- **GitHub:** TBD
- **Deployment:** Vercel (TBD)

---

## Key decisions

- **Name:** COTA (cartographic elevation marker)
- **Origin:** Fictional finca at 1,850m — Macizo de Huila, Colombia
- **Lot code system:** `HLA-{YY}-{ALT}-{PROCESS}` → e.g. `HLA-24-1850-N`
- **Stack:** Next.js 15 (App Router) + Tailwind + GSAP + D3.js + static data
- **No CMS:** all content in TypeScript data files at build time
