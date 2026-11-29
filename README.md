# OWASP Juice Shop Walkthrough

> **Spoiler Warning:** This repository contains walkthroughs, payloads, and screenshots for OWASP Juice Shop challenges.

This repo documents my hands-on security testing and learning notes for **OWASP Juice Shop (`v20.3.0`)**. All testing was done locally against an authorized, intentionally vulnerable lab instance running at `http://localhost:3000`.

## Environment

- **Target:** OWASP Juice Shop `v20.3.0` (`npm start` on Node.js `v24.21.0`, Linux `x64`, port `3000`)
- **Tools used:**
  - Chromium / Chrome browser & DevTools (`Elements`, `Console`, and `Sources` panels)
  - Burp Suite Community Edition `v2026.9` (`Proxy -> Intercept`, `Intruder`, and Request/Response editor)
  - CyberChef (URL encoding) & SecLists (`Pwdb_top-1000.txt`)

![Local Juice Shop startup](Evidence/env-01-juice-shop-startup.png)
*OWASP Juice Shop v20.3.0 running locally on port 3000.*

## Progress Tracker

So far I have completed and documented **23 challenges** (out of 186 on the Juice Shop `v20.3.0` Score Board):

| Difficulty | Completed | Status | Guide |
|---|---|---|---|
| **1-Star** | 12 / 27 | In Progress | [1-Star Walkthroughs](Challenges/1-Star/README.md) |
| **2-Star** | 9 / 29 | In Progress | [2-Star Walkthroughs](Challenges/2-Star/README.md) |
| **3-Star** | 2 / 51 | In Progress | [3-Star Walkthroughs](Challenges/3-Star/README.md) |
| **4-Star** | 0 / 40 | Not Started | [4-Star Walkthroughs](Challenges/4-Star/README.md) |
| **5-Star** | 0 / 25 | Not Started | [5-Star Walkthroughs](Challenges/5-Star/README.md) |

## Repository Structure

```text
├── README.md
├── Evidence/                  # Local lab setup screenshot
├── Challenges/
│   ├── 1-Star/README.md       # 12 completed 1-star walkthroughs + Evidence/
│   ├── 2-Star/README.md       # 9 completed 2-star walkthroughs + Evidence/
│   ├── 3-Star/README.md       # 2 completed 3-star walkthroughs + Evidence/
│   ├── 4-Star/README.md       # Not documented yet
│   └── 5-Star/README.md       # Not documented yet
├── Reports/
│   ├── Methodology.md
│   └── Final-Assessment-Report.md
└── References/
    └── References.md
```

## Disclaimer

Everything here is strictly for educational practice in an intentionally vulnerable training environment (`OWASP Juice Shop`). Do not test these techniques on any system without permission.
