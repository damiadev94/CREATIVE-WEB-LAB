\# NOVA PHARMACEUTICALS

\## Technical Design \& Experience Specification



\*\*Document ID:\*\* REF-WEB-NOVA-001  

\*\*Version:\*\* 1.0  

\*\*Status:\*\* Reference specification — Draft  

\*\*Reference URL:\*\* https://novapharm.com.au/  

\*\*Reference capture:\*\* Desktop screen recording, 1920 × 1080, approximately 23.8 seconds  

\*\*Primary purpose:\*\* Reverse engineering of visual design, information architecture, interaction patterns and motion design.



\---



\# 00. DOCUMENT PURPOSE



This document specifies the visual and interactive architecture of the Nova Pharmaceuticals website, based on direct inspection of the live website and the supplied screen recording.



It translates the observed experience into a structured technical reference suitable for:



\- Creative direction and visual design.

\- UX and experience architecture.

\- Interaction design.

\- Motion design.

\- Frontend development.

\- AI-assisted implementation using Spec-Driven Development.



This specification describes the reference experience. It does not authorize an exact reproduction of Nova's proprietary branding, content or assets.



\## 0.1 Evidence classification



Requirements and observations use the following classifications:



| Classification | Meaning |

|---|---|

| OBSERVED | Directly visible in the website or recording. |

| INFERRED | Behavior deduced from observed visual states. |

| PROPOSED | Recommended implementation or design decision. |

| UNVERIFIED | Requires additional inspection or technical evidence. |



The original website's internal source code, animation libraries and exact animation parameters have not been independently verified.



\## 0.2 Reference materials



1\. Live website: https://novapharm.com.au/

2\. Homepage: https://novapharm.com.au/

3\. About: https://novapharm.com.au/about

4\. Portfolio: https://novapharm.com.au/portfolio

5\. Supplied desktop recording: `21-53-05.mp4`



\---



\# 01. PROJECT OVERVIEW



\## 1.1 Website classification



\*\*Type:\*\* Corporate pharmaceutical website with product discovery and institutional information.



\*\*Industry:\*\* Pharmaceutical / Healthcare.



\*\*Primary business functions:\*\*

\- Corporate positioning.

\- Presentation of pharmaceutical capabilities.

\- Consumer healthcare product discovery.

\- Prescription medicine information.

\- Business development and partnership acquisition.

\- Patient and healthcare professional support.



\## 1.2 Experience objectives



The experience must communicate four central ideas:



1\. Scientific and pharmaceutical expertise.

2\. Manufacturing and operational capacity.

3\. Commercial reach and distribution.

4\. Accessibility of medicines.



The website combines corporate communication with functional information architecture.



It is not designed exclusively as a marketing landing page. It must support different audiences with different information needs.



\## 1.3 Main user groups



| Audience | Primary objective |

|---|---|

| Patients | Find medicine information and safety resources. |

| Healthcare professionals | Access prescription medicine information and catalogues. |

| Retailers | Understand product ranges and commercial capabilities. |

| Pharmaceutical companies | Evaluate partnerships and licensing opportunities. |

| Job candidates | Explore the company and career opportunities. |



\---



\# 02. INFORMATION ARCHITECTURE



\## 2.1 Primary navigation



The main navigation contains seven principal destinations:



1\. About

2\. Portfolio

3\. Patients

4\. Partners

5\. Career

6\. News

7\. Contact Us



The navigation also provides access to product discovery.



\## 2.2 Sitemap



```text

/

├── Home

│

├── About

│   ├── Company Overview

│   ├── Capabilities

│   ├── Company Timeline

│   ├── Leadership

│   ├── Company Values

│   └── FAQs

│

├── Portfolio

│   ├── Pharmacy

│   ├── Grocery

│   └── Prescription Medicines

│

├── Patients

│   ├── Medicine Information

│   └── Adverse Event Reporting

│

├── Partners

│   ├── Grocery

│   ├── Pharmacy

│   └── Industry

│

├── Career

│

├── News

│   ├── News Listing

│   └── News Articles

│

└── Contact

```



This represents the observed navigation hierarchy and principal content groups, not a complete inventory of every URL.



\## 2.3 Global navigation component



\*\*Component ID:\*\* CMP-NAV-001



\*\*Structure:\*\*

\- Brand logo, left.

\- Primary navigation, centered.

\- Contact CTA, right.

\- Menu expansion control.



\*\*Positioning:\*\* Persistent top navigation.



\*\*Visual treatment:\*\*

\- White or light navigation surface in the captured states.

\- Dark typography.

\- Blue CTA.

\- Compact horizontal layout.

\- High contrast against surrounding content.



\*\*Behavior:\*\*

\- Navigation remains accessible during scrolling.

\- Main menu items navigate to their respective destinations.

\- Expanded navigation presents numbered sections.

\- Menu can expose secondary destinations and product search.



\### Expanded navigation



\*\*Component ID:\*\* CMP-NAV-002



The expanded menu displays a numbered list:



```text

01 About

02 Portfolio

03 Patients

04 Partners

05 Career

06 News

07 Contact Us

```



It also includes:



\- Product search.

\- Company information.

\- Contact information.

\- Adverse event contact details.

\- Legal links.



\*\*Interaction requirements:\*\*

