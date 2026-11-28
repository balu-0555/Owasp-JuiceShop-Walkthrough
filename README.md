# OWASP Juice Shop Security Assessment

> **Spoiler Warning:** This repository contains step-by-step walkthroughs, payloads, and screenshots for OWASP Juice Shop challenges. If you are attempting the challenges yourself, proceed with caution.

## Project Purpose & Scope

This repository documents an evidence-based security assessment and hands-on learning walkthrough of **OWASP Juice Shop** (`v20.3.0`), an intentionally vulnerable web application.

- **Authorized Training Environment:** All testing and exploitation documented here were performed locally in an authorized, intentionally vulnerable OWASP Juice Shop training lab (`http://localhost:3000`). Nothing in this repository represents real-world penetration testing or unauthorized access.
- **Primary Source of Truth:** This GitHub repository serves as the primary technical source of truth for all completed challenges across all difficulty levels documented so far.

## Environment & Methodology

As evidenced in the assessment setup screenshots:
- **Target Application:** OWASP Juice Shop `v20.3.0` running locally via `npm start` on Node.js `v24.21.0` (Linux `x64`), listening on `http://localhost:3000` ([Startup Evidence](Evidence/env-01-juice-shop-startup.png)).
- **Tools Observed:**
  - **Burp Suite Community Edition `v2026.9`** (`Proxy -> Intercept` and `Request`/`Response` message editor, plus Burp's embedded Chromium browser) ([Burp Setup](Evidence/env-02-burp-suite-ready.png)).
  - **Chromium / Chrome Web Browser & DevTools** (`Elements` and `Sources` panels) ([Initial Storefront](Evidence/env-03-storefront-initial.png)).
  - **CyberChef** (used for URL encoding).

See [Methodology](Reports/Methodology.md) and [Final Assessment Report](Reports/Final-Assessment-Report.md) for full details.

## Progress Tracker

> Counts below reflect only challenges with direct completion evidence in the current documentation batch (17 challenges total out of 186 shown on the Juice Shop `v20.3.0` Score Board).

| Difficulty | Completed & Documented | Status | Link |
|---|---|---|---|
| **1-Star** | 12 | In Progress (12/27 on Score Board) | [1-Star Challenges](Challenges/1-Star/README.md) |
| **2-Star** | 3 | In Progress (3/29 on Score Board) | [2-Star Challenges](Challenges/2-Star/README.md) |
| **3-Star** | 2 | In Progress (2/51 on Score Board) | [3-Star Challenges](Challenges/3-Star/README.md) |
| **4-Star** | 0 | Not Yet Documented (0/40 on Score Board) | [4-Star Challenges](Challenges/4-Star/README.md) |
| **5-Star** | 0 | Not Yet Documented (0/25 on Score Board) | [5-Star Challenges](Challenges/5-Star/README.md) |

## Repository Structure

```text
OWASP-Juice-Shop-Security-Assessment/
├── README.md                       # Project overview & progress tracker
├── Evidence/                       # Shared environment-setup screenshots
├── Challenges/
│   ├── 1-Star/                     # Completed 1-star challenges + Evidence/
│   ├── 2-Star/                     # Completed 2-star challenges + Evidence/
│   ├── 3-Star/                     # Completed 3-star challenges + Evidence/
│   ├── 4-Star/                     # Placeholder index (0 completed so far)
│   └── 5-Star/                     # Placeholder index (0 completed so far)
├── Reports/
│   ├── Methodology.md              # Documented testing approach & tools
│   └── Final-Assessment-Report.md  # Summary of findings & defensive lessons
└── References/
    └── References.md               # Relevant OWASP & tool references
```

Each completed challenge resides in its own folder under `Challenges/<Difficulty>/<Challenge-Name>/` containing a `README.md` walkthrough and an `Evidence/` subfolder with sequentially numbered screenshots.

## Responsible Use & Educational Disclaimer

All techniques, payloads, and observations in this repository are strictly for **educational purposes** and **authorized security training** within intentionally vulnerable lab environments such as OWASP Juice Shop. Do not apply these techniques against systems without explicit written authorization.
