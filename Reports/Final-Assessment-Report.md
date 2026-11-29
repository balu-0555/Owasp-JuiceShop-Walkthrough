# Final Assessment Report (Current Batch)

> **Disclaimer:** All findings documented in this report were observed in a local, authorized **OWASP Juice Shop `v20.3.0`** training environment (`http://localhost:3000`). This is an educational portfolio assessment, not a real-world penetration test.

## Executive Summary

In the current assessment, **23 / 111 Hacking Challenges (`20%`)** are completed and verified with screenshot evidence (**`23 / 186`** total including Coding Challenges):
- **1-Star:** 12 / 13 hacking (`12 / 27` incl. coding)
- **2-Star:** 9 / 19 hacking (`9 / 29` incl. coding)
- **3-Star:** 2 / 27 hacking (`2 / 51` incl. coding)
- **4-Star:** 0 / 22 hacking (`0 / 40` incl. coding)
- **5-Star:** 0 / 18 hacking (`0 / 25` incl. coding)
- **6-Star:** 0 / 12 hacking (`0 / 14` incl. coding)

## Summary of Demonstrated Results

| Category | Challenges Demonstrated | Key Observation |
|---|---|---|
| **Injection (SQLi)** | `Login Admin` (2★), `Login Jim` (3★), `Login Bender` (3★) | Unparameterized login query allowed authentication bypass via `admin'or 1=1--` and `jim@juice-sh.op'--` on `POST /rest/user/login`. |
| **Broken Access Control** | `Admin Section` (2★), `Five-Star Feedback` (2★), `View Basket` (2★), `Web3 Sandbox` (1★) | Unlinked routes (`/#/web3-sandbox`, `/#/administration`), admin feedback deletion, and IDOR on `/rest/basket/{id}` were accessible. |
| **Broken Authentication** | `Password Strength` (2★) | Burp Intruder brute-forced `admin@juice-sh.op` (`admin123`) using `Pwdb_top-1000.txt` without rate limiting. |
| **XSS** | `DOM XSS` (1★), `Bonus Payload` (1★), `Reflected XSS` (2★) | Search (`q`) and order tracking (`id`) parameters rendered unsanitized `<iframe>` HTML, executing `javascript:alert(\`xss\`)`. |
| **Improper Input Validation** | `Zero Stars` (1★), `Missing Encoding` (1★), `Empty User Registration` (2★) | Client-side rating slider and registration checks were bypassed via Burp Suite; unencoded `#` in image path broke rendering until encoded as `%23`. |
| **Sensitive Data Exposure** | `Confidential Document` (1★), `Exposed Credentials` (2★) | `/ftp/` directory listing exposed `acquisitions.md`; `main.js` exposed hardcoded `testing@juice-sh.op` credentials. |
| **Security Misconfiguration** | `Error Handling` (1★), `Deprecated Interface` (2★) | Single-quote input (`admin'`) provoked `[object Object]`; uploading `test.xml` triggered the deprecated B2B XML interface. |
| **Unvalidated Redirects** | `Outdated Allowlist` (1★) | Legacy `./redirect?to=...` cryptocurrency URL remained in `main.js` and was still active. |
| **Observability Failures** | `Exposed Metrics` (1★) | Unauthenticated `/metrics` endpoint exposed Prometheus operational telemetry. |
| **Miscellaneous / Discovery** | `Score Board` (1★), `Privacy Policy` (1★), `Mass Dispel` (1★) | Hidden Score Board route, Privacy Policy navigation, and multi-notification dismissal were demonstrated. |

## General Defensive Recommendations *(Distinct from Demonstrated Lab Actions)*

1. **Use Parameterized Queries:** Eliminate SQL injection in authentication and data-access layers by using prepared statements or safe ORM parameterization.
2. **Enforce Server-Side Validation & Authorization:** Never rely on client-side UI constraints (sliders, hidden routes) for security; validate all inputs and enforce RBAC on every API endpoint.
3. **Sanitize DOM Output & Apply CSP:** Avoid unsafe HTML injection sinks in SPAs and deploy a restrictive Content Security Policy.
4. **Harden File Serving & Monitoring Endpoints:** Disable directory listings, store confidential files outside public web roots, and restrict `/metrics` endpoints to authenticated internal networks.
5. **Normalize Error Handling:** Catch all exceptions server-side and return generic, consistent error responses without internal objects or stack traces.
