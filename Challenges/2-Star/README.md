# 2-Star Challenges (17 / 19 Hacking Challenges Completed)

My walkthroughs for the 17 2-star challenges I solved in my local OWASP Juice Shop (`v20.3.0`) lab.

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

---

## 10. Login MC SafeSearch

![Login MC SafeSearch card](Login-MC-SafeSearch/Evidence/login-mc-safesearch-01-card.png)

1. I opened the **Juice Shop "Permafrost" 2020 Edition** product and checked its reviews, which showed a review from `mc.safesearch@juice-sh.op`.

![Permafrost product modal](Login-MC-SafeSearch/Evidence/login-mc-safesearch-02-product-modal.png)
![MC SafeSearch review](Login-MC-SafeSearch/Evidence/login-mc-safesearch-03-review.png)

2. Searching for MC SafeSearch turned up the *Protect Ya Passwordz* music video on IMVDb (`https://imvdb.com/video/mc-safesearch/protect-ya-passwordz`). Watching the video at `0:38` gave away the clue: *"mine's my dog mr."*, referring to `Mr. N00dles`.

![IMVDb page for Protect Ya Passwordz](Login-MC-SafeSearch/Evidence/login-mc-safesearch-04-imvdb.png)
![Video captions clue](Login-MC-SafeSearch/Evidence/login-mc-safesearch-05-video-clue.png)

3. Trying `mr.noodle` on the login form failed, so I tested `Mr. N00dles` in Burp Repeater against `POST /rest/user/login`, which returned `200 OK` and solved **Login MC SafeSearch**.

![Failed login attempt](Login-MC-SafeSearch/Evidence/login-mc-safesearch-06-login-attempt.png)
![Burp login with Mr. N00dles](Login-MC-SafeSearch/Evidence/login-mc-safesearch-07-burp-login.png)
![Login MC SafeSearch solved](Login-MC-SafeSearch/Evidence/login-mc-safesearch-08-solved.png)

---

## 11. Meta Geo Stalking

![Meta Geo Stalking card](Meta-Geo-Stalking/Evidence/meta-geo-stalking-01-card.png)

1. On the **Photo Wall**, John (`© j0hNny`) had uploaded a forest hiking photo (`"I love going hiking here..."`).

