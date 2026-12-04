 Accessibility Baseline Audit – UMANG Website
 1. Project Overview

Website: UMANG – Unified Mobile Application for New-age Governance  
Website URL: https://web.umang.gov.in/  
Pages inspected: UMANG Services page and EPFO service page.

 2. Audit Objective

The objective of this audit is to evaluate the accessibility of the UMANG website using Google Lighthouse and manual keyboard navigation testing.

 3. Tools Used

- Google Chrome
- Chrome Lighthouse – Accessibility audit
- Keyboard-only navigation testing
- Microsoft Excel for documenting findings

 4. Lighthouse Audit Results

Accessibility Score: 85/100

Lighthouse identified potential accessibility improvements involving accessible names, keyboard focus order, heading structure, search icon semantics and the main landmark.

The findings are documented in `accessibility-audit.xlsx`. Some findings require further manual verification before they can be treated as confirmed accessibility failures.

5. Keyboard Navigation Testing

The following tests were performed without using a mouse:

| Test                                          Result 
| Search field navigation                        Pass 
| Search button navigation                       Pass 
| Service links navigation                       Pass 
| Visible focus indicator                        Pass 
| Backward navigation using Shift + Tab          Pass 

**Observation: All five keyboard navigation checks worked successfully during testing.

 6. Conclusion

The UMANG website achieved an accessibility score of 85/100 in the Lighthouse audit. Manual keyboard testing also showed that the tested navigation elements were accessible using the keyboard.

However, Lighthouse identified several areas that require further investigation and improvement. Additional manual verification is necessary to confirm the impact of these findings on users with disabilities.
