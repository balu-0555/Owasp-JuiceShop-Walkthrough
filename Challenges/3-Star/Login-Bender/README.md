# Login Bender

- **Difficulty:** 3-Star
- **Category:** Injection
- **Status:** Completed

## Objective

Log in with Bender's user account.

## Relevant Security Concept

SQL Injection (SQLi) in authentication targeting a specific user email (`bender@juice-sh.op`) to bypass password verification.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Web browser *(Burp Suite interception/SQLi step not captured in a separate screenshot)*.

## Evidence-Based Walkthrough

1. Located the **Login Bender** challenge on the Score Board under `Injection` (3-star).

![Login Bender Score Board card](Evidence/login-bender-01-card.png)
*Figure 1: Score Board card for `Login Bender` (`Injection`, 3-star).*

2. *(Intermediate login/injection step not captured in a separate screenshot)*: On the **Login** form (`/#/login`), enter `bender@juice-sh.op` with a dummy password (`123123`) and either inject `bender@juice-sh.op'--` directly or intercept `POST /rest/user/login` in Burp Suite and modify `"email"` to `"bender@juice-sh.op'--"` (the same SQLi technique evidenced in [Login Jim](../Login-Jim/README.md)), then forward the request.
3. The browser displayed the green completion banner for **Login Bender** on the Login page (`bender@juice-sh.op` and `123123` visible in the form).

![Login Bender challenge solved](Evidence/login-bender-02-solved.png)
*Figure 2: Login page displaying the green completion banner `You successfully solved a challenge: Login Bender (Log in with Bender's user account.)`.*

## Result / Status

- **Completed** — Directly evidenced by the green completion banner in `Evidence/login-bender-02-solved.png`. *(Note: the intermediate HTTP request/payload screenshot was not included in the source batch; the text step above explains the standard `email'--` technique demonstrated in Login Jim).*

## Key Learning

Repeating the targeted SQL comment-injection pattern (`<target-email>'--`) against another known account (`bender@juice-sh.op`) demonstrates that the underlying authentication query vulnerability affects all user accounts equally.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Parameterize all database queries in the authentication layer and enforce account-level protections consistently.
