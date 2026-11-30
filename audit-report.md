# Accessibility & Architecture Audit Report

## 1. Scope
- Website: National Portal of India – Services
- URL: https://www.india.gov.in/services
- Review type: public-page desk review (initial draft)
- Date: 30 November 2026
- Standard reference: WCAG 2.1 and Guidelines for Indian Government Websites (GIGW 3.0)

## 2. Evidence status
**Important:** This is not a completed Lighthouse audit. Lighthouse score and keyboard-only observations must be collected in Chrome by the auditor. Do not report guessed scores or untested behavior as facts.

- Lighthouse Performance: TO VERIFY
- Lighthouse Accessibility: TO VERIFY
- Lighthouse Best Practices: TO VERIFY
- Lighthouse SEO: TO VERIFY
- Keyboard-only test: TO VERIFY
- Screenshots: add files to `screenshots/`

## 3. Initial findings to verify

| ID | Potential issue / observation | Evidence to collect | Priority | Recommended remediation | Owner |
|---|---|---|---|---|---|
| A-01 | Services page may show an empty featured-services carousel/state. The page text currently exposes “Displaying slide 1 to 0 of 0”. | Screenshot of the featured-services area; inspect whether it is visible to users and whether controls are announced meaningfully. | Medium | Hide carousel controls when there are no items; provide a clear empty-state message; ensure status text is understandable to assistive technology. | Frontend |
| A-02 | The services summary includes the phrase “Access Over 0 Government Services”, which may be a dynamic count/placeholder if rendered to users. | Screenshot showing the count; refresh and compare; inspect whether the number updates. | High if confirmed | Fix the data binding/API response; never expose placeholder or misleading counts. | Frontend + Backend |
| A-03 | The page notes that translations other than English are automated and may not be authoritative. This creates a content-comprehension risk for users relying on translated information. | Capture the translation disclaimer and check which language options are offered on the page. | Medium | Provide reviewed translations for high-impact service instructions; label machine translations clearly and retain access to the authoritative source. | Content |
| A-04 | Keyboard access to the service cards, search/navigation controls, and feedback action has not yet been verified. | Record tab order; confirm visible focus; test Enter/Space activation; screenshot any missing focus indicator or keyboard trap. | High if a control cannot be reached/operated | Use semantic links/buttons, logical DOM order, visible focus styles, and keyboard-operable controls. | Frontend |
| A-05 | Alternative text and accessible names for service/category images and icon-only controls have not yet been verified. | Inspect images and controls with browser accessibility tree or Lighthouse; record exact element and missing accessible name if found. | High if informative content/control has no name | Add meaningful alt text to informative images; use empty alt for decorative images; add accessible names to controls. | Frontend + Content |

## 4. Manual keyboard test checklist
Complete this section after testing the live page.

| Test | Result (Pass/Fail/Not tested) | Evidence |
|---|---|---|
| Tab moves through interactive controls in a logical order | TO VERIFY | |
| Focus indicator is visible | TO VERIFY | |
| Shift+Tab moves backward correctly | TO VERIFY | |
| Enter activates links/buttons | TO VERIFY | |
| Space activates appropriate buttons | TO VERIFY | |
| No keyboard trap | TO VERIFY | |
| Skip link (if present) moves to main content | TO VERIFY | |

## 5. Lighthouse results
Paste actual scores and attach a screenshot after running Lighthouse.

| Category | Score |
|---|---|
| Performance | TO VERIFY |
| Accessibility | TO VERIFY |
| Best Practices | TO VERIFY |
| SEO | TO VERIFY |

## 6. Summary
The initial desk review identifies dynamic content, translation clarity, keyboard operation, and accessible naming as areas to validate. Findings A-01 to A-03 are based on publicly visible page text; A-04 and A-05 are validation targets, not confirmed defects. Final severity must be updated after collecting browser evidence.