\- Open and close states.

\- Visible focus state.

\- Keyboard navigation.

\- Escape key closes the menu.

\- Background scrolling is controlled while the menu is modal.

\- Focus returns to the menu trigger after closing.



\---



\# 03. VISUAL ART DIRECTION



\## 3.1 Creative concept



\*\*Visual territory:\*\* Contemporary pharmaceutical science.



The visual identity combines three complementary languages:



\- Scientific and technical imagery.

\- Corporate and industrial communication.

\- Human-centered healthcare.



The result should feel technologically advanced without becoming excessively clinical.



\## 3.2 Composition principles



\### COM-001 — Editorial hero



A full-width photographic composition establishes the visual identity.



Characteristics:

\- Large-scale photographic image.

\- Subject positioned asymmetrically.

\- Oversized headline.

\- Strong contrast.

\- Minimal supporting copy.

\- Persistent navigation.

\- Primary CTA.



The hero uses the relationship between the person, the medicine and the surrounding negative space to create a distinctive composition.



\### COM-002 — Alternating section density



The page alternates between:



\- Full-width editorial sections.

\- Product-oriented layouts.

\- Data and statistics.

\- Technical information.

\- Corporate content.



Avoid repeating the same section composition throughout the page.



\### COM-003 — Negative space



Use generous spacing to separate content groups.



Negative space should support:

\- Visual hierarchy.

\- Product emphasis.

\- Readability.

\- Transitions between narrative sections.



\### COM-004 — Product-centered compositions



Products are treated as visual subjects rather than simple catalogue thumbnails.



The product can occupy the center of the composition while supporting information is distributed around it.



\### COM-005 — Large-scale brand imagery



The website uses large photographic and graphic elements to establish visual continuity.



Relevant image categories:

\- Human portraits.

\- Pharmaceutical products.

\- Laboratory environments.

\- Manufacturing.

\- Scientific processes.

\- Abstract blue liquid surfaces.



\## 3.3 Color system



The following values are proposed working tokens, not measured source-site color values.



| Token | Suggested value | Purpose |

|---|---|---|

| Primary blue | #0739C9 | Brand surfaces and emphasis |

| Deep blue | #082B86 | Dark backgrounds |

| Accent blue | #1768F5 | Interactive elements |

| White | #FFFFFF | Primary light surface |

| Light gray | #F4F5F7 | Secondary backgrounds |

| Dark text | #151923 | Main typography |

| Secondary text | #747B87 | Supporting information |



Colors must be validated against original screenshots before final implementation.



\## 3.4 Typography



\*\*Typography direction:\*\* Contemporary sans-serif.



Characteristics:

\- Large display headlines.

\- Clean geometric or neo-grotesque letterforms.

\- Lightweight display weights where appropriate.

\- Compact navigation typography.

\- Strong contrast between headings and body text.

\- Consistent alignment.



Proposed hierarchy:



| Token | Usage |

|---|---|

| Display XL | Hero and major statements |

| Display L | Main section headlines |

| Heading M | Section titles |

| Heading S | Card and component titles |

| Body L | Main editorial content |

| Body M | Standard text |

| Caption | Labels, metadata and technical details |



Responsive typography must use fluid scaling where appropriate.



Example implementation:



```css

.hero-title {

&#x20; font-size: clamp(3.5rem, 8vw, 8.5rem);

&#x20; line-height: 0.92;

&#x20; letter-spacing: -0.055em;

}

```



\## 3.5 Image direction



Photography should prioritize:

\- High-resolution imagery.

\- Controlled lighting.

\- Strong subject definition.

\- Natural human expressions.

\- Close-up product presentation.

\- Scientific environments.

\- Clean backgrounds where product emphasis is required.



Avoid generic stock photography when a more intentional visual composition can be produced.



\---



\# 04. HOMEPAGE STRUCTURE



\## 4.1 Section sequence



The homepage follows this content architecture:



| Order | Section | Component |

|---|---|---|

| 01 | Hero | Editorial Hero |

| 02 | Company Statement | Circular Brand Statement |

| 03 | Consumer Healthcare | Product Carousel |

| 04 | Company Metrics | Statistics Section |

| 05 | Prescription Medicines | Technical Product List |

| 06 | Manufacturing Capabilities | Product/Category Showcase |

| 07 | Retail Partners | Partner Logo Grid |

| 08 | Patient \& Professional Support | Audience Information Panels |

| 09 | Latest News | News Cards |

| 10 | FAQs | Accordion |

| 11 | Contact CTA | Editorial CTA |

| 12 | Footer | Corporate Footer |



\## 4.2 Section requirements



\### SEC-001 — Hero



\*\*Purpose:\*\* Communicate the brand proposition immediately.



\*\*Observed content:\*\*

\- Main headline: "Bringing Medicine Closer".

\- Human subject holding a pharmaceutical capsule.

\- Main navigation.

\- Contact CTA.

\- About CTA.



\*\*Composition:\*\*

\- Full viewport-width image.

\- Large headline positioned toward the lower-left.

\- Subject occupies a significant portion of the visual field.

\- Navigation overlays or sits above the hero composition.



\*\*Functional requirements:\*\*

\- Responsive image handling.

\- Text remains legible over the image.

\- CTA navigation works.

