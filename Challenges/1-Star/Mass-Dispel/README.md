# Mass Dispel

- **Difficulty:** 1-Star
- **Category:** Miscellaneous
- **Status:** Completed

## Objective

Close multiple "Challenge solved"-notifications in one go.

## Relevant Security Concept

UI / Notification interaction: when multiple challenge-solved banners are stacked on screen, Juice Shop allows dismissing all open notifications simultaneously (e.g., via `Shift`-clicking the `X` close button on a notification banner).

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **Mass Dispel** challenge on the Score Board under `Miscellaneous` (1-star).

![Mass Dispel Score Board card](Evidence/mass-dispel-01-card.png)
*Figure 1: Score Board card for `Mass Dispel` (`Miscellaneous`, 1-star).*

2. *(Intermediate step not captured in a separate screenshot)*: With at least two challenge-solved notification banners stacked on screen (as seen in the `Web3 Sandbox` screenshot where both `Exposed Metrics` and `Web3 Sandbox` banners were open), hold `Shift` and click the `X` close button on one of the banners to dismiss all notifications in one go.
3. Both stacked notifications closed simultaneously, triggering the green completion banner for **Mass Dispel**.

![Mass Dispel challenge solved](Evidence/mass-dispel-02-solved.png)
*Figure 2: Browser showing the green completion banner `You successfully solved a challenge: Mass Dispel (Close multiple "Challenge solved"-notifications in one go.)`.*

## Result / Status

- **Completed** — Directly evidenced by the green completion banner in `Evidence/mass-dispel-02-solved.png`.

## Key Learning

Hidden or power-user UI behaviors (like `Shift`-clicking to dismiss multiple stacked notifications) can be discovered by testing interactive controls when multiple notifications are present.
