# Privacy Policy

- **Difficulty:** 1-Star
- **Category:** Miscellaneous
- **Status:** Completed

## Objective

Read our privacy policy.

## Relevant Security Concept

Privacy awareness & application navigation: locating the application's Privacy Policy via the authenticated user's `Privacy & Security` menu.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **Privacy Policy** challenge on the Score Board under `Miscellaneous` (1-star).

![Privacy Policy Score Board card](Evidence/privacy-policy-01-card.png)
*Figure 1: Score Board card for `Privacy Policy` (`Miscellaneous`, 1-star).*

2. While logged in (`bender@juice-sh.op`), opened **Account -> Privacy & Security -> Privacy Policy**.

![Account Privacy & Security menu](Evidence/privacy-policy-02-account-menu.png)
*Figure 2: `Account -> Privacy & Security` submenu showing the `Privacy Policy` option.*

3. Clicking **Privacy Policy** loaded the Privacy Policy page, triggered confetti, and displayed the green completion banner for **Privacy Policy**.

![Privacy Policy challenge solved](Evidence/privacy-policy-03-solved.png)
*Figure 3: Privacy Policy page displaying the green completion banner `You successfully solved a challenge: Privacy Policy (Read our privacy policy.)`.*

## Result / Status

- **Completed** — Directly evidenced by the green completion banner in `Evidence/privacy-policy-03-solved.png`.

## Key Learning

Reviewing an application's privacy and security settings pages helps map user-facing data handling features (such as data export, erasure, 2FA, and last login IP).

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Keep privacy policies accurate, accessible, and aligned with actual data collection and retention behavior.
