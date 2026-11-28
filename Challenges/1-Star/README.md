# 1-Star Challenges

This folder documents **12 completed 1-star challenges** evidenced in the current assessment batch (out of 27 1-star challenges listed on the OWASP Juice Shop `v20.3.0` Score Board).

## Completed Challenges

| # | Challenge | Category | Summary of Demonstrated Concept | Walkthrough |
|---|---|---|---|---|
| 1 | **Score Board** | *(Score Board)* | Discovering a hidden client-side route (`/#/score-board`) | [Walkthrough](Score-Board/README.md) |
| 2 | **Error Handling** | Security Misconfiguration | Provoking an unhandled/inconsistent error (`[object Object]`) on login | [Walkthrough](Error-Handling/README.md) |
| 3 | **Zero Stars** | Improper Input Validation | Bypassing client-side rating constraints via HTTP request interception | [Walkthrough](Zero-Stars/README.md) |
| 4 | **DOM XSS** | XSS | Executing JavaScript via an `<iframe>` payload in the search input | [Walkthrough](DOM-XSS/README.md) |
| 5 | **Bonus Payload** | XSS | Triggering the SoundCloud `<iframe>` bonus payload in the search input | [Walkthrough](Bonus-Payload/README.md) |
| 6 | **Confidential Document** | Sensitive Data Exposure | Discovering directory listing on `/ftp/` and reading `acquisitions.md` | [Walkthrough](Confidential-Document/README.md) |
| 7 | **Missing Encoding** | Improper Input Validation | URL-encoding `#` as `%23` in an image `src` path so the browser loads the file | [Walkthrough](Missing-Encoding/README.md) |
| 8 | **Outdated Allowlist** | Unvalidated Redirects | Locating a legacy `./redirect?to=...` cryptocurrency URL in `main.js` | [Walkthrough](Outdated-Allowlist/README.md) |
| 9 | **Privacy Policy** | Miscellaneous | Navigating to the application's Privacy Policy page | [Walkthrough](Privacy-Policy/README.md) |
| 10 | **Exposed Metrics** | Observability Failures | Accessing the unauthenticated Prometheus `/metrics` endpoint | [Walkthrough](Exposed-Metrics/README.md) |
| 11 | **Web3 Sandbox** | Broken Access Control | Navigating to the hidden `/#/web3-sandbox` Solidity code sandbox | [Walkthrough](Web3-Sandbox/README.md) |
| 12 | **Mass Dispel** | Miscellaneous | Dismissing multiple stacked challenge-solved notifications at once | [Walkthrough](Mass-Dispel/README.md) |
