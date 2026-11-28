# Bonus Payload

- **Difficulty:** 1-Star
- **Category:** XSS
- **Status:** Completed

## Objective

Use the bonus payload `<iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true"></iframe>` in the DOM XSS challenge.

## Relevant Security Concept

DOM-based Cross-Site Scripting (DOM XSS) / HTML injection via unsanitized search input allowing arbitrary `<iframe>` embedding.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **Bonus Payload** challenge on the Score Board under `XSS` (1-star). *(Note: `Evidence/bonus-payload-01-card.png` was captured after completion, showing the green solved indicator).*

![Bonus Payload Score Board card](Evidence/bonus-payload-01-card.png)
*Figure 1: Score Board card for `Bonus Payload` (`XSS`, 1-star).*

2. *(Intermediate input step not captured in a separate screenshot)*: Paste the SoundCloud `<iframe>` payload into the Juice Shop search bar and submit it (navigating to `localhost:3000/#/search?q=...`).
3. Submitting the payload triggered confetti and displayed the green completion banner for **Bonus Payload**.

![Bonus Payload challenge solved](Evidence/bonus-payload-02-solved.png)
*Figure 2: `localhost:3000/#/search` showing the green completion banner `You successfully solved a challenge: Bonus Payload` with the SoundCloud `<iframe>` payload in the URL and search bar.*

## Result / Status

- **Completed** — Directly evidenced by the green solved indicator (`Evidence/bonus-payload-01-card.png`) and the green completion banner (`Evidence/bonus-payload-02-solved.png`).

## Key Learning

Even when `javascript:` execution is not used, unsanitized HTML injection allows embedding arbitrary third-party `<iframe>` elements into the page.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Treat all search/query parameters as plain text rather than raw HTML, and restrict `frame-src` via Content Security Policy (CSP) if iframes are not required.