\- Cursor interaction is supported on compatible desktop devices.



\### SEC-002 — Circular Brand Statement



\*\*Purpose:\*\* Explain the relationship between Nova's main capabilities.



\*\*Content:\*\*

\- Research \& Development.

\- Manufacturing.

\- Commercialisation.

\- Central brand statement.



\*\*Composition:\*\*

\- Deep blue full-screen or large visual surface.

\- Central text.

\- Circular geometric motif.

\- Three distributed capability labels.



\*\*Interaction:\*\*

\- Progressive drawing of the circular graphic.

\- Staggered appearance of text and labels.

\- Coordinated transition into the next content section.



\### SEC-003 — Consumer Healthcare



\*\*Purpose:\*\* Present consumer product categories and individual products.



\*\*Content:\*\*

\- Product name.

\- Product image.

\- Description.

\- Active ingredient.

\- Strength.

\- Category.

\- Navigation indicator.



\*\*Composition:\*\*

\- Editorial heading.

\- Product cards or carousel.

\- Large product photography.

\- Clear category hierarchy.



\*\*Functional requirements:\*\*

\- Next and previous navigation.

\- Product selection.

\- Responsive card behavior.

\- Accessible controls.



\### SEC-004 — Company Metrics



\*\*Purpose:\*\* Demonstrate operational reach and production capacity.



\*\*Observed metrics include:\*\*

\- Pharmacies ranged.

\- Hospitals supplied.

\- Active grocery SKUs.

\- Tablets produced annually.

\- Capsules produced annually.

\- Softgels produced annually.



\*\*Composition:\*\*

\- Scientific or laboratory image.

\- Large numerical values.

\- Compact descriptive labels.

\- Strong typographic hierarchy.



Metrics must be sourced from approved company data. Do not invent or automatically animate values without a clear design requirement.



\### SEC-005 — Prescription Medicines



\*\*Purpose:\*\* Provide technical product information to healthcare professionals and other relevant audiences.



\*\*Observed information structure:\*\*



```text

Product

Active ingredient

Strength

Form

Pack size

Reference brand

Product Information

Consumer Medicine Information

```



\*\*Interaction:\*\*

\- Expandable product rows.

\- Product details.

\- PDF document links.

\- Full catalogue access.



The information must remain accessible without requiring complex interactions.



\### SEC-006 — Manufacturing Showcase



\*\*Purpose:\*\* Present pharmaceutical production capabilities and product formats.



\*\*Observed categories:\*\*

\- Tablets.

\- Hard Capsules.

\- Soft Gel Capsules.

\- Creams and Ointment.

\- Liquids.



\*\*Composition:\*\*

\- Central product presentation.

\- Circular radial graphic.

\- Category selector on the left.

\- Supporting product information on the right.



Detailed behavior is specified in INT-004 and INT-006.



\### SEC-007 — Retail Partners



\*\*Purpose:\*\* Establish commercial credibility.



\*\*Composition:\*\*

\- Corporate statement.

\- Partner logos.

\- Repeated grid or horizontal logo arrangement.



Logos must preserve their original aspect ratios and brand proportions.



\### SEC-008 — Audience Information



\*\*Purpose:\*\* Separate information according to user needs.



Two main content groups:

\- Patients.

\- Healthcare Professionals.



Each group presents relevant links and contact information.



\### SEC-009 — Latest News



\*\*Purpose:\*\* Display recent company announcements and industry-related information.



\*\*Card structure:\*\*

\- Category.

\- Date.

\- Headline.

\- Image when available.

\- Link to article.



\### SEC-010 — FAQs



\*\*Purpose:\*\* Answer frequent questions and reduce information-search friction.



\*\*Interaction:\*\* Accordion.



\*\*Organization:\*\* Categorized questions.



\### SEC-011 — Final CTA



\*\*Purpose:\*\* Convert interest into business enquiries.



\*\*Composition:\*\*

\- Large headline.

\- Supporting text.

\- Relevant image or visual background.

\- Primary contact CTA.



\### SEC-012 — Footer



\*\*Content groups:\*\*

\- Logo.

\- Company description.

\- Main navigation.

\- Legal links.

\- Contact details.

\- Social links.

\- Location.

\- Copyright.

\- Cookie preferences.



\---



\# 05. INTERACTION SPECIFICATIONS



\## INT-001 — Interactive Prism Lens Cursor



\*\*Category:\*\* Cursor Effect / Optical Distortion  

\*\*Priority:\*\* High  

\*\*Evidence:\*\* Circular cursor/lens motif observed in the supplied recording. Exact optical distortion characteristics remain partially unverified.



\### 1. Objective



Replace the conventional cursor with an interactive visual lens that adds depth and visual interest to the hero image.



\### 2. Visual concept



A circular element follows the pointer over the hero image.



The visual treatment may include:

\- Circular mask.

\- Magnification.

\- Optical distortion.

\- Chromatic aberration.

\- Fine border.

\- Smooth movement.



The degree of magnification and distortion must be validated against the original live interaction.



\### 3. Components



```text

PrismCursor

├── PointerTracker

├── LensContainer

├── CircularMask

├── ImageLayer

├── OpticalEffect

└── LensBorder

```



\### 4. Trigger



Pointer movement over the hero region.



