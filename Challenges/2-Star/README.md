# 2-Star Challenges (9 / 19 Hacking Challenges Completed)

My walkthroughs for the 9 2-star challenges I solved in my local OWASP Juice Shop (`v20.3.0`) lab.

---

## 1. Login Admin

![Login Admin card](Login-Admin/Evidence/login-admin-01-card.png)

1. On the **Login** page (`/#/login`), I entered `admin` with a dummy password (`123123`) and turned on Burp Suite intercept.

![Login form with admin](Login-Admin/Evidence/login-admin-02-login-form.png)

2. Burp caught `POST /rest/user/login`.

![Burp intercepting admin login](Login-Admin/Evidence/login-admin-03-burp-intercept.png)

3. I changed the email in the JSON body to `"email":"admin'or 1=1--"` and sent it. Since the backend query isn't parameterized, `or 1=1--` bypasses the password check and returns `200 OK` with a JWT for `admin@juice-sh.op`.

![Burp SQLi request and 200 OK response](Login-Admin/Evidence/login-admin-05-burp-sqli-response.png)

4. Back in the browser, I was logged in as `admin@juice-sh.op` and **Login Admin** was solved.

![Login Admin solved](Login-Admin/Evidence/login-admin-06-solved.png)

---

## 2. Admin Section

![Admin Section card](Admin-Section/Evidence/admin-section-01-card.png)

While logged in as `admin@juice-sh.op`, I went straight to `http://localhost:3000/#/administration`. The **Administration** page opened (showing registered users and customer feedback) and solved **Admin Section**.

![Admin Section solved](Admin-Section/Evidence/admin-section-02-solved.png)

---

## 3. Five-Star Feedback

![Five-Star Feedback card](Five-Star-Feedback/Evidence/five-star-feedback-01-card.png)

On the **Administration** page (`/#/administration`), I found the 5-star feedback entry (`#1`, visible in the `Admin Section` screenshot above) and clicked the trash-can icon to delete it. Removing it solved **Five-Star Feedback**.

![Five-Star Feedback solved](Five-Star-Feedback/Evidence/five-star-feedback-02-solved.png)

---

## 4. Reflected XSS

![Reflected XSS card](Reflected-XSS/Evidence/reflected-xss-00-card.png)

1. While logged in, I opened **Account -> Orders & Payment -> Order History**.

![Orders & Payment menu](Reflected-XSS/Evidence/reflected-xss-00b-orders-menu.png)

2. In **Order History**, I clicked **Track Order** on an order to open `/#/track-result?id=...`.

![Order History Track Order](Reflected-XSS/Evidence/reflected-xss-01-order-history.png)

3. In the browser address bar, I replaced the `id` parameter with `<iframe src="javascript:alert(\`xss\`)">` (`localhost:3000/#/track-result?id=<iframe src="javascript:alert(\`xss\`)">`).

![Track Order URL with XSS payload](Reflected-XSS/Evidence/reflected-xss-02-track-order-payload.png)

4. Because Angular hash routes don't always re-render when you only change the query string, I ran `location.reload()` in DevTools Console to reload the page and trigger the XSS payload.

![Reloading in DevTools Console](Reflected-XSS/Evidence/reflected-xss-03-console-reload.png)

---

## 5. Exposed Credentials

![Exposed Credentials card](Exposed-Credentials/Evidence/exposed-credentials-00-card.png)

1. From the **Account -> Login** page, I opened DevTools (`Sources`) to inspect `main.js`.

![Account Login menu](Exposed-Credentials/Evidence/exposed-credentials-00a-account-login.png)
![DevTools Sources main.js](Exposed-Credentials/Evidence/exposed-credentials-00b-sources.png)

2. Searching for `testing` in `main.js` turned up hardcoded credentials right in the frontend bundle: `testing@juice-sh.op` and `IamUsedForTesting`.

![Hardcoded credentials in main.js](Exposed-Credentials/Evidence/exposed-credentials-01-main-js.png)

3. I entered those credentials into the **Login** form and logged in, solving **Exposed Credentials**.

