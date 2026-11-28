# 2-Star Challenges (3 / 29 Completed)

All 3 completed 2-star challenges from my local OWASP Juice Shop (`v20.3.0`) lab are documented below.

---

## 1. Login Admin

**Objective:** Log in with the administrator's user account (`admin@juice-sh.op`).

1. On the **Login** page (`/#/login`), enter `admin` with a dummy password (`123123`) and intercept `POST /rest/user/login` in Burp Suite.

![Burp intercepting admin login](Login-Admin/Evidence/login-admin-03-burp-intercept.png)
*Intercepted `POST /rest/user/login` request in Burp Suite.*

2. Modify the JSON body to `"email":"admin'or 1=1--"` and send the request. Because the backend builds the SQL query using raw string concatenation, `or 1=1--` makes the condition true and comments out the password check, returning `200 OK` with a JWT token for `admin@juice-sh.op`.

![Burp SQLi request and 200 OK response](Login-Admin/Evidence/login-admin-05-burp-sqli-response.png)
*SQL injection payload `"email":"admin'or 1=1--"` returning `200 OK` and an admin JWT.*

3. In the browser, the Account menu confirms you're logged in as `admin@juice-sh.op` and **Login Admin** is solved.

![Login Admin solved](Login-Admin/Evidence/login-admin-06-solved.png)
*Logged in as `admin@juice-sh.op` with the `Login Admin` completion banner.*

**Takeaway:** Never build SQL queries by concatenating user input. Always use parameterized queries / prepared statements.

---

## 2. Admin Section

**Objective:** Access the administration section of the store.

1. While logged in as `admin@juice-sh.op`, navigate directly to `http://localhost:3000/#/administration`.
2. The **Administration** page loads (showing `Registered Users` and `Customer Feedback`) and **Admin Section** is solved.

![Admin Section solved](Admin-Section/Evidence/admin-section-02-solved.png)
*`/#/administration` loaded with the `Admin Section` completion banner.*

**Takeaway:** Predictable admin routes should be protected by strict server-side role checks and strong admin authentication.

---

## 3. Five-Star Feedback

**Objective:** Get rid of all 5-star customer feedback.

1. On the **Administration** page (`/#/administration`), find the 5-star feedback entry under **Customer Feedback** (`#1` in the `Admin Section` screenshot above) and click its trash-can delete icon.
2. Deleting the 5-star feedback removes it from the list and solves **Five-Star Feedback**.

![Five-Star Feedback solved](Five-Star-Feedback/Evidence/five-star-feedback-02-solved.png)
*5-star feedback `#1` removed and `Five-Star Feedback` solved.*

**Takeaway:** Administrative delete endpoints must enforce server-side authorization and audit logging.
