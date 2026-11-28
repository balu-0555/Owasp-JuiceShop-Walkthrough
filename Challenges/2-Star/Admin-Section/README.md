# Admin Section

- **Difficulty:** 2-Star
- **Category:** Broken Access Control
- **Status:** Completed

## Objective

Access the administration section of the store.

## Relevant Security Concept

Broken Access Control / Exposed Administrative Route: accessing the `/#/administration` page (while authenticated as `admin@juice-sh.op`) exposes registered user lists and customer feedback management controls.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **Admin Section** challenge on the Score Board under `Broken Access Control` (2-star).

![Admin Section Score Board card](Evidence/admin-section-01-card.png)
*Figure 1: Score Board card for `Admin Section` (`Broken Access Control`, 2-star).*

2. *(Intermediate navigation step not captured in a separate screenshot)*: While logged in as `admin@juice-sh.op` (from [Login Admin](../Login-Admin/README.md)), navigate directly in the browser address bar to `http://localhost:3000/#/administration`.
3. Loading `localhost:3000/#/administration` displayed the **Administration** panel (`Registered Users` and `Customer Feedback` sections) along with the green completion banner for **Admin Section**.

![Admin Section challenge solved](Evidence/admin-section-02-solved.png)
*Figure 2: `localhost:3000/#/administration` loaded in the browser with the green completion banner `You successfully solved a challenge: Admin Section`.*

## Result / Status

- **Completed** — Directly evidenced by the rendered Administration page and green completion banner in `Evidence/admin-section-02-solved.png`.

## Key Learning

Administrative panels reachable via predictable client-side routes (`/#/administration`) become immediately accessible once an attacker obtains an admin session or if role checks are missing.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Enforce strict server-side role-based access control (RBAC) on all administrative APIs, and require strong authentication (such as MFA) for administrative accounts.