![Login form with testing credentials](Exposed-Credentials/Evidence/exposed-credentials-01b-login-form.png)
![Exposed Credentials solved](Exposed-Credentials/Evidence/exposed-credentials-02-solved.png)

---

## 6. Password Strength

![Password Strength card](Password-Strength/Evidence/password-strength-00-card.png)

1. I entered `admin@juice-sh.op` with a dummy password (`password`) on the **Login** form and intercepted `POST /rest/user/login` in Burp Suite.

![Login form admin@juice-sh.op](Password-Strength/Evidence/password-strength-00b-login-form.png)
![Intercepted login request](Password-Strength/Evidence/password-strength-00c-burp-intercept.png)

2. For the wordlist, I used `Pwdb_top-1000.txt` from `danielmiessler/SecLists` on GitHub.

![SecLists Pwdb_top-1000.txt](Password-Strength/Evidence/password-strength-01-seclists-wordlist.png)

3. I sent the login request to **Burp Intruder** (`Sniper` attack), set the payload position on `"password":"§password§"`, and loaded the 1,000 passwords.

![Burp Intruder Sniper setup](Password-Strength/Evidence/password-strength-02-burp-intruder.png)

4. Running the attack showed `"password":"admin123"` returning `200 OK` with an admin JWT.

![Burp Intruder success on admin123](Password-Strength/Evidence/password-strength-03-intruder-success.png)

5. Using that password solved **Password Strength**.

![Password Strength solved](Password-Strength/Evidence/password-strength-04-solved.png)

---

## 7. View Basket

![View Basket card](View-Basket/Evidence/view-basket-00-card.png)

1. After adding items to my basket (`Your Basket` badge `6`), I intercepted the basket request in Burp Suite (`GET /rest/basket/1 HTTP/1.1`).

![Storefront with basket](View-Basket/Evidence/view-basket-00b-storefront-basket.png)
![Intercepted GET /rest/basket/1](View-Basket/Evidence/view-basket-01-burp-request.png)

2. By changing the basket number to `2` (or any higher number) and forwarding the request, the server returned another user's basket without checking ownership and solved **View Basket**.

![View Basket solved](View-Basket/Evidence/view-basket-02-solved.png)

---

## 8. Deprecated Interface

![Deprecated Interface card](Deprecated-Interface/Evidence/deprecated-interface-00-card.png)

1. I opened the **Complaint** page (`/#/complain`) and inspected the file upload input in DevTools (`Elements`). Even though `accept=".pdf,.zip"` only shows PDF/ZIP files in the picker, the `aria-label` mentions `XML B2B order file`.

![Complaint form](Deprecated-Interface/Evidence/deprecated-interface-00b-complaint-form.png)
![Complaint file input in DevTools](Deprecated-Interface/Evidence/deprecated-interface-01-devtools-input.png)

2. I created a small `test.xml` file, uploaded it anyway by bypassing the browser's file filter, typed a complaint message, and hit **Submit**.

![test.xml file prepared](Deprecated-Interface/Evidence/deprecated-interface-02-test-xml.png)

3. The backend still processed the old B2B XML interface and solved **Deprecated Interface**.

![Deprecated Interface solved](Deprecated-Interface/Evidence/deprecated-interface-03-solved.png)

---

## 9. Empty User Registration

![Empty User Registration card](Empty-User-Registration/Evidence/empty-user-reg-00-card.png)

1. On the **User Registration** page (`/#/register`), I filled out normal values (`test@user.com`, a 6-character password, and a security question/answer) so the **Register** button would become clickable.

![User Registration form filled](Empty-User-Registration/Evidence/empty-user-reg-01-form.png)

2. I intercepted the registration request in Burp Suite, which showed `"email":"test@user.com"`, `"password":"123123"`, and `"passwordRepeat":"123123"` in the JSON body.

![Intercepted registration JSON in Burp](Empty-User-Registration/Evidence/empty-user-reg-02-burp-request.png)

3. I cleared `"email"`, `"password"`, and `"passwordRepeat"` to empty strings (`""`) and forwarded the request. The server accepted the empty registration and solved **Empty User Registration**.

![Empty User Registration solved](Empty-User-Registration/Evidence/empty-user-reg-03-solved.png)
