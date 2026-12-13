# AURA OS (SOLARIS) — Open-Source SME Finance, Payroll & Legal Compliance Studio

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0ea5e9?style=flat-square)](https://saglamyunsemre12-code.github.io/aura-os/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](./LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-f59e0b?style=flat-square)](#architecture)

**AURA OS (SOLARIS)** is a free, open-source, zero-dependency, client-side web studio built for Turkish SMEs, founders, and freelancers to model revenue & valuation, compute Turkish statutory payroll (SGK, unemployment insurance, income & stamp tax), run interactive KVKK / e-commerce legal compliance audits, and organize financial workflows — all running 100% locally in the browser with zero server tracking.

> **Türkçe Özet:** KOBİ'ler, girişimciler ve serbest çalışanlar için geliştirilmiş; tamamen tarayıcı üzerinde çalışan, sıfır bağımlılıklı, ücretsiz ve açık kaynaklı **Gelir & Değerleme Simülatörü**, **Türkiye Ücret Bordrosu Hesaplayıcı**, **KVKK & TR Hukuk Denetim Aracı** ve **Finans & Takvim Stüdyosu**.

---

## Live Demo

- **Web App:** [https://saglamyunsemre12-code.github.io/aura-os/](https://saglamyunsemre12-code.github.io/aura-os/)

---

## Core Modules

| Module | Key Functions (`index.html`) | What It Does |
| :--- | :--- | :--- |
| **1. Revenue & Valuation Simulator** (*Gelir & Değerleme*) | `simulate()`, `drawChart()`, `fmtMoney()`, `fmtTRY()` | Interactive cash-flow, MRR/ARR, margin, and valuation projection with live HTML5 Canvas charting. |
| **2. Turkey Payroll Calculator** (*TR Ücret Bordrosu*) | `calcPayroll()`, `getParams()` | Calculates gross-to-net salary breakdown including employee/employer SGK contributions, unemployment insurance, income tax brackets, and stamp tax. |
| **3. Turkey Legal & KVKK Auditor** (*TR Hukuk Denetimi*) | `renderLaws()`, `updateLawKPIs()` | Interactive compliance checklist and KPI risk scoring covering Turkish KVKK (Personal Data Protection), Distance Contracts (6502), E-Commerce (6563), and consumer regulations. |
| **4. Finance Prompts & Ops Calendar** (*Finans & Takvim*) | `renderFinancePrompts()`, `renderCalendar()`, `renderMatrix()`, `downloadFile()` | Structured financial review templates, operational tax/reporting calendar, priority matrix, and local file export. |

---

## Architecture & Privacy Principles

- **Zero External Runtime Dependencies:** Packaged as a self-contained single-file web application (`index.html`) using vanilla JavaScript, semantic HTML5, OKLCH CSS custom properties, and native `<canvas>` rendering.
- **100% Client-Side Privacy:** Sensitive payroll, revenue, and compliance inputs never leave the user's browser — no backend database, no third-party analytics, and no account wall.
- **Instant Local Execution:** Works offline by simply opening `index.html` in any modern browser.

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/saglamyunsemre12-code/aura-os.git
cd aura-os

# Option 1: Open directly in your browser
open index.html

# Option 2: Serve locally with Python
python3 -m http.server 8080
# Visit http://localhost:8080
```

---

## Roadmap

- [ ] Annual Turkish statutory tax bracket & minimum wage parameter updates (JSON config extraction)
- [ ] Unit tests for `calcPayroll()` and `simulate()` edge cases
- [ ] CSV / PDF export for payroll breakdown and KVKK audit reports
- [ ] Full English UI toggle alongside Turkish

---

## Contributing & Security

- Contributions (especially Turkish tax-bracket updates, KVKK legislative revisions, and calculation tests) are welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md).
- To report a security issue or calculation bug affecting compliance, see [SECURITY.md](./SECURITY.md).

## License

Released under the [MIT License](./LICENSE) © 2026 Yunus Emre Sağlam.
