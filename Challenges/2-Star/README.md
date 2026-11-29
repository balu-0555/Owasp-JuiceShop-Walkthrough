# 2-Star Challenges (9 / 29 Completed)

All 9 completed 2-star challenges from my local OWASP Juice Shop (`v20.3.0`) lab are documented below.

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

---

## 4. Reflected XSS

**Objective:** Perform a reflected XSS attack with `<iframe src="javascript:alert(\`xss\`)">`.

1. While logged in, go to **Account -> Orders & Payment -> Order History** and click **Track Order** on an order to open the `/#/track-result?id=...` page.

![Order History Track Order](Reflected-XSS/Evidence/reflected-xss-01-order-history.png)
*`Order History` page with the `Track Order` button.*

2. In the browser address bar, replace the `id` query parameter with `<iframe src="javascript:alert(\`xss\`)">` (`localhost:3000/#/track-result?id=<iframe src="javascript:alert(\`xss\`)">`).

![Track Order URL with XSS payload](Reflected-XSS/Evidence/reflected-xss-02-track-order-payload.png)
*XSS payload placed in the `id` parameter of `/#/track-result`.*

3. Because Angular hash routes don't always trigger a full reload on parameter edits, run `location.reload()` in DevTools Console so the page re-renders the `id` parameter and executes the alert.

![Reloading in DevTools Console](Reflected-XSS/Evidence/reflected-xss-03-console-reload.png)
*Running `location.reload()` in DevTools Console to trigger the payload.*

**Takeaway:** Any URL parameter reflected into the DOM must be sanitized or safely bound as text, never rendered as raw HTML.

---

## 5. Exposed Credentials

**Objective:** Find hardcoded testing account credentials in client-side code and log in with them.

1. Open DevTools (`Sources`), inspect `main.js`, and search for `testing`. It reveals hardcoded credentials (`testing@juice-sh.op` / `IamUsedForTesting`) right next to the Google OAuth client ID.

![Hardcoded credentials in main.js](Exposed-Credentials/Evidence/exposed-credentials-01-main-js.png)
*Hardcoded testing username and password found in `main.js`.*

2. Go to **Login** (`/#/login`), sign in with `testing@juice-sh.op` and `IamUsedForTesting`, and **Exposed Credentials** is solved.

![Exposed Credentials solved](Exposed-Credentials/Evidence/exposed-credentials-02-solved.png)
*Logged in as `testing@juice-sh.op` with the `Exposed Credentials` completion banner.*

**Takeaway:** Never hardcode credentials, test accounts, or secrets in client-side JavaScript bundles.

---

## 6. Password Strength

**Objective:** Log in with the administrator's credentials without changing them or using SQL injection.

1. Grab a common-password wordlist (`Pwdb_top-1000.txt` from `danielmiessler/SecLists`).

![SecLists Pwdb_top-1000.txt](Password-Strength/Evidence/password-strength-01-seclists-wordlist.png)
*`Pwdb_top-1000.txt` wordlist from SecLists.*

2. Intercept a login attempt for `admin@juice-sh.op` (`POST /rest/user/login`) in Burp Suite and send it to **Intruder** (`Sniper` attack). Mark `"password":"§password§"` and load the 1,000 passwords.

![Burp Intruder Sniper setup](Password-Strength/Evidence/password-strength-02-burp-intruder.png)
*Burp Intruder configured against `POST /rest/user/login` with 1,000 password payloads.*

3. Start the attack. The request with `"password":"admin123"` returns `200 OK` with a JWT token for `admin@juice-sh.op`.

![Burp Intruder success on admin123](Password-Strength/Evidence/password-strength-03-intruder-success.png)
*Intruder result showing `admin123` returning `200 OK` and a valid JWT.*

4. Log in with `admin@juice-sh.op` / `admin123` (or forward the login) to solve **Password Strength**.

![Password Strength solved](Password-Strength/Evidence/password-strength-04-solved.png)
*`Password Strength` challenge solved.*

**Takeaway:** Enforce strong password policies and rate-limiting / account lockout on login endpoints to prevent brute-force attacks.

---

## 7. View Basket

**Objective:** View another user's shopping basket (IDOR).

1. Add an item to your basket and intercept the basket request in Burp Suite: `GET /rest/basket/1 HTTP/1.1` (with your `Authorization: Bearer ...` header).

![Intercepted GET /rest/basket/1](View-Basket/Evidence/view-basket-01-burp-request.png)
*Intercepted `GET /rest/basket/1` request in Burp Suite.*

2. Change the basket ID in the URL from `1` to `2` (or a higher number like `3`) and forward the request.
3. The server returns the other user's basket without checking ownership, solving **View Basket**.

![View Basket solved](View-Basket/Evidence/view-basket-02-solved.png)
*`View Basket` challenge solved.*

**Takeaway:** Always verify on the server that the authenticated user owns the requested resource ID (preventing Insecure Direct Object References / IDOR).

---

## 8. Deprecated Interface

**Objective:** Use a deprecated B2B interface that was not properly shut down.

1. Open the **Complaint** page (`/#/complain`) and inspect the file upload `<input>` in DevTools (`Elements`). Its `accept` attribute is `.pdf,.zip`, but the `aria-label` hints that it also used to accept an `XML B2B order file`.

![Complaint file input in DevTools](Deprecated-Interface/Evidence/deprecated-interface-01-devtools-input.png)
*File input `accept=".pdf,.zip"` and `aria-label` referencing `XML B2B order file`.*

2. Create a small XML file (`test.xml`), bypass the client-side `accept=".pdf,.zip"` filter in the file picker (or select All Files) to upload `test.xml`, enter a message, and submit.

![test.xml file prepared](Deprecated-Interface/Evidence/deprecated-interface-02-test-xml.png)
*`test.xml` selected for upload.*

3. Submitting the XML file triggers the deprecated B2B parser and solves **Deprecated Interface**.

![Deprecated Interface solved](Deprecated-Interface/Evidence/deprecated-interface-03-solved.png)
*`Deprecated Interface` challenge solved.*

**Takeaway:** `accept` attributes on HTML file inputs only filter the browser file dialog. Remove deprecated server-side parsers and validate file types on the backend.

---

## 9. Empty User Registration

**Objective:** Register a user with an empty email and password.

1. Open the **User Registration** page (`/#/register`), fill out valid-looking values (`test@user.com`, a 6-character password, and a security question/answer) so the **Register** button becomes enabled.

![User Registration form filled](Empty-User-Registration/Evidence/empty-user-reg-01-form.png)
*Registration form filled so client-side validation enables the Register button.*

2. Intercept the registration `POST` request in Burp Suite.

![Intercepted registration JSON in Burp](Empty-User-Registration/Evidence/empty-user-reg-02-burp-request.png)
*Intercepted registration JSON body before clearing `email`, `password`, and `passwordRepeat`.*

3. Replace `"email"`, `"password"`, and `"passwordRepeat"` with empty strings (`""`) and forward the request.
4. The server registers the empty user and solves **Empty User Registration**.

![Empty User Registration solved](Empty-User-Registration/Evidence/empty-user-reg-03-solved.png)
*`Empty User Registration` challenge solved.*

**Takeaway:** Never rely solely on frontend form validation; enforce non-empty, format, and password-length checks on the backend API.
