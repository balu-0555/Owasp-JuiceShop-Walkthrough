# Login Jim

- **Difficulty:** 3-Star
- **Category:** Injection
- **Status:** Completed

## Objective

Log in with Jim's user account.

## Relevant Security Concept

SQL Injection (SQLi) in authentication: appending `'--` to a known user email (`jim@juice-sh.op'--`) comments out the remainder of the SQL login query (including the password check), authenticating as `jim@juice-sh.op` without knowing the password.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Web browser, Burp Suite Community Edition `v2026.9` (`Proxy -> Intercept` and `Request`/`Response` editor).

## Evidence-Based Walkthrough

1. Located the **Login Jim** challenge on the Score Board under `Injection` (3-star).

![Login Jim Score Board card](Evidence/login-jim-01-card.png)
*Figure 1: Score Board card for `Login Jim` (`Injection`, 3-star).*

2. On the **Login** form, entered `jim@juice-sh.op` in **Email\*** and a dummy 6-character password (`123123`) in **Password\***.

![Login form with Jim's email](Evidence/login-jim-02-login-form.png)
*Figure 2: Login form populated with `jim@juice-sh.op`.*

3. Clicked **Log in** with Burp Suite `Intercept on`, capturing `POST http://localhost:3000/rest/user/login` with body `{"email":"jim@juice-sh.op","password":"123123"}`.

![Burp Suite intercepting Jim's login request](Evidence/login-jim-03-burp-intercept.png)
*Figure 3: Burp Suite `Proxy -> Intercept` capturing `POST /rest/user/login` for `jim@juice-sh.op`.*

4. Modified the JSON body to `"email":"jim@juice-sh.op'--"` (keeping `"password":"123123"`) and sent the request. The server responded with `HTTP/1.1 200 OK`, returning an `authentication` JSON object with a JWT token, `"bid":2`, and `"umail":"jim@juice-sh.op"`.

![Burp Suite SQLi request and 200 OK response for Jim](Evidence/login-jim-04-burp-sqli-response.png)
*Figure 4: Burp Suite Request/Response panes showing `"email":"jim@juice-sh.op'--"` returning `200 OK` for `jim@juice-sh.op`.*

5. In the browser, the Account menu confirmed login as `jim@juice-sh.op` and the green completion banner appeared for **Login Jim**.

![Login Jim challenge solved](Evidence/login-jim-05-solved.png)
*Figure 5: Juice Shop UI showing `jim@juice-sh.op` in the Account menu and the green completion banner `You successfully solved a challenge: Login Jim`.*

## Result / Status

- **Completed** — Directly evidenced by the `200 OK` response (`Evidence/login-jim-04-burp-sqli-response.png`), logged-in `jim@juice-sh.op` session, and green completion banner (`Evidence/login-jim-05-solved.png`).

## Key Learning

When a specific user's email address is known (e.g., from the Administration page or product reviews), SQL comment injection (`email'--`) can bypass the password check for that targeted account.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Use parameterized queries / prepared statements for all database lookups so user-supplied quotes and SQL comment tokens (`--`) are treated strictly as literal data.
