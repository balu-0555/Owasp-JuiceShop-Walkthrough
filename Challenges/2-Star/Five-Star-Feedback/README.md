# Five-Star Feedback

- **Difficulty:** 2-Star
- **Category:** Broken Access Control
- **Status:** Completed

## Objective

Get rid of all 5-star customer feedback.

## Relevant Security Concept

Broken Access Control / Administrative Privilege Abuse: using the **Administration** panel's delete controls to remove 5-star customer feedback entries.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **Five-Star Feedback** challenge on the Score Board under `Broken Access Control` (2-star).

![Five-Star Feedback Score Board card](Evidence/five-star-feedback-01-card.png)
*Figure 1: Score Board card for `Five-Star Feedback` (`Broken Access Control`, 2-star).*

2. *(Intermediate deletion step not captured in a separate screenshot)*: On the **Administration** page (`/#/administration`, accessed in [Admin Section](../Admin-Section/README.md)), locate all 5-star entries under **Customer Feedback** (feedback `#1` was visible as 5 stars in `../Admin-Section/Evidence/admin-section-02-solved.png`) and click the trash-can delete icon next to each 5-star feedback entry.
3. Deleting the 5-star feedback (`#1`) removed it from the **Customer Feedback** list and triggered the green completion banner for **Five-Star Feedback**.

![Five-Star Feedback challenge solved](Evidence/five-star-feedback-02-solved.png)
*Figure 2: Administration page with 5-star feedback `#1` removed and the green completion banner `You successfully solved a challenge: Five-Star Feedback`.*

## Result / Status

- **Completed** — Directly evidenced by the removal of `#1` and the green completion banner in `Evidence/five-star-feedback-02-solved.png`.

## Key Learning

Once administrative access is obtained (or if feedback deletion endpoints lack authorization checks), an attacker can tamper with or delete customer records and reviews.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Protect administrative modification/deletion endpoints with server-side RBAC, audit logging, and CSRF/re-authentication controls where appropriate.
