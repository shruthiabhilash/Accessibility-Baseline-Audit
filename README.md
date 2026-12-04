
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

## Architecture Overview

The project follows a monorepo-style structure that separates frontend, backend, documentation, and testing responsibilities.

### 1. Client

The `client/` directory is intended for the frontend application.

Responsibilities:
- Display accessibility audit findings.
- Provide an accessible user interface.
- Allow users to view issues and recommended improvements.

### 2. Server

The `server/` directory is intended for backend services.

Responsibilities:
- Handle application logic.
- Provide audit findings to the frontend.
- Manage and process audit-related data.

### 3. Documentation

The `docs/` directory contains project documentation and audit evidence.

Responsibilities:
- Maintain the accessibility audit report.
- Store audit findings and recommendations.
- Store Lighthouse screenshots and evidence.

### 4. Tests

The `tests/` directory is intended for testing activities.

Responsibilities:
- Document keyboard navigation test cases.
- Verify accessibility improvements.
- Support future automated testing.

## Local Setup Instructions

Follow these steps to get a local copy of the repository.

### Prerequisites

- Git
- Visual Studio Code
- A web browser

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/shruthiabhilash/Accessibility-Baseline-Audit.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Accessibility-Baseline-Audit
   ```

3. Open the project in Visual Studio Code:

   ```bash
   code .
   ```

4. Explore the `client/`, `server/`, `docs/`, and `tests/` directories.

### Current Status

The repository currently contains the audit documentation and planned application structure. Frontend and backend implementations have not yet been developed.

## First Vertical Feature Slice

### Feature: Display Accessibility Audit Findings

The first planned feature is to display accessibility audit findings through a user interface.

### Feature Workflow

1. The user opens the accessibility audit page in the client application.
2. The client requests audit findings from the server.
3. The server retrieves the audit data.
4. The server sends the findings to the client.
5. The client displays the findings in a structured format.

### Information Displayed

Each finding will include:

- Issue ID
- Page or component
- WCAG reference
- Evidence
- Severity
- User impact
- Recommended fix
- Status

### Expected Outcome

Users will be able to view accessibility issues and understand their severity, impact, and recommended improvements in one place.

### Implementation Status

This is the proposed first feature slice. Frontend and backend implementation is planned for future development.
