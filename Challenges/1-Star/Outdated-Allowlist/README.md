# Outdated Allowlist

- **Difficulty:** 1-Star
- **Category:** Unvalidated Redirects
- **Status:** Completed

## Objective

Let us redirect you to one of our crypto currency addresses which are not promoted any longer.

## Relevant Security Concept

Unvalidated Redirects / Hardcoded Legacy URLs in client-side JavaScript: deprecated redirect targets left in an allowlist and referenced in bundled client-side code (`main.js`) remain reachable.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser (with DevTools `Sources` panel).

## Evidence-Based Walkthrough

*(Chronological order preserved from source evidence: DevTools inspection occurred first, followed by Score Board verification and execution).*

1. Opened Browser DevTools (`Sources` panel) and located `main.js` under `top -> localhost:3000`.

![DevTools Sources panel showing main.js](Evidence/outdated-allowlist-01-devtools-sources.png)
*Figure 1: DevTools `Sources` panel showing `main.js` under `localhost:3000`.*

2. Searched `main.js` for `redirect` (`15 of 21`), locating the hardcoded legacy URL `./redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm` inside the `TITLE_BITCOIN_ADDRESS` configuration block.

![Searching redirect in main.js](Evidence/outdated-allowlist-02-main-js-redirect.png)
*Figure 2: `main.js` in DevTools `Sources` highlighting `./redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`.*

3. Checked the **Outdated Allowlist** challenge card on the Score Board under `Unvalidated Redirects` (1-star).

![Outdated Allowlist Score Board card](Evidence/outdated-allowlist-03-card.png)
*Figure 3: Score Board card for `Outdated Allowlist` (`Unvalidated Redirects`, 1-star).*

4. Copied the redirect path into the browser address bar (`localhost:3000/#/` -> `./redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`). *(Note: remove `#/` when navigating so the request hits `http://localhost:3000/redirect?to=...` directly, then press Enter).*

![Entering redirect URL in address bar](Evidence/outdated-allowlist-04-url-bar.png)
*Figure 4: Browser address bar with the discovered `./redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm` string.*

5. Triggering the redirect endpoint solved the **Outdated Allowlist** challenge and displayed the green completion banner.

![Outdated Allowlist challenge solved](Evidence/outdated-allowlist-05-solved.png)
*Figure 5: Browser displaying the green completion banner `You successfully solved a challenge: Outdated Allowlist`.*

## Result / Status

- **Completed** — Directly evidenced by the green completion banner in `Evidence/outdated-allowlist-05-solved.png`.

## Key Learning

Client-side JavaScript bundles (`main.js`) can expose legacy endpoints, redirect targets, and allowlisted URLs that are no longer linked in the active UI.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Remove deprecated URLs from server-side redirect allowlists and client-side bundles, and validate redirect destinations strictly against currently approved domains/paths.
