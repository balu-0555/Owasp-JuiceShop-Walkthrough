# 3-Star Challenges (10 / 27 Hacking Challenges Completed)

My walkthroughs for the 10 3-star challenges I solved in my local OWASP Juice Shop (`v20.3.0`) lab.

---

## 1. Login Jim

![Login Jim card](Login-Jim/Evidence/login-jim-01-card.png)

1. On the **Login** page (`/#/login`), I entered Jim's email (`jim@juice-sh.op`) with a dummy password (`123123`) and turned on Burp intercept.

![Login form with Jim](Login-Jim/Evidence/login-jim-02-login-form.png)

2. Burp caught `POST /rest/user/login`.

![Burp intercepting Jim login](Login-Jim/Evidence/login-jim-03-burp-intercept.png)

3. I appended `'--` to the email (`"email":"jim@juice-sh.op'--"`) so the `--` comments out the password check in the SQL query. The server returned `200 OK` with Jim's JWT.

![Burp SQLi response for Jim](Login-Jim/Evidence/login-jim-04-burp-sqli-response.png)

4. Back in the browser, I was logged in as `jim@juice-sh.op` and **Login Jim** was solved.

![Login Jim solved](Login-Jim/Evidence/login-jim-05-solved.png)

---

## 2. Login Bender

![Login Bender card](Login-Bender/Evidence/login-bender-01-card.png)

Using the same SQL comment-injection trick (`bender@juice-sh.op'--` with any dummy password like `123123` on `/#/login` or in Burp Suite) bypassed the password check for Bender's account and solved **Login Bender**.

![Login Bender solved](Login-Bender/Evidence/login-bender-02-solved.png)

---

## 3. API-only XSS

![API-only XSS card](API-only-XSS/Evidence/api-only-xss-01-card.png)

