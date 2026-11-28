# Login Admin

- **Difficulty:** 2-Star
- **Category:** Injection
- **Status:** Completed

## Objective

Log in with the administrator's user account.

## Relevant Security Concept

SQL Injection (SQLi) in authentication: injecting SQL syntax (`admin'or 1=1--`) into the `email` parameter of `POST /rest/user/login` alters the backend query logic so it evaluates to true and logs in as the first matching user (`admin@juice-sh.op`) without knowing the password.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Web browser, Burp Suite Community Edition `v2026.9` (`Proxy -> Intercept` and `Request`/`Response` editor).

## Evidence-Based Walkthrough

1. Located the **Login Admin** challenge on the Score Board under `Injection` (2-star).

![Login Admin Score Board card](Evidence/login-admin-01-card.png)
*Figure 1: Score Board card for `Login Admin` (`Injection`, 2-star).*

2. On the **Login** form, entered `admin` in **Email\*** and a dummy password `123123` in **Password\***.

![Login form with admin credentials](Evidence/login-admin-02-login-form.png)
*Figure 2: Login form populated with `admin` and dummy password `123123`.*

3. Clicked **Log in** with Burp Suite `Intercept on`, capturing `POST http://localhost:3000/rest/user/login` (`{"email":"admin","password":"123123"}`).

![Burp Suite intercepting POST /rest/user/login](Evidence/login-admin-03-burp-intercept.png)
*Figure 3: Burp Suite `Proxy -> Intercept` capturing `POST /rest/user/login`.*

4. Inspected the full `POST /rest/user/login HTTP/1.1` request in the Burp Suite Request editor.

![Burp Suite Request editor before SQLi](Evidence/login-admin-04-burp-request.png)
*Figure 4: Full `POST /rest/user/login` request before modifying the `email` field.*

5. Modified the JSON body to `"email":"admin'or 1=1--"` (keeping `"password":"123123"`) and sent the request. The server responded with `HTTP/1.1 200 OK` and an `authentication` JSON object containing a JWT token, `"bid":1`, and `"umail":"admin@juice-sh.op"`.

![Burp Suite SQLi request and 200 OK response](Evidence/login-admin-05-burp-sqli-response.png)
*Figure 5: Burp Suite Request/Response panes showing `"email":"admin'or 1=1--"` returning `200 OK` for `admin@juice-sh.op`.*

6. In the browser, the Account menu confirmed login as `admin@juice-sh.op` and the green completion banner appeared for **Login Admin**.

![Login Admin challenge solved](Evidence/login-admin-06-solved.png)
*Figure 6: Juice Shop UI showing `admin@juice-sh.op` in the Account menu and the green completion banner `You successfully solved a challenge: Login Admin`.*

## Result / Status

- **Completed** — Directly evidenced by the `200 OK` authentication response (`Evidence/login-admin-05-burp-sqli-response.png`), logged-in `admin@juice-sh.op` session, and green completion banner (`Evidence/login-admin-06-solved.png`).

## Key Learning

Unsanitized string concatenation in SQL login queries allows an attacker to inject boolean conditions (`or 1=1`) and comment delimiters (`--`) to bypass password verification entirely.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Always use parameterized queries / prepared statements (or safe ORM bindings) for authentication queries, and never concatenate user input directly into SQL strings.