![John's hiking photo](Meta-Geo-Stalking/Evidence/meta-geo-stalking-02-photo-wall.png)

2. I downloaded the image (`favorite-hiking-place.png`) and ran `exiftool favorite-hiking-place.png`, which still had the GPS coordinates in its EXIF metadata: `36 deg 57' 31.38" N, 84 deg 20' 53.58" W`.

![Exiftool GPS coordinates](Meta-Geo-Stalking/Evidence/meta-geo-stalking-03-exiftool.png)

3. Searching those coordinates on Google pointed to **Daniel Boone National Forest** in Kentucky.

![Google lookup for GPS coordinates](Meta-Geo-Stalking/Evidence/meta-geo-stalking-04-gps-lookup.png)

4. I used `Daniel Boone National Forest` as the security question answer on `/#/forgot-password` for `john@juice-sh.op` and reset his password, solving **Meta Geo Stalking**.

![Forgot password form for John](Meta-Geo-Stalking/Evidence/meta-geo-stalking-05-forgot-password.png)
![Meta Geo Stalking solved](Meta-Geo-Stalking/Evidence/meta-geo-stalking-06-solved.png)

---

## 12. Misplaced IaC Files

![Misplaced IaC Files card](Misplaced-IaC-Files/Evidence/misplaced-iac-01-card.png)

1. I ran `ffuf` against `http://localhost:3000/FUZZ` using `directory-list-2.3-medium.txt` (`-fs 9984`), which discovered `/infrastructure`.

![ffuf directory scan](Misplaced-IaC-Files/Evidence/misplaced-iac-02-ffuf.png)

2. Opening `http://localhost:3000/infrastructure` in the browser showed a directory listing with `terraform/`, `docker-compose.yml`, and `Dockerfile`.

![/infrastructure directory listing](Misplaced-IaC-Files/Evidence/misplaced-iac-03-infrastructure-dir.png)

3. Opening `http://localhost:3000/infrastructure/terraform/variables.tf` displayed the Terraform config and solved **Misplaced IaC Files**.

![Terraform variables.tf](Misplaced-IaC-Files/Evidence/misplaced-iac-04-variables-tf.png)
![Misplaced IaC Files solved](Misplaced-IaC-Files/Evidence/misplaced-iac-05-solved.png)

---

## 13. NFT Takeover

![NFT Takeover card](NFT-Takeover/Evidence/nft-takeover-01-card.png)

1. On **About Us**, the **Customer Feedback** carousel had a 1-star review leaking the `/juicy-nft` route along with a 12-word BIP39 mnemonic phrase (`"purpose betray marriage blame crunch monitor spin slide donate sport lift clutch"`).

![About Us page](NFT-Takeover/Evidence/nft-takeover-02-about-us.png)
![Feedback leaking mnemonic](NFT-Takeover/Evidence/nft-takeover-03-feedback-mnemonic.png)

2. I pasted that 12-word mnemonic into a **BIP39 Mnemonic Code Converter** (with `ETH - Ethereum`) and grabbed the derived private key for the first address (`m/44'/60'/0'/0/0`).

![BIP39 Mnemonic Code Converter](NFT-Takeover/Evidence/nft-takeover-04-bip39-converter.png)
![Derived Ethereum private key](NFT-Takeover/Evidence/nft-takeover-05-private-key.png)

3. I went to `http://localhost:3000/#/juicy-nft`, pasted the private key, and clicked **Authenticate**, which took over the SBT wallet and solved **NFT Takeover**.

![Juicy Chatbot SBT login](NFT-Takeover/Evidence/nft-takeover-06-juicy-nft-auth.png)
![NFT Takeover solved](NFT-Takeover/Evidence/nft-takeover-07-solved.png)

---

## 14. Password Hash Leak

![Password Hash Leak card](Password-Hash-Leak/Evidence/password-hash-leak-01-card.png)

1. While logged in as `admin@juice-sh.op`, I checked the **User Profile** page and Network tab, then visited `http://localhost:3000/rest/user/whoami`.

![User profile and Network tab](Password-Hash-Leak/Evidence/password-hash-leak-02-profile-network.png)
![/rest/user/whoami response](Password-Hash-Leak/Evidence/password-hash-leak-03-whoami.png)

2. Testing `localhost:3000/rest/user/whoami?callback=leak` showed the endpoint accepts query parameters (JSONP), and requesting `localhost:3000/rest/user/whoami?fields=password` returned the MD5 password hash (`0192023a7bbd73250516f069df18b500`), solving **Password Hash Leak**.

![JSONP callback test](Password-Hash-Leak/Evidence/password-hash-leak-04-whoami-callback.png)
![?fields=password hash leak](Password-Hash-Leak/Evidence/password-hash-leak-05-fields-password.png)
![Password Hash Leak solved](Password-Hash-Leak/Evidence/password-hash-leak-06-solved.png)

---

## 15. Security Policy

![Security Policy card](Security-Policy/Evidence/security-policy-01-card.png)

I opened `http://localhost:3000/security.txt` in the browser to read the site's `security.txt` policy, which solved **Security Policy**.

![security.txt contents](Security-Policy/Evidence/security-policy-02-security-txt.png)
![Security Policy solved](Security-Policy/Evidence/security-policy-03-solved.png)

---

## 16. Visual Geo Stalking

![Visual Geo Stalking card](Visual-Geo-Stalking/Evidence/visual-geo-stalking-01-card.png)

1. On the **Photo Wall**, Emma (`© E=ma²`) had uploaded a photo of a white neoclassical building captioned `"My old workplace..."`.

![Emma's Photo Wall upload](Visual-Geo-Stalking/Evidence/visual-geo-stalking-02-photo-wall.png)

2. Running `exiftool emma.jpg` showed no GPS coordinates in the metadata, so I used a visual/reverse-image search to identify the building as **Kenaupark 23 in Haarlem, Netherlands**, where **ITsec** is located.

![Exiftool on emma.jpg](Visual-Geo-Stalking/Evidence/visual-geo-stalking-03-exiftool.png)
![OSINT lookup identifying Kenaupark 23](Visual-Geo-Stalking/Evidence/visual-geo-stalking-04-osint-lookup.png)

3. Using `ITsec` as the security question answer on `/#/forgot-password` reset Emma's password and solved **Visual Geo Stalking**.

![Visual Geo Stalking solved](Visual-Geo-Stalking/Evidence/visual-geo-stalking-05-solved.png)

---

## 17. Weird Crypto

![Weird Crypto card](Weird-Crypto/Evidence/weird-crypto-01-card.png)

In **Customer Feedback** (`/#/contact`), I submitted a comment telling the shop `"You should stop using MD5 for password hashing."` (based on the MD5 hash seen earlier), solved the CAPTCHA (`-2`), and hit **Submit**, which solved **Weird Crypto**.

![Customer Feedback mentioning MD5](Weird-Crypto/Evidence/weird-crypto-02-feedback-md5.png)
![Weird Crypto solved](Weird-Crypto/Evidence/weird-crypto-03-solved.png)
