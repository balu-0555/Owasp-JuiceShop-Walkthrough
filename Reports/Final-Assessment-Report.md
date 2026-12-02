# Final Assessment Report (Current Batch)

> **Disclaimer:** All findings documented in this report were observed in a local, authorized **OWASP Juice Shop `v20.3.0`** training environment (`http://localhost:3000`). This is an educational portfolio assessment, not a real-world penetration test.

## Executive Summary

In the current assessment, **39 / 111 Hacking Challenges (`35%`)** are completed and verified with screenshot evidence (**`39 / 186`** total including Coding Challenges):

- **1-Star:** 12 / 13 hacking (`12 / 27` incl. coding)
- **2-Star:** 17 / 19 hacking (`17 / 29` incl. coding)
- **3-Star:** 10 / 27 hacking (`10 / 51` incl. coding)
- **4-Star:** 0 / 22 hacking (`0 / 40` incl. coding)
- **5-Star:** 0 / 18 hacking (`0 / 25` incl. coding)
- **6-Star:** 0 / 12 hacking (`0 / 14` incl. coding)

## Summary of Demonstrated Results

| Category                      | Challenges Demonstrated                                                                                                                                                                    | Key Observation                                                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Injection (SQLi)**          | `Login Admin` (2★), `Login Jim` (3★), `Login Bender` (3★), `Database Schema` (3★)                                                                                                          | Unparameterized login and search queries allowed auth bypass and full `sqlite_master` schema extraction via `UNION SELECT`.                                                                           |
| **Broken Access Control**     | `Admin Section` (2★), `Five-Star Feedback` (2★), `View Basket` (2★), `Web3 Sandbox` (1★), `Forged Feedback` (3★), `Forged Review` (3★)                                                     | Unlinked routes, IDOR on `/rest/basket/{id}`, and spoofable `UserId`/`author` fields on feedback and reviews were exploited.                                                                          |
| **Broken Authentication**     | `Password Strength` (2★), `Bjoern's Favorite Pet` (3★)                                                                                                                                     | Burp Intruder brute-forced `admin@juice-sh.op`; OSINT revealed Bjoern's security answer (`Zaya`) for password reset.                                                                                  |
| **Broken Anti Automation**    | `CAPTCHA Bypass` (3★)                                                                                                                                                                      | Replayed a single solved `captchaId` 15 times rapidly in Burp Intruder.                                                                                                                               |
| **XSS**                       | `DOM XSS` (1★), `Bonus Payload` (1★), `Reflected XSS` (2★), `API-only XSS` (3★), `Client-side XSS Protection` (3★)                                                                        | Search/tracking inputs, `PUT /api/Products/1`, and registration `POST` allowed `<iframe src="javascript:alert(\`xss\`)">` injection.                                                                    |
| **Improper Input Validation** | `Zero Stars` (1★), `Missing Encoding` (1★), `Empty User Registration` (2★), `Admin Registration` (3★)                                                                                      | Client-side validation bypassed via Burp Suite, including injecting `"role":"admin"` on `POST /api/Users/`.                                                                                           |
| **Sensitive Data Exposure**   | `Confidential Document` (1★), `Exposed Credentials` (2★), `Login MC SafeSearch` (2★), `Meta Geo Stalking` (2★), `Visual Geo Stalking` (2★), `NFT Takeover` (2★), `Password Hash Leak` (2★) | `/ftp/` exposed `acquisitions.md`; `main.js` exposed testing creds; OSINT/EXIF leaked password/security answers; feedback leaked BIP39 mnemonic; `/rest/user/whoami?fields=password` leaked MD5 hash. |
| **Security Misconfiguration** | `Error Handling` (1★), `Deprecated Interface` (2★), `Misplaced IaC Files` (2★)                                                                                                             | Single-quote input provoked `[object Object]`; uploading `test.xml` hit the deprecated B2B XML interface; `/infrastructure` exposed Terraform/Docker files.                                           |
| **Cryptographic Issues**      | `Weird Crypto` (2★)                                                                                                                                                                        | Identified MD5 usage for password hashing via `/rest/user/whoami?fields=password` and reported it.                                                                                                    |
| **Unvalidated Redirects**     | `Outdated Allowlist` (1★)                                                                                                                                                                  | Legacy `./redirect?to=...` cryptocurrency URL remained in `main.js` and was still active.                                                                                                             |
| **Observability Failures**    | `Exposed Metrics` (1★)                                                                                                                                                                     | Unauthenticated `/metrics` endpoint exposed Prometheus operational telemetry.                                                                                                                         |
| **Miscellaneous / Discovery** | `Score Board` (1★), `Privacy Policy` (1★), `Mass Dispel` (1★), `Security Policy` (2★)                                                                                                      | Hidden Score Board route, Privacy Policy, `/security.txt`, and multi-notification dismissal were demonstrated.                                                                                        |

## General Defensive Recommendations _(Distinct from Demonstrated Lab Actions)_

1. **Use Parameterized Queries:** Eliminate SQL injection in authentication and data-access layers by using prepared statements or safe ORM parameterization.
2. **Enforce Server-Side Validation & Authorization:** Never rely on client-side UI constraints (sliders, hidden routes) for security; validate all inputs and enforce RBAC on every API endpoint.
3. **Sanitize DOM Output & Apply CSP:** Avoid unsafe HTML injection sinks in SPAs and deploy a restrictive Content Security Policy.
4. **Harden File Serving & Monitoring Endpoints:** Disable directory listings, store confidential files outside public web roots, and restrict `/metrics` endpoints to authenticated internal networks.
5. **Normalize Error Handling:** Catch all exceptions server-side and return generic, consistent error responses without internal objects or stack traces.
