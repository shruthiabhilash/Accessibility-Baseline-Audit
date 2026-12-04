# Accessibility Baseline Audit – UMANG Website

## 1. Project Overview

**Website:** UMANG – Unified Mobile Application for New-age Governance

**Website URL:** [https://web.umang.gov.in/](https://web.umang.gov.in/)

**Pages inspected:** UMANG Services page and EPFO service page.

This project evaluates the accessibility of the UMANG website using automated accessibility testing and manual keyboard navigation testing.

## 2. Audit Objective

The objective of this audit is to evaluate the accessibility of the UMANG website, identify potential accessibility issues, and recommend improvements to make the website more accessible to users with disabilities.

## 3. Tools Used

- Google Chrome
- Chrome Lighthouse – Accessibility audit
- Keyboard-only navigation testing
- Microsoft Excel for documenting findings
- GitHub for project documentation and version control

## 4. Lighthouse Audit Results

**Accessibility Score: 85/100**

The Lighthouse accessibility audit identified potential improvements involving:

- Accessible names for buttons and interactive elements.
- Keyboard focus order.
- Heading structure.
- Search icon semantics and accessible names.
- Main landmark structure.

The identified findings are documented in `accessibility-audit.xlsx`.

Some findings require additional manual verification before they can be considered confirmed accessibility failures. The absence of a main landmark is recorded as a best-practice improvement opportunity.

## 5. Keyboard Navigation Testing

Manual keyboard navigation testing was performed without using a mouse.

The following checks were completed:

| Test | Result |
|---|---|
| Search field navigation | Pass |
| Search button navigation | Pass |
| Service links navigation | Pass |
| Visible focus indicator | Pass |
| Backward navigation using Shift + Tab | Pass |

**Observation:** All five keyboard navigation checks worked successfully during testing.

These results apply only to the tested elements and do not establish that the entire website is fully keyboard accessible.

## 6. Conclusion

The UMANG website achieved an accessibility score of **85/100** in the Lighthouse accessibility audit.

Manual keyboard navigation testing also showed that all five tested checks worked successfully.

However, Lighthouse identified several potential accessibility improvements involving accessible names, focus order, heading structure, search icon semantics, and page landmarks.

Further manual verification and testing with assistive technologies are recommended to understand the impact of these findings on users with disabilities.

This audit establishes an initial accessibility baseline and provides recommendations for improving the accessibility of the UMANG website.