1. Checking `main.js` in DevTools (`Sources`) showed the frontend calls `/api/Products`, and intercepting a product review (`PUT /rest/products/51/reviews`) confirmed I had an active admin Bearer JWT (`role: "admin"` in Burp's JWT decoder).

![API path in main.js](API-only-XSS/Evidence/api-only-xss-02-sources-api.png)
![Product review UI](API-only-XSS/Evidence/api-only-xss-03-product-modal.png)
![Intercepted review request](API-only-XSS/Evidence/api-only-xss-04-burp-intercept.png)
![JWT decoded as admin](API-only-XSS/Evidence/api-only-xss-07-jwt-decode.png)

2. In Burp Repeater, I tested `GET /api/Products/` and `GET /api/Products/1` (`Apple Juice (1000ml)`), which returned the product JSON with `200 OK`.

![GET /api/Products/](API-only-XSS/Evidence/api-only-xss-05-get-products.png)
![GET /api/Products/1](API-only-XSS/Evidence/api-only-xss-06-get-product-1.png)

3. Next, I sent `PUT /api/Products/1 HTTP/1.1` directly from Burp Repeater with `{"description":"<iframe src=\"javascript:alert(\`xss\`)\">"}`. The server updated the product description (`200 OK`) and solved **API-only XSS**.

![PUT /api/Products/1 XSS payload](API-only-XSS/Evidence/api-only-xss-08-put-xss.png)
![API-only XSS solved](API-only-XSS/Evidence/api-only-xss-09-solved.png)

---

## 4. Admin Registration

![Admin Registration card](Admin-Registration/Evidence/admin-registration-01-card.png)

1. On **User Registration** (`/#/register`), I filled in normal details (`fake@user.com`, 6-character password, security question/answer `titanic`) and intercepted `POST /api/Users/` in Burp Suite.

![Registration form filled](Admin-Registration/Evidence/admin-registration-02-form.png)
![Intercepted POST /api/Users/](Admin-Registration/Evidence/admin-registration-03-burp-intercept.png)

2. In Burp Repeater, I added `"role":"admin"` to the JSON body (using a fresh email `fake@user1.com`). The server returned `201 Created` with `"role":"admin"` and solved **Admin Registration**.

![POST /api/Users/ with role admin](Admin-Registration/Evidence/admin-registration-04-role-admin.png)
![Admin Registration solved](Admin-Registration/Evidence/admin-registration-05-solved.png)

---

## 5. Bjoern's Favorite Pet

![Bjoern's Favorite Pet card](Bjoerns-Favorite-Pet/Evidence/bjoerns-pet-01-card.png)

1. Searching for **Bjoern's Favorite Pet** led to Bjorn Kimminich's BeNeLux Day 2018 OWASP talk on YouTube, where he registers `bjoern@owasp.org` live using `"Name of your favorite pet?"` -> **`Zaya`**.

![Google search for Bjoern's Favorite Pet](Bjoerns-Favorite-Pet/Evidence/bjoerns-pet-02-google-search.png)
![YouTube talk showing Zaya](Bjoerns-Favorite-Pet/Evidence/bjoerns-pet-03-youtube-talk.png)

2. Entering `bjoern@owasp.org` and `Zaya` on `/#/forgot-password` reset his password and solved **Bjoern's Favorite Pet**.

![Bjoern's Favorite Pet solved](Bjoerns-Favorite-Pet/Evidence/bjoerns-pet-04-solved.png)

---

## 6. CAPTCHA Bypass

![CAPTCHA Bypass card](CAPTCHA-Bypass/Evidence/captcha-bypass-01-card.png)

1. I filled out **Customer Feedback** (`service is good`, rating `2`, CAPTCHA `7+7+2` = `16`) and captured `POST /api/Feedbacks/` (`captchaId: 0`, `captcha: "16"`), then verified it in Burp Repeater (`201 Created`).

![Customer Feedback form](CAPTCHA-Bypass/Evidence/captcha-bypass-02-form.png)
![Repeater test of POST /api/Feedbacks/](CAPTCHA-Bypass/Evidence/captcha-bypass-03-repeater.png)

2. I sent the request to **Burp Intruder** (`Sniper` attack) using **Null payloads** (`Generate 15` requests) to replay the same solved `captchaId` rapidly within 20 seconds, which solved **CAPTCHA Bypass**.

![Intruder Sniper setup](CAPTCHA-Bypass/Evidence/captcha-bypass-04-intruder-setup.png)
![Intruder results](CAPTCHA-Bypass/Evidence/captcha-bypass-05-intruder-results.png)
![CAPTCHA Bypass solved](CAPTCHA-Bypass/Evidence/captcha-bypass-06-solved.png)

---

## 7. Client-side XSS Protection

![Client-side XSS Protection card](Client-side-XSS-Protection/Evidence/client-xss-01-card.png)

1. On **User Registration** (`/#/register`), I filled in `test@mail.com` with valid details and intercepted the registration `POST` in Burp Suite.

![Registration form filled](Client-side-XSS-Protection/Evidence/client-xss-02-form.png)
![Intercepted registration JSON](Client-side-XSS-Protection/Evidence/client-xss-03-burp-original.png)

2. I replaced `"email":"test@mail.com"` with `"email":"<iframe src=\"javascript:alert(\`xss\`)\">"` in Burp and forwarded it, bypassing the frontend input checks and solving **Client-side XSS Protection**.

![Modified email with XSS payload](Client-side-XSS-Protection/Evidence/client-xss-04-burp-payload.png)
![Client-side XSS Protection solved](Client-side-XSS-Protection/Evidence/client-xss-05-solved.png)

---

## 8. Database Schema

![Database Schema card](Database-Schema/Evidence/database-schema-01-card.png)

1. I captured `GET /rest/products/search?q=` in Burp Repeater and tested `' ))union select * from sqlite_master--`, which returned a `500` `SQLITE_ERROR` confirming SQLite and a column-count mismatch.

![Search request in Burp](Database-Schema/Evidence/database-schema-02-search-req.png)
![SQLite column count error](Database-Schema/Evidence/database-schema-03-column-error.png)

2. Testing `apple')) union select 1,2,3,4,5,6,7,8,9,10 from sqlite_master--` returned `200 OK` (10 columns), so I replaced `1` with `sql` (`apple')) union select sql,2,3,4,5,6,7,8,9,10 from sqlite_master--`) to dump the `CREATE TABLE` definitions and solve **Database Schema**.

![10-column UNION match](Database-Schema/Evidence/database-schema-04-column-count.png)
![Dumping sqlite_master sql column](Database-Schema/Evidence/database-schema-05-sqlite-master.png)
![Database Schema solved](Database-Schema/Evidence/database-schema-06-solved.png)

---

## 9. Forged Feedback

![Forged Feedback card](Forged-Feedback/Evidence/forged-feedback-01-card.png)

1. While logged in as admin, I submitted **Customer Feedback** (`not bad`) and intercepted `POST /api/Feedbacks/` in Burp Suite (`"UserId":1`).

![Customer Feedback form](Forged-Feedback/Evidence/forged-feedback-02-form.png)
![Intercepted feedback with UserId 1](Forged-Feedback/Evidence/forged-feedback-03-burp-original.png)

2. Changing `"UserId":1` to `"UserId":2` and forwarding the request posted the feedback under another user's ID and solved **Forged Feedback**.

![Changed UserId to 2](Forged-Feedback/Evidence/forged-feedback-04-burp-userid-2.png)
![Forged Feedback solved](Forged-Feedback/Evidence/forged-feedback-05-solved.png)

---

## 10. Forged Review

![Forged Review card](Forged-Review/Evidence/forged-review-01-card.png)

1. On **Apple Juice (1000ml)**, I typed a review (`very good`) and intercepted `PUT /rest/products/1/reviews` in Burp Suite (`"author":"admin@juice-sh.op"`).

![Product review modal](Forged-Review/Evidence/forged-review-02-form.png)
![Intercepted review with admin author](Forged-Review/Evidence/forged-review-03-burp-original.png)

2. Changing `"author":"admin@juice-sh.op"` to `"author":"bender@juice-sh.op"` and forwarding the request posted the review as Bender, solving **Forged Review**.

![Changed author to bender@juice-sh.op](Forged-Review/Evidence/forged-review-04-burp-author.png)
