# OWASP Juice Shop Walkthrough

> **Heads up:** This repo has full walkthroughs, payloads, and screenshots for OWASP Juice Shop challenges.

These are my hands-on notes from working through **OWASP Juice Shop (`v20.3.0`)** locally on my Kali machine (`http://localhost:3000`). Everything here was done in an authorized, intentionally vulnerable lab setup for learning and practice.

## Lab Setup

- **App:** [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) `v20.3.0` (`npm start` on Node.js `v24.21.0`, port `3000`)
- **Tools:**
  - Chromium / Chrome & DevTools (`Elements`, `Console`, `Network`, `Sources`)
  - Burp Suite Community Edition `v2026.9` (`Proxy -> Intercept`, `Repeater`, `Intruder`)
  - `ffuf`, `exiftool`, CyberChef, SecLists (`Pwdb_top-1000.txt`), BIP39 Mnemonic Code Converter

![Local Juice Shop startup](Evidence/env-01-juice-shop-startup.png)
![Burp Suite ready](Evidence/env-02-burp-suite-ready.png)
![Initial storefront](Evidence/env-03-storefront-initial.png)

## Progress

I have solved **39 / 111 Hacking Challenges (`35%`)** so far (**`39 / 186`** total including Coding Challenges on the Juice Shop `v20.3.0` Score Board):

| Difficulty | Hacking Challenges Solved | Score Board Total (incl. Coding) | Status | Walkthroughs |
|---|---|---|---|---|
| **1-Star** | 12 / 13 | 12 / 27 | In Progress | [1-Star Challenges](Challenges/1-Star/README.md) |
| **2-Star** | 17 / 19 | 17 / 29 | In Progress | [2-Star Challenges](Challenges/2-Star/README.md) |
| **3-Star** | 10 / 27 | 10 / 51 | In Progress | [3-Star Challenges](Challenges/3-Star/README.md) |
| **4-Star** | 0 / 22 | 0 / 40 | Not Started | [4-Star Challenges](Challenges/4-Star/README.md) |
| **5-Star** | 0 / 18 | 0 / 25 | Not Started | [5-Star Challenges](Challenges/5-Star/README.md) |
| **6-Star** | 0 / 12 | 0 / 14 | Not Started | *(No walkthroughs yet)* |

> **Why 111 vs. 186?** Juice Shop `v20.3.0` has **111 Hacking Challenges** (the cards shown on the Score Board) plus **75 Coding Challenges** (the `</>` *Find It* / *Fix It* code exercises attached to cards tagged `With Coding Challenge`), making **186** total challenges (`39/111 = 35%` Hacking, `0%` Coding).

## Folder Layout

```text
├── README.md
├── Evidence/                  # Lab setup screenshots
├── Challenges/
│   ├── 1-Star/README.md       # 12 completed 1-star challenges + Evidence/
│   ├── 2-Star/README.md       # 17 completed 2-star challenges + Evidence/
│   ├── 3-Star/README.md       # 10 completed 3-star challenges + Evidence/
│   ├── 4-Star/README.md       # Not started yet
│   └── 5-Star/README.md       # Not started yet
├── Reports/
│   ├── Methodology.md
│   └── Final-Assessment-Report.md
└── References/
    └── References.md
```

## Disclaimer

All testing here was done strictly for learning inside a local OWASP Juice Shop lab. Never run these techniques against any real system without permission.
