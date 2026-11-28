# Assessment Methodology

## Scope & Authorization

- **Target:** OWASP Juice Shop `v20.3.0`, an intentionally vulnerable web application deployed locally in an authorized training environment (`http://localhost:3000`) running on Node.js `v24.21.0` (Linux `x64`).
- **Objective:** Identify, reproduce, and document security vulnerabilities represented by OWASP Juice Shop challenges, preserving chronological evidence from screenshots.

## Tools Evidenced in This Assessment

1. **Linux Terminal / Node.js (`npm start`)**: Used to start and monitor the local OWASP Juice Shop `v20.3.0` server on port `3000`.
2. **Burp Suite Community Edition `v2026.9`**:
   - `Proxy -> Intercept` to capture and inspect HTTP requests (`POST /api/Feedbacks/`, `POST /rest/user/login`, `GET /ftp/legal.md`).
   - `Request` / `Response` editor to modify JSON payloads and inspect server responses (e.g., `/ftp/` directory listing, `acquisitions.md`, SQLi login responses).
   - Embedded Chromium browser (with `DOM Invader` tab visible in DevTools).
3. **Chromium / Chrome Web Browser & DevTools**:
   - `Elements` panel to inspect and live-edit DOM attributes (`<img>` `src` for `Missing Encoding`).
   - `Sources` panel to search bundled client-side JavaScript (`main.js` for `Outdated Allowlist`).
4. **CyberChef**:
   - Used for URL encoding (`#` -> `%23`) during `Missing Encoding`.

## Approach Observed

1. **Environment Initialization:** Start OWASP Juice Shop locally and verify Burp Suite proxy interception and browser connectivity (`../Evidence/env-01-juice-shop-startup.png`, `../Evidence/env-02-burp-suite-ready.png`, `../Evidence/env-03-storefront-initial.png`).
2. **Score Board Discovery & Tracking:** Locate the hidden `/#/score-board` route and select challenges across difficulty levels.
3. **Manual Exploration & Inspection:**
   - Test UI workflows (Login, Customer Feedback, About Us, Photo Wall, Account Privacy & Security).
   - Inspect client-side DOM and JavaScript bundles (`main.js`) via browser DevTools.
   - Enumerate unlinked/default endpoints (`/metrics`, `/#/administration`, `/#/web3-sandbox`, `/ftp/`).
4. **HTTP Interception & Manipulation:**
   - Intercept API requests in Burp Suite to test input validation (`POST /api/Feedbacks/`) and authentication SQL injection (`POST /rest/user/login`).
5. **Verification:** Confirm each challenge via the OWASP Juice Shop green `"You successfully solved a challenge"` notification banner and/or Score Board status indicator.
