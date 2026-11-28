# DOM XSS

- **Difficulty:** 1-Star
- **Category:** XSS
- **Status:** Completed

## Objective

Perform a DOM XSS attack with `<iframe src="javascript:alert(\`xss\`)">`.

## Relevant Security Concept

DOM-based Cross-Site Scripting (DOM XSS): client-side code reads user-controlled input (the search query parameter `q`) and renders it unsafely into the DOM, allowing arbitrary JavaScript execution.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **DOM XSS** challenge on the Score Board under `XSS` (1-star).

![DOM XSS Score Board card](Evidence/dom-xss-01-card.png)
*Figure 1: Score Board card for `DOM XSS` (`XSS`, 1-star).*

2. *(Intermediate input step not captured in a separate screenshot)*: Open the search bar in OWASP Juice Shop, enter `<iframe src="javascript:alert(\`xss\`)">`, and press Enter (navigating to `localhost:3000/#/search?q=<iframe%20src%3D"javascript:alert(%60xss%60)">`).
3. The browser rendered the `<iframe>` and executed `alert(\`xss\`)`, displaying a native JavaScript alert dialog with `xss`.

![DOM XSS alert triggered](Evidence/dom-xss-02-alert-triggered.png)
*Figure 2: Native JavaScript alert dialog (`localhost:3000 says: xss`) triggered by the `<iframe src="javascript:alert(\`xss\`)">` payload in the search bar.*

4. Dismissed the alert dialog (`OK`), revealing the confetti animation and the green completion banner for **DOM XSS**.

![DOM XSS challenge solved](Evidence/dom-xss-03-solved.png)
*Figure 3: `localhost:3000/#/search` showing the green completion banner `You successfully solved a challenge: DOM XSS`.*

## Result / Status

- **Completed** — Directly evidenced by the executed alert dialog (`Evidence/dom-xss-02-alert-triggered.png`) and the green completion banner (`Evidence/dom-xss-03-solved.png`).

## Key Learning

When a single-page application inserts untrusted query parameters into the DOM without proper sanitization or safe rendering APIs, attackers can inject HTML elements such as `<iframe>` with `javascript:` URIs to execute scripts in the victim's browser.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Avoid bypassing framework XSS protections (e.g., Angular `bypassSecurityTrustHtml`), sanitize untrusted HTML with a strict allowlist (e.g., DOMPurify), and enforce a Content Security Policy (CSP) that restricts inline scripts and `javascript:` URIs.
