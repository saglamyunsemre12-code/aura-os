# Contributing to AURA OS (SOLARIS)

Thank you for your interest in contributing to **AURA OS**!

## Priority Areas for Contribution
1. **Turkish Payroll & Tax Parameters:** Keeping SGK ceilings, income tax brackets, stamp tax rates, and minimum wage exemptions aligned with current Official Gazette (*Resmî Gazete*) updates.
2. **Legal & KVKK Compliance Checklist:** Expanding and verifying checks for Law No. 6698 (KVKK), Law No. 6502, Law No. 6563, and Law No. 5651.
3. **Accessibility & Performance:** Maintaining zero external runtime dependencies, >= 7:1 contrast where applicable, and clean mobile/desktop responsiveness.
4. **Automated Tests:** Adding calculation verification tests for payroll and revenue simulation formulas.

## Workflow
1. Fork the repository and create a feature branch (`git checkout -b feat/your-improvement`).
2. Keep changes minimal, self-contained, and dependency-free.
3. Verify `index.html` loads cleanly with zero console errors in a local browser.
4. Open a Pull Request describing the change and citing official references for any tax or legal updates.