\### 5. Initial state



The cursor is hidden or replaced by the custom interaction.



\### 6. Active state



The circular lens follows the pointer.



The content beneath the lens is rendered with the selected optical treatment.



\### 7. Transition



Pointer position must be interpolated to prevent abrupt movement.



\### 8. Exit behavior



The lens disappears or becomes inactive when:

\- Pointer leaves the interactive region.

\- The device does not support a suitable pointer.

\- Reduced-motion or accessibility settings require an alternative.



\### 9. Proposed parameters



These are experimental starting values, not measurements of Nova's original implementation.



| Parameter | Starting value |

|---|---:|

| Diameter | 140 px |

| Radius | 70 px |

| Magnification | 1.15–1.30 |

| Border | 1 px |

| RGB displacement | 2–5 px |

| Tracking | Interpolated |

| Animation | Continuous |



\### 10. Technical implementation



Preferred progressive approach:



1\. CSS for cursor visibility and lens container.

2\. Pointer Events API for tracking.

3\. Canvas for image composition when required.

4\. WebGL/GLSL for localized distortion and chromatic aberration when necessary.



Do not use Three.js unless a genuine 3D requirement exists.



\### 11. Responsive behavior



\- Desktop: full effect.

\- Tablet: simplified effect where pointer support permits.

\- Mobile: disable custom cursor.

\- Touch: preserve normal interaction.



\### 12. Performance



\- Avoid unnecessary React renders on every pointer movement.

\- Use requestAnimationFrame.

\- Update transforms rather than layout properties.

\- Limit shader rendering to the active region.

\- Pause rendering when the component is not visible.



\### 13. Acceptance criteria



\- Lens follows pointer movement.

\- No noticeable tracking jitter.

\- Lens remains correctly positioned at different viewport sizes.

\- Text and interactive controls remain usable.

\- Effect degrades gracefully when unsupported.



\---



\## INT-002 — Organic Wave Transition



\*\*Category:\*\* Section Transition / SVG Motion  

\*\*Priority:\*\* High  

\*\*Evidence:\*\* Organic curved boundary observed during transition between blue brand section and light content.



\### 1. Objective



Create a transition that visually connects two large sections through an expanding organic surface.



\### 2. Visual concept



A blue surface expands vertically and covers the previous composition.



Its upper boundary is curved and irregular rather than a straight horizontal edge.



\### 3. Components



```text

WaveTransition

├── PreviousSection

├── WaveSurface

├── SVGPath

├── MotionController

└── NextSection

```



\### 4. Trigger



Scroll progression or section transition.



The exact original trigger mechanism remains unverified.



\### 5. Initial state



The next section's surface is outside or below the visible composition.



\### 6. Active state



The organic boundary moves upward and expands across the viewport.



\### 7. Final state



The new section occupies the visible composition.



\### 8. Technical implementation



Recommended:

\- SVG path.

\- GSAP timeline.

\- ScrollTrigger when the effect is scroll-driven.

\- CSS clipping for simpler variations.



\### 9. Proposed motion parameters



| Parameter | Recommendation |

|---|---|

| Duration | 1.0–1.6 s |

| Easing | Custom cubic-bezier |

| Movement | Vertical expansion |

| Geometry | Variable SVG path |

| Overlap | Continuous |

| Scroll behavior | Controlled progression |



Values are proposed starting points.



\### 10. Responsive behavior



The SVG must scale with the viewport.



Its geometry should preserve a coherent silhouette at different aspect ratios.



\### 11. Accessibility



Provide a reduced-motion alternative that transitions directly between section states without animated expansion.



\### 12. Acceptance criteria



\- No visible gaps between sections.

\- No abrupt geometry jumps.

\- Wave remains inside the viewport.

\- Transition does not create horizontal overflow.

\- Content remains accessible throughout the transition.



\---



\## INT-003 — Circular Brand Statement



\*\*Category:\*\* SVG Animation / Narrative Motion  

\*\*Priority:\*\* High  

\*\*Evidence:\*\* Circular composition and progressive content appearance observed in recording.



\### 1. Objective



Represent the company's connected capabilities through a central statement and radial visual structure.



\### 2. Visual concept



A circular geometric structure surrounds or frames the central message.



Three capability labels are distributed around the circumference.



\### 3. Components



```text

CircularStatement

├── CentralMessage

├── CirclePath

├── CapabilityNode

│   ├── Research

│   ├── Manufacturing

│   └── Commercialisation

└── MotionTimeline

```



\### 4. Trigger



Section entrance or scroll progression.



\### 5. Animation sequence



1\. Enter the blue visual surface.

2\. Draw the circular path.

3\. Reveal the central statement.

4\. Introduce capability nodes.

5\. Reveal the corresponding labels.

6\. Maintain the completed composition.



\### 6. Technical implementation



\- SVG for the circle and graphic elements.

\- `stroke-dasharray` and `stroke-dashoffset` for drawing.

\- GSAP timeline for synchronization.

\- CSS or Motion for simple text transitions.



\### 7. Proposed timing



| Element | Duration |

|---|---:|

| Circle drawing | 1.2 s |

| Central statement | 0.7 s |

| Capability nodes | 0.4 s each |

| Label reveal | 0.5 s |

