---
name: motion-design
description: Specify and implement web motion with GSAP and ScrollTrigger - timelines, scroll-driven interactions, easing systems, performance and reduced-motion handling. Use when motion requirements exist or need to be written, reviewed or implemented after approval.
---

# Motion design

## When to activate
- Writing or reviewing motion requirements.
- Implementing approved motion (only after Gate C: spec + technical plan approved).

## Required inputs
Approved motion intent from creative direction; the project's chosen animation library (check its `decision-register.md` first - do not change it); trigger and state inventory.

## Procedure
1. Inventory motion: element, trigger, purpose, duration, easing, reduced-motion alternative.
2. Choose the mechanism by need: CSS transition for simple state changes; GSAP timeline for coordinated sequences; ScrollTrigger for scroll-linked or pinned behavior. Prefer the lightest option that meets the requirement.
3. Define timeline architecture: one master timeline per section, named labels, shared easing tokens.
4. Implement (post-approval) with lifecycle cleanup, e.g. `gsap.context()` in React, reverted on unmount. See `01-RESEARCH/technologies/3d-web/gsap-scrolltrigger.md`.
5. Verify: no layout thrash, refresh on resize/content change, reduced-motion path works.

## Technical standards
- Animate `transform` and `opacity` by default; justify others.
- Do not hijack native scroll without explicit approval.
- Reduced motion: remove or replace non-essential motion; keep content reachable.
- Register plugins once; import only what is used.
- Verify current GSAP API and licensing against official docs before relying on them (UNVERIFIED in research until checked).

## Quality checks
Frame-time evidence on a throttled profile; no orphaned triggers after route change; focus order unaffected; content readable with motion disabled.

## Expected outputs
Motion specification table; implementation in the project repository; performance notes.

## Limitations
Does not decide visual direction or 3D camera design. Scroll-linked 3D sync is coordinated with `3d-web-experience`.

## Related
Skills: `3d-web-experience`, `visual-qa`. Agent: `motion-engineer`.
