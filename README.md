
# Accessibility Baseline Audit – UMANG Website

## Project Overview

This project focuses on evaluating the accessibility of the UMANG (Unified Mobile Application for New-age Governance) website.

The audit identifies potential accessibility issues using Google Lighthouse and manual keyboard navigation testing.

## Website Audited

- **Website:** UMANG
- **URL:** https://web.umang.gov.in/
- **Pages inspected:** Services page and EPFO service page.

## Objectives

- Evaluate website accessibility.
- Identify potential accessibility issues.
- Perform keyboard-only navigation testing.
- Document findings and recommended improvements.
- Organize the project using a monorepo-style folder structure.

## Tools Used

- Google Chrome
- Lighthouse Accessibility Audit
- Keyboard navigation testing
- Microsoft Excel
- GitHub

## Audit Results

- **Lighthouse Accessibility Score:** 85/100
- **Keyboard navigation:** All five tested checks passed.
- **Potential issues and improvement opportunities:** Accessible names, focus order, heading structure, search icon semantics, and main landmark.

Some Lighthouse findings require additional manual verification before they can be considered confirmed accessibility issues.

## Project Structure

```text
Accessibility-Baseline-Audit/
├── client/
│   └── README.md
├── server/
│   └── README.md
├── docs/
│   ├── screenshots/
│   │   ├── README.md
│   │   ├── heading-order.png
│   │   ├── missing-main-landmark.png
│   │   ├── search-icon-accessibility.png
│   │   └── umang-services-lighthouse.png
│   ├── README.md
│   ├── accessibility-audit.xlsx
│   └── audit-report.md
├── tests/
│   └── README.md
└── README.md
```

## Documentation

- [Accessibility Audit Report](docs/audit-report.md) – Detailed accessibility audit report.
- [Accessibility Audit Excel](docs/accessibility-audit.xlsx) – Accessibility findings and recommendations.
- [Lighthouse Screenshots](docs/screenshots/) – Lighthouse audit evidence.

## Conclusion

This project establishes an accessibility baseline for the UMANG website and documents areas that may benefit from accessibility improvements. It also demonstrates the use of automated accessibility testing, manual keyboard navigation testing, and structured documentation.