| Stagger | 0.15–0.25 s |



These values are implementation recommendations.



\### 8. Acceptance criteria



\- Circle geometry remains consistent.

\- Labels are correctly positioned.

\- Text never overlaps the circle.

\- Animation works on desktop and mobile.

\- Reduced-motion mode presents the completed composition.



\---



\## INT-004 — Product Orbital Showcase



\*\*Category:\*\* Product Presentation / Motion Design  

\*\*Priority:\*\* High  

\*\*Evidence:\*\* Central product, radial indicators and category information observed in recording.



\### 1. Objective



Present pharmaceutical product formats using a visually distinctive central composition.



\### 2. Visual concept



A product floats in the center of a circular graphic.



Supporting categories and information are distributed around the object.



\### 3. Components



```text

ProductOrbitalShowcase

├── CategoryNavigation

├── ProductStage

│   ├── ProductRenderer

│   ├── Shadow

│   └── FloatingAnimation

├── RadialGraphic

├── ProductInformation

└── NavigationControls

```



\### 4. Layout



Desktop:



```text

┌──────────────────────────────────────────────┐

│                                              │

│   CATEGORIES       PRODUCT       INFORMATION│

│                                              │

│   001 Tablets         ◉          Description │

│   002 Capsules                   Details     │

│   003 Softgels                   Format      │

│   004 Creams                                 │

│   005 Liquids                                │

│                                              │

└──────────────────────────────────────────────┘

```



\### 5. Trigger



Selection of a product category.



\### 6. Active state



\- Selected category is highlighted.

\- Product presentation changes.

\- Supporting information updates.

\- The radial composition remains visually consistent.



\### 7. Product animation



Possible behavior:

\- Subtle floating.

\- Gentle rotation.

\- Scale transition.

\- Opacity transition between products.



Do not assume the original uses an actual 3D model.



\### 8. Technical implementation



Preferred options:



\*\*Option A — Optimized image assets\*\*

\- Transparent product renders.

\- CSS transforms.

\- GSAP transitions.



\*\*Option B — Actual 3D models\*\*

\- Three.js or React Three Fiber.

\- GLTF/GLB assets.

\- Controlled lighting and camera.

\- Limited animation.



Recommendation: start with high-quality rendered images. Introduce real-time 3D only if the product needs dynamic interaction.



\### 9. Acceptance criteria



\- Category selection updates the correct product.

\- Active category is clearly identifiable.

\- Product transitions do not cause layout shifts.

\- Product remains centered.

\- Information stays synchronized with the selected product.



\---



\## INT-005 — Persistent Navigation



\*\*Category:\*\* Navigation / UI Motion  

\*\*Priority:\*\* Medium



\### Requirements



\- Fixed or sticky positioning according to final layout.

\- Consistent height and alignment.

\- Visible active and hover states.

\- High contrast against different section backgrounds.

\- Responsive menu adaptation.

\- Keyboard accessibility.



\### Proposed transitions



Menu opening:

\- Controlled expansion.

\- Background or overlay transition.

\- Staggered menu-item appearance.



Menu closing:

\- Reverse sequence.

\- Focus restoration.

\- Scroll behavior restoration.



Recommended technology: CSS transitions and GSAP or Motion for coordinated menu sequences.



\---



\## INT-006 — Interactive Category Selector



\*\*Category:\*\* Product Discovery / Component Interaction  

\*\*Priority:\*\* High



\### Requirements



\- Categories presented as a selectable list.

\- Clear selected state.

\- Product content updates when selection changes.

\- Associated product information updates simultaneously.

\- Keyboard navigation supported.

\- Mobile layout changes to a compact selector if necessary.



\### State model



```ts

type ProductCategory =

&#x20; | "tablets"

&#x20; | "hard-capsules"

&#x20; | "soft-gel-capsules"

&#x20; | "creams"

&#x20; | "liquids";



interface ProductCategoryState {

&#x20; selectedCategory: ProductCategory;

&#x20; selectedProductId: string;

}

```



The state must have a single source of truth.



\---



\## INT-007 — Product Carousel



\*\*Category:\*\* Carousel / Product Navigation



\### Requirements



\- Next and previous controls.

\- Current index indicator.

\- Total item count.

\- Responsive item sizing.

\- Keyboard support.

\- Touch gestures on mobile.

\- Reduced-motion alternative.



Product changes must not cause unexpected content shifts.



\---



\## INT-008 — Accordion



\*\*Category:\*\* Progressive Disclosure



\### Requirements



\- Expandable content panels.

\- Clear open and closed states.

\- Accessible button semantics.

\- `aria-expanded` and `aria-controls`.

\- Keyboard support.

\- Optional single-open behavior where appropriate.



Content must remain available to search engines and assistive technologies.



\---



\# 06. MOTION DESIGN SYSTEM



\## 6.1 Motion principles



The motion language should combine:



1\. Organic transitions.

2\. Controlled geometric animation.

3\. Subtle product movement.

4\. Editorial text reveals.

5\. Functional interaction feedback.



Avoid applying the same animation to every section.



\## 6.2 Motion categories



| Category | Typical behavior |

|---|---|

| Entrance | Opacity and controlled translation |

| Section transition | Organic expansion and masking |

| Geometric | SVG drawing |

