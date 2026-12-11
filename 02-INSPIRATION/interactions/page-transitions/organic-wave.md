INT-002 — Organic Wave Transition



Category: Section Transition / SVG Motion

Priority: High

Evidence: Organic curved boundary observed during transition between blue brand section and light content.



1\. Objective



Create a transition that visually connects two large sections through an expanding organic surface.



2\. Visual concept



A blue surface expands vertically and covers the previous composition.



Its upper boundary is curved and irregular rather than a straight horizontal edge.



3\. Components



WaveTransition

├── PreviousSection

├── WaveSurface

├── SVGPath

├── MotionController

└── NextSection



4\. Trigger



Scroll progression or section transition.



The exact original trigger mechanism remains unverified.



5\. Initial state



The next section's surface is outside or below the visible composition.



6\. Active state



The organic boundary moves upward and expands across the viewport.



7\. Final state



The new section occupies the visible composition.



8\. Technical implementation



Recommended:



SVG path.



GSAP timeline.



ScrollTrigger when the effect is scroll-driven.



CSS clipping for simpler variations.



9\. Proposed motion parameters



Parameter



Recommendation



Duration



1.0–1.6 s



Easing



Custom cubic-bezier



Movement



Vertical expansion



Geometry



Variable SVG path



Overlap



Continuous



Scroll behavior



Controlled progression



Values are proposed starting points.



10\. Responsive behavior



The SVG must scale with the viewport.



Its geometry should preserve a coherent silhouette at different aspect ratios.



11\. Accessibility



Provide a reduced-motion alternative that transitions directly between section states without animated expansion.



12\. Acceptance criteria



No visible gaps between sections.



No abrupt geometry jumps.



Wave remains inside the viewport.



Transition does not create horizontal overflow.



Content remains accessible throughout the transition.





