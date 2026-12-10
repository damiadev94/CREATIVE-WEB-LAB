# Delivery Checklist

Use this checklist at Gate D before closing any project. Every item must be explicitly checked. Do not mark the project delivered until all blocking items are resolved or accepted deviations are documented.

- **Project ID:** P-XXX
- **Project name:**
- **Review date:** YYYY-MM-DD
- **Reviewed by:**

---

## 1. Deployment verification

- [ ] Production build completes without errors or warnings.
- [ ] Production URL is live and accessible.
- [ ] All environment variables are set in the production environment.
- [ ] No development or debug configuration is active in production.
- [ ] SSL certificate is valid.
- [ ] 404 and error pages are handled correctly.

## 2. Functional QA

- [ ] All pages and routes load without errors.
- [ ] All links are valid — no broken internal or external links.
- [ ] All forms submit correctly and show appropriate feedback states.
- [ ] All interactive elements function as specified.
- [ ] All acceptance criteria from `spec.md` are met, or deviations are recorded below.

## 3. Responsive QA

- [ ] Mobile layout reviewed (≤767px).
- [ ] Tablet layout reviewed (768px–1199px).
- [ ] Desktop layout reviewed (≥1200px).
- [ ] Touch targets are usable on mobile.
- [ ] No horizontal scroll on any breakpoint.

## 4. Accessibility

- [ ] All images have appropriate alt text (or empty alt for decorative images).
- [ ] Color contrast meets WCAG 2.1 AA minimums.
- [ ] Keyboard navigation is functional for all interactive elements.
- [ ] Focus indicators are visible.
- [ ] Heading hierarchy is correct (one H1, logical H2–H6 order).
- [ ] Reduced-motion behavior is implemented where specified in the spec.

## 5. Performance

- [ ] LCP is within target (spec target: [X]s).
- [ ] CLS is within target (spec target: [X]).
- [ ] INP is within target (spec target: [X]ms).
- [ ] Images are optimized and in appropriate formats.
- [ ] No unnecessary third-party scripts are loading.

## 6. SEO

- [ ] `<title>` and `<meta name="description">` are set for all pages.
- [ ] Open Graph tags are set.
- [ ] `robots.txt` is configured correctly.
- [ ] Sitemap exists if required by the spec.
- [ ] Canonical URLs are correct.
- [ ] No `noindex` directives are active on production pages.

## 7. Repository

- [ ] Working branch is merged.
- [ ] No uncommitted changes remain.
- [ ] No secrets or credentials are present in the repository.
- [ ] `.env.example` is up to date.
- [ ] `README.md` is complete.

## 8. Documentation

- [ ] `spec.md` reflects the final delivered state (or deviations are documented).
- [ ] `technical-plan.md` reflects the final architecture.
- [ ] Decision log is complete.
- [ ] Project `CLAUDE.md` phase and gate are updated to Delivery / Gate D.
- [ ] `04-PROJECTS/PROJECT-INDEX.md` in CREATIVE-WEB-LAB is updated.

## 9. Assets and licensing

- [ ] Asset registry is complete for all used assets.
- [ ] All assets have verified licenses for commercial use.
- [ ] Required attributions are present in the delivered product or its documentation.
- [ ] No unlicensed or unverified assets are present.

## 10. Delivery handoff

- [ ] Production URL provided to client or stakeholder.
- [ ] Repository access provided if required.
- [ ] Admin or CMS credentials documented and transmitted securely (not in the repository).
- [ ] Any known limitations are documented and communicated.

---

## 11. Final approval

**Accepted deviations from spec** (list any acceptance criteria not fully met and the rationale for acceptance):

| Criterion ID | Deviation | Accepted by | Date |
|-------------|-----------|-------------|------|
| | | | |

**Blocking issues resolved:** Yes / No

**Delivery approved by:**

**Approval date:**

**Notes:**