| Product | Float, rotation and scale |

| Navigation | Controlled opening and closing |

| Micro-interaction | Hover and active feedback |

| Scroll | Progressive content reveal |



\## 6.3 Proposed motion tokens



These are starting values for implementation and must be adjusted through visual validation.



```css

:root {

&#x20; --motion-fast: 180ms;

&#x20; --motion-normal: 450ms;

&#x20; --motion-slow: 900ms;

&#x20; --motion-editorial: 1200ms;



&#x20; --ease-standard:

&#x20;   cubic-bezier(0.22, 1, 0.36, 1);



&#x20; --ease-organic:

&#x20;   cubic-bezier(0.76, 0, 0.24, 1);

}

```



\## 6.4 Scroll architecture



Scroll-triggered animations should use explicit activation boundaries.



Requirements:

\- No uncontrolled animation accumulation.

\- No unnecessary pinning.

\- No unexpected scroll locking.

\- No horizontal overflow.

\- No content becoming inaccessible when JavaScript fails.



If Lenis or another smooth-scroll library is introduced, it must be tested with ScrollTrigger and native browser behavior.



Native scrolling is the default unless the creative direction justifies otherwise.



\---



\# 07. TECHNICAL ARCHITECTURE



\## 7.1 Recommended stack



This is a proposed implementation architecture, not a claim about Nova's original technology.



| Layer | Technology |

|---|---|

| Framework | Next.js |

| UI | React |

| Language | TypeScript |

| Styling | CSS Modules or Tailwind CSS |

| Complex animation | GSAP |

| Component motion | Motion for React |

| Vector graphics | SVG |

| 2D effects | Canvas |

| 3D rendering | Three.js / React Three Fiber |

| CMS | Optional headless CMS |

| Deployment | Vercel |



\## 7.2 Technology selection rules



\- Use CSS for standard transitions and layout.

\- Use SVG for geometric graphics and masks.

\- Use GSAP for coordinated timelines and scroll-driven sequences.

\- Use Motion for component state transitions.

\- Use Canvas for custom 2D rendering.

\- Use WebGL only for effects that require GPU rendering.

\- Use Three.js only when actual 3D scenes or models are needed.



Do not introduce overlapping animation libraries without a defined responsibility for each.



\## 7.3 Component architecture



```text

src/

├── app/

│   ├── page.tsx

│   ├── about/

│   ├── portfolio/

│   ├── patients/

│   ├── partners/

│   ├── career/

│   ├── news/

│   └── contact/

│

├── components/

│   ├── navigation/

│   ├── hero/

│   ├── cursor/

│   ├── transitions/

│   ├── product-showcase/

│   ├── product-carousel/

│   ├── statistics/

│   ├── timeline/

│   ├── accordion/

│   ├── news/

│   ├── cta/

│   └── footer/

│

├── animations/

│   ├── cursor/

│   ├── transitions/

│   ├── scroll/

│   ├── product/

│   └── navigation/

│

├── hooks/

│   ├── use-pointer-position.ts

│   ├── use-reduced-motion.ts

│   └── use-breakpoint.ts

│

├── data/

│   ├── products.ts

│   ├── navigation.ts

│   └── company.ts

│

├── styles/

│   ├── tokens.css

│   ├── global.css

│   └── typography.css

│

└── types/

&#x20;   └── index.ts

```



\## 7.4 Component separation



Visual components and animation logic should be separated where possible.



For example:



```text

PrismCursor/

├── PrismCursor.tsx

├── PrismCursor.module.css

├── usePointerTracking.ts

└── prismShader.ts

```



This makes interactions reusable, testable and easier to maintain.



\## 7.5 Data architecture



Product information should not be hardcoded inside visual components.



Suggested entity:



```ts

interface Product {

&#x20; id: string;

&#x20; name: string;

&#x20; category: string;

&#x20; description: string;

&#x20; activeIngredients: string\[];

&#x20; strength?: string;

&#x20; dosageForm?: string;

&#x20; image: string;

&#x20; documents?: {

&#x20;   productInformation?: string;

&#x20;   consumerInformation?: string;

&#x20; };

}

```



The presentation layer must be independent from the product dataset.



\---



\# 08. RESPONSIVE DESIGN



\## 8.1 Breakpoints



Suggested breakpoints:



| Device | Width |

|---|---:|

| Mobile | 0–767 px |

| Tablet | 768–1023 px |

| Desktop | 1024–1439 px |

| Large desktop | 1440 px and above |



These are proposed implementation breakpoints.



\## 8.2 Hero



Desktop:

\- Full-width photographic composition.

\- Large headline.

\- Persistent navigation.

\- Custom cursor interaction.



Tablet:

\- Adjusted image crop.

\- Reduced typography.

\- Simplified navigation.



Mobile:

\- Stacked or vertically optimized layout.

\- No custom cursor.

\- Touch-friendly CTA.

\- Carefully controlled image focal point.



\## 8.3 Product showcase



Desktop:

\- Three-column arrangement.



Tablet:

\- Reduced spacing.

\- Product and categories may share a more compact layout.



Mobile:

\- Vertical composition.

\- Category selector above product.

\- Product information below.

\- Touch-accessible controls.



\## 8.4 Circular graphics



