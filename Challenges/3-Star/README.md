# 3-Star Challenges (2 / 27 Hacking Challenges Completed)

My walkthroughs for the 2 3-star challenges I solved in my local OWASP Juice Shop (`v20.3.0`) lab.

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
