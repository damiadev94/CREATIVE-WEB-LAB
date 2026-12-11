INT-001 — Interactive Prism Lens Cursor



Category: Cursor Effect / Optical Distortion

Priority: High

Evidence: Circular cursor/lens motif observed in the supplied recording. Exact optical distortion characteristics remain partially unverified.



1\. Objective



Replace the conventional cursor with an interactive visual lens that adds depth and visual interest to the hero image.



2\. Visual concept



A circular element follows the pointer over the hero image.



The visual treatment may include:



Circular mask.



Magnification.



Optical distortion.



Chromatic aberration.



Fine border.



Smooth movement.



The degree of magnification and distortion must be validated against the original live interaction.



3\. Components



PrismCursor

├── PointerTracker

├── LensContainer

├── CircularMask

├── ImageLayer

├── OpticalEffect

└── LensBorder



4\. Trigger



Pointer movement over the hero region.



5\. Initial state



The cursor is hidden or replaced by the custom interaction.



6\. Active state



The circular lens follows the pointer.



The content beneath the lens is rendered with the selected optical treatment.



7\. Transition



Pointer position must be interpolated to prevent abrupt movement.



8\. Exit behavior



The lens disappears or becomes inactive when:



Pointer leaves the interactive region.



The device does not support a suitable pointer.



Reduced-motion or accessibility settings require an alternative.



9\. Proposed parameters



These are experimental starting values, not measurements of Nova's original implementation.



Parameter



Starting value



Diameter



140 px



Radius



70 px



Magnification



1.15–1.30



Border



1 px



RGB displacement



2–5 px



Tracking



Interpolated



Animation



Continuous



10\. Technical implementation



Preferred progressive approach:



CSS for cursor visibility and lens container.



Pointer Events API for tracking.



Canvas for image composition when required.



WebGL/GLSL for localized distortion and chromatic aberration when necessary.



Do not use Three.js unless a genuine 3D requirement exists.



11\. Responsive behavior



Desktop: full effect.



Tablet: simplified effect where pointer support permits.



Mobile: disable custom cursor.



Touch: preserve normal interaction.



12\. Performance



Avoid unnecessary React renders on every pointer movement.



Use requestAnimationFrame.



Update transforms rather than layout properties.



Limit shader rendering to the active region.



Pause rendering when the component is not visible.



13\. Acceptance criteria



Lens follows pointer movement.



No noticeable tracking jitter.



Lens remains correctly positioned at different viewport sizes.



Text and interactive controls remain usable.



Effect degrades gracefully when unsupported.