The radial graphic must adapt to smaller viewports.



If text becomes difficult to read, use a simplified stacked presentation rather than shrinking all elements indiscriminately.



\## 8.5 Motion on mobile



Reduce or disable:

\- Custom cursor effects.

\- Heavy continuous shaders.

\- Large parallax effects.

\- Expensive scroll-driven sequences.



Maintain essential interaction functionality.



\---



\# 09. ACCESSIBILITY



\## 9.1 General requirements



\- Semantic HTML.

\- Keyboard navigation.

\- Visible focus states.

\- Sufficient color contrast.

\- Accessible form labels.

\- Descriptive link names.

\- Meaningful image alternative text.



\## 9.2 Reduced motion



Respect:



```css

@media (prefers-reduced-motion: reduce) {

&#x20; \*,

&#x20; \*::before,

&#x20; \*::after {

&#x20;   scroll-behavior: auto !important;

&#x20;   animation-duration: 0.01ms !important;

&#x20;   transition-duration: 0.01ms !important;

&#x20; }

}

```



Complex JavaScript animations must also check the reduced-motion preference. CSS alone is insufficient.



\## 9.3 Cursor interaction



The custom cursor must never replace essential controls or prevent keyboard access.



Interactive elements must remain discoverable without pointer movement.



\## 9.4 Content accessibility



Product information and medicine documentation must remain accessible independently of animation and visual presentation.



\---



\# 10. PERFORMANCE REQUIREMENTS



\## 10.1 Image optimization



\- Use modern image formats.

\- Provide responsive image sizes.

\- Use appropriate `sizes` and `srcset`.

\- Lazy-load below-the-fold imagery.

\- Prioritize the main hero image.

\- Avoid loading oversized source images unnecessarily.



\## 10.2 Animation optimization



\- Prefer transform and opacity.

\- Avoid continuous layout recalculation.

\- Use requestAnimationFrame for pointer-driven rendering.

\- Limit canvas dimensions according to device pixel ratio.

\- Pause offscreen animations.

\- Clean up GSAP timelines and event listeners.



\## 10.3 WebGL



When used:

\- Limit shader complexity.

\- Handle WebGL context loss.

\- Provide a static fallback.

\- Respect reduced motion.

\- Avoid running multiple unnecessary render loops.



\## 10.4 Loading strategy



Heavy interaction modules should be loaded only when necessary.



Examples:

\- Lazy-load 3D product scenes.

\- Dynamically import shader implementations.

\- Defer non-critical animations.

\- Keep primary content available before animation initialization.



\## 10.5 Quality targets



Proposed targets:



| Metric | Target |

|---|---|

| LCP | ≤ 2.5 s |

| INP | ≤ 200 ms |

| CLS | ≤ 0.1 |

| Main navigation | Immediately usable |

| Product content | Available without animation |

| Motion fallback | Functional |



These are project quality targets, not measured values from the original site.



\---



\# 11. SEO AND CONTENT STRUCTURE



\## Requirements



\- Semantic heading hierarchy.

\- Descriptive page titles.

\- Unique meta descriptions.

\- Canonical URLs.

\- Open Graph metadata.

\- Structured data where appropriate.

\- Crawlable internal links.

\- Accessible product information.

\- Optimized images and alt text.



Content should not exist exclusively inside animation-driven visual elements.



For product-related content, preserve the relationship between:

\- Product name.

\- Active ingredient.

\- Strength.

\- Dosage form.

\- Relevant documentation.



\---



\# 12. FUNCTIONAL REQUIREMENTS



| ID | Requirement | Priority |

|---|---|---|

| FR-001 | Global navigation | High |

| FR-002 | Expanded menu | High |

| FR-003 | Product search | High |

| FR-004 | Product category selection | High |

| FR-005 | Product carousel | High |

| FR-006 | Prescription product details | High |

| FR-007 | PDF document access | High |

| FR-008 | Partner navigation | Medium |

| FR-009 | News listing | Medium |

| FR-010 | FAQ accordion | Medium |

| FR-011 | Contact navigation | High |

| FR-012 | Responsive layout | High |

| FR-013 | Reduced-motion support | High |

| FR-014 | Cookie preferences | Medium |



\---



\# 13. NON-FUNCTIONAL REQUIREMENTS



| ID | Requirement | Priority |

|---|---|---|

| NFR-001 | Responsive across supported devices | Critical |

| NFR-002 | Accessible navigation | Critical |

| NFR-003 | Performance optimization | Critical |

| NFR-004 | Graceful animation fallback | High |

| NFR-005 | Maintainable component architecture | High |

| NFR-006 | Browser compatibility | High |

| NFR-007 | Semantic HTML | High |

| NFR-008 | Search engine accessibility | High |

| NFR-009 | No unnecessary animation dependencies | Medium |

| NFR-010 | No horizontal overflow | Critical |



\---



\# 14. IMPLEMENTATION PHASES



\## Phase 1 — Foundation



\- Project initialization.

\- Global styles.

\- Design tokens.

\- Typography.

\- Navigation.

\- Responsive framework.



\*\*Deliverable:\*\* Functional structural foundation.



\## Phase 2 — Visual composition



\- Hero.

\- Main brand statement.

\- Product showcase.

\- Statistics.

\- Corporate content.

