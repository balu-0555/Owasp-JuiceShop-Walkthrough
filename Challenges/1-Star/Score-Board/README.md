# Score Board

- **Difficulty:** 1-Star
- **Category:** Score Board / Security through Obscurity *(not shown on an individual card; evidenced by the Score Board 1-star counter `1/27`)*
- **Status:** Completed

## Objective

Find the carefully hidden `'Score Board'` page.

## Relevant Security Concept

Security through obscurity: relying on an unlinked or hidden client-side route (`/#/score-board`) rather than enforcing access controls or authentication.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. *(Intermediate navigation step not captured in a separate screenshot)*: From the OWASP Juice Shop storefront (`http://localhost:3000/#/`), navigate directly in the browser address bar to `http://localhost:3000/#/score-board`.
2. Navigating to `localhost:3000/#/score-board` opens the hidden Score Board page, triggers the celebratory confetti animation, and displays the green challenge completion banner for **Score Board**. The overview panel shows `1/186` Challenges Solved and `1/27` under the 1-star difficulty column.

![Score Board challenge solved](Evidence/score-board-01-solved.png)
*Figure 1: `localhost:3000/#/score-board` loaded in the browser with the green completion banner `You successfully solved a challenge: Score Board (Find the carefully hidden 'Score Board' page.)` and `1/27` 1-star challenges solved.*

## Result / Status

- **Completed** — Directly evidenced by the green challenge-solved banner and `1/186` (`1/27` 1-star) Score Board counter in `Evidence/score-board-01-solved.png`.

## Key Learning

Hidden routes in single-page applications (SPAs) are not protected simply by omitting them from the navigation menu; once discovered (via guessing, client-side bundle inspection, or URL enumeration), they are directly accessible.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Do not rely on hidden URLs for sensitive functionality; enforce server-side authentication and authorization checks on any protected route or API endpoint.
