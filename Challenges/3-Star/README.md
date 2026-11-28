# 3-Star Challenges (2 / 51 Completed)

All 2 completed 3-star challenges from my local OWASP Juice Shop (`v20.3.0`) lab are documented below.

---

## 1. Login Jim

**Objective:** Log in with Jim's user account (`jim@juice-sh.op`).

1. On the **Login** page (`/#/login`), enter `jim@juice-sh.op` with a dummy password (`123123`) and intercept `POST /rest/user/login` in Burp Suite.

![Burp intercepting Jim login](Login-Jim/Evidence/login-jim-03-burp-intercept.png)
*Intercepted `POST /rest/user/login` request for `jim@juice-sh.op`.*

2. Modify the JSON body to `"email":"jim@juice-sh.op'--"` and send it. The `--` comments out the rest of the SQL query (skipping the password check), returning `200 OK` with a JWT for `jim@juice-sh.op`.

![Burp SQLi response for Jim](Login-Jim/Evidence/login-jim-04-burp-sqli-response.png)
*SQL injection payload `"email":"jim@juice-sh.op'--"` returning `200 OK` for Jim.*

3. In the browser, the Account menu confirms `jim@juice-sh.op` is logged in and **Login Jim** is solved.

![Login Jim solved](Login-Jim/Evidence/login-jim-05-solved.png)
*Logged in as `jim@juice-sh.op` with the `Login Jim` completion banner.*

**Takeaway:** Knowing a target user's email lets an attacker use SQL comment injection (`'--`) to log straight into that specific account if the query isn't parameterized.

---

## 2. Login Bender

**Objective:** Log in with Bender's user account (`bender@juice-sh.op`).

1. On the **Login** page (`/#/login`), use the same SQL comment-injection pattern (`bender@juice-sh.op'--` with any dummy password like `123123`, either directly in the login request or via Burp Suite) to bypass the password check for Bender's account.
2. Submitting the injected login authenticates as `bender@juice-sh.op` and solves **Login Bender**.

![Login Bender solved](Login-Bender/Evidence/login-bender-02-solved.png)
*`Login Bender` completion banner on the Login page.*

**Takeaway:** Any unparameterized login query exposes every user account to the same targeted bypass.