\- Footer.



\*\*Deliverable:\*\* Complete static visual experience.



\## Phase 3 — Interaction development



\- Custom cursor.

\- Wave transition.

\- Circular graphic animation.

\- Product category selector.

\- Product carousel.

\- Accordion.

\- Navigation transitions.



\*\*Deliverable:\*\* Functional interactive experience.



\## Phase 4 — Advanced visual effects



\- Optical distortion.

\- Product 3D if required.

\- Advanced image treatments.

\- Scroll choreography.

\- Section transitions.



\*\*Deliverable:\*\* Refined creative experience.



\## Phase 5 — Quality assurance



\- Responsive audit.

\- Accessibility audit.

\- Performance audit.

\- Cross-browser testing.

\- Motion testing.

\- Visual comparison.



\*\*Deliverable:\*\* Validated implementation.



\---



\# 15. ACCEPTANCE CRITERIA



\## AC-001 — Visual fidelity



\- Main composition preserves the intended visual hierarchy.

\- Typography follows the approved hierarchy.

\- Image proportions and focal points are correct.

\- Color usage remains consistent.

\- Section transitions preserve visual continuity.



\## AC-002 — Navigation



\- Main navigation works across all supported routes.

\- Expanded navigation opens and closes correctly.

\- Keyboard navigation is supported.

\- Focus behavior is correct.



\## AC-003 — Cursor interaction



\- Custom cursor tracks the pointer.

\- Effect remains within the intended area.

\- No interaction is blocked.

\- Mobile fallback works.



\## AC-004 — Organic transition



\- Transition covers the intended area.

\- No visual gaps appear.

\- Animation is responsive.

\- Reduced-motion alternative works.



\## AC-005 — Circular statement



\- Geometric elements render correctly.

\- Labels remain readable.

\- Animation sequence is coordinated.

\- No layout instability occurs.



\## AC-006 — Product showcase



\- Correct product appears for each category.

\- Product information stays synchronized.

\- Selection state is visible.

\- Navigation works on touch devices.



\## AC-007 — Performance



\- No significant animation-induced input latency.

\- No unnecessary layout shifts.

\- Images are optimized.

\- Offscreen effects do not consume unnecessary resources.



\## AC-008 — Accessibility



\- Main navigation is keyboard accessible.

\- Interactive components expose their states.

\- Reduced-motion preferences are respected.

\- Essential content is accessible without animation.



\---



\# 16. OPEN QUESTIONS AND UNVERIFIED DETAILS



The following points require further inspection before attempting high-fidelity replication.



| ID | Question | Required evidence |

|---|---|---|

| UQ-001 | Does the cursor use actual image magnification or only a circular visual treatment? | Close-up recording and pointer tests |

| UQ-002 | What is the precise distortion model? | Detailed visual comparison |

| UQ-003 | Is the wave transition driven by scroll or timeline? | Controlled scroll recording |

| UQ-004 | Are product objects real-time 3D models or pre-rendered assets? | Network and asset inspection |

| UQ-005 | What are the exact animation durations and easing curves? | Frame-by-frame analysis |

| UQ-006 | How does the experience change on mobile? | Mobile screen recording |

| UQ-007 | What are the exact original font families and color values? | Asset and stylesheet inspection |

| UQ-008 | Which animation library controls each interaction? | Source-code inspection |



Do not silently resolve these uncertainties through assumptions.



\---



\# 17. FINAL DESIGN PRINCIPLES



The following principles summarize the most reusable aspects of the reference.



1\. \*\*Editorial photography:\*\* use imagery as a primary component of the visual identity.

2\. \*\*Alternating composition:\*\* combine expressive visual sections with functional information modules.

3\. \*\*Motion with narrative purpose:\*\* use transitions to connect ideas, not merely decorate the page.

4\. \*\*Geometric storytelling:\*\* represent relationships between concepts through animated graphic systems.

5\. \*\*Product-centered presentation:\*\* transform product discovery into an intentional visual experience.

6\. \*\*Persistent navigation:\*\* maintain functional consistency throughout the experience.

7\. \*\*Progressive information disclosure:\*\* organize dense information through structured components.

8\. \*\*Technical restraint:\*\* choose the simplest technology that achieves the intended result.

9\. \*\*Performance-aware creativity:\*\* visual sophistication must not compromise usability.

10\. \*\*Original adaptation:\*\* preserve design principles without copying proprietary assets or branding.



\---



\# 18. DOCUMENT STATUS



\*\*Current status:\*\* Reference analysis completed; technical hypotheses documented.



\*\*Ready for:\*\*

\- Creative direction exploration.

\- Interaction prototyping.

\- Component architecture planning.

\- Technical feasibility assessment.

\- Adaptation into an original web project.



\*\*Not yet ready for:\*\*

\- Exact pixel-level replication.

\- Claiming original animation parameters.

\- Claiming the original site's internal implementation.

\- Production implementation without project-specific approval.



\*\*Final recommendation:\*\* Treat Nova as a collection of reusable visual and interaction patterns rather than a single website template. Its strongest references are the editorial hero, optical cursor treatment, organic transition, circular brand statement and radial product presentation.



The next development step should be to prototype the high-priority interactions independently, validate their visual behavior and only then integrate them into a complete experience.

