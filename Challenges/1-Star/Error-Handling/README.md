# Error Handling

- **Difficulty:** 1-Star
- **Category:** Security Misconfiguration
- **Status:** Completed

## Objective

Provoke an error that is neither very gracefully nor consistently handled.

## Relevant Security Concept

Improper error handling / unhandled exceptions that leak raw error objects (such as `[object Object]`) or inconsistent error responses when unexpected input is supplied.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Web browser.

## Evidence-Based Walkthrough

1. Located the **Error Handling** challenge on the Score Board under `Security Misconfiguration` (1-star).

![Error Handling Score Board card](Evidence/error-handling-01-card.png)
*Figure 1: Score Board card for `Error Handling` (`Security Misconfiguration`, 1-star).*

2. *(Intermediate navigation step not captured in a separate screenshot)*: Navigate to the **Login** page (`/#/login`), enter a malformed input containing a single quote (`admin'`) in the **Email\*** field and a dummy password (`123123`) in the **Password\*** field, and click **Log in**.
3. Submitting `admin'` triggers an unhandled/inconsistent error displayed as `[object Object]` above the login form and solves the **Error Handling** challenge.

![Error Handling challenge solved](Evidence/error-handling-02-solved.png)
*Figure 2: Login page displaying the `[object Object]` error message after submitting `admin'` and the green completion banner `You successfully solved a challenge: Error Handling`.*

## Result / Status

- **Completed** — Directly evidenced by the green completion banner in `Evidence/error-handling-02-solved.png`.

## Key Learning

Supplying unexpected characters such as a single quote (`'`) in an input field can cause unhandled backend/database errors that surface inconsistently in the UI.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Validate and sanitize user input, use parameterized queries, and catch/normalize all server-side exceptions so the client receives generic, consistent error messages without internal details.
