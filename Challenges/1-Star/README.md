# 1-Star Challenges (12 / 27 Completed)

All 12 completed 1-star challenges from my local OWASP Juice Shop (`v20.3.0`) lab are documented below.

---

## 1. Score Board

**Objective:** Find the hidden Score Board page.

In Juice Shop, the Score Board isn't linked in the main menu, so you have to find it by guessing common paths or checking the client-side routes.

1. Open the browser and go directly to `http://localhost:3000/#/score-board`.
2. The Score Board loads with confetti and marks the challenge solved (`1/27` under 1-star).

![Score Board solved](Score-Board/Evidence/score-board-01-solved.png)
*Navigating to `/#/score-board` solves the challenge.*

**Takeaway:** Hiding a route from the UI menu doesn't protect it. Anything sensitive needs server-side authentication and access checks.

---

## 2. Error Handling

**Objective:** Provoke an error that is not gracefully or consistently handled.

1. Go to the **Login** page (`/#/login`).
2. Enter a single quote in the **Email** field (`admin'`) with any password (`123123`) and click **Log in**.
3. The backend fails to handle the quote cleanly and displays `[object Object]` above the form, solving the challenge.

![Error Handling solved](Error-Handling/Evidence/error-handling-02-solved.png)
*Submitting `admin'` triggers an unhandled `[object Object]` error.*

**Takeaway:** Unhandled database or backend errors can leak raw objects or stack details. Catch exceptions server-side and return clean, consistent error messages.

---

## 3. Zero Stars

**Objective:** Submit a zero-star customer feedback rating.

The feedback form slider only lets you pick 1 to 5 stars in the browser, so I used Burp Suite to change the rating in the HTTP request.

1. Open **Customer Feedback** (`/#/contact`), write a comment (`zero stars`), pick a rating on the slider (2 stars), and solve the CAPTCHA (`43`).

![Feedback form filled](Zero-Stars/Evidence/zero-stars-03-feedback-form.png)
*Feedback form filled out with a 2-star rating before submitting.*

2. Turn **Intercept on** in Burp Suite and click **Submit**. Burp captures `POST /api/Feedbacks/` with `"rating":2` in the JSON body.

![Burp intercepting feedback POST](Zero-Stars/Evidence/zero-stars-04-burp-intercept.png)
*Intercepted `POST /api/Feedbacks/` request showing `"rating":2`.*

3. Change `"rating":2` to `"rating":0` in Burp Suite and forward the request.
4. The server accepts the `0`-star rating and solves the challenge.

![Zero Stars solved](Zero-Stars/Evidence/zero-stars-05-solved.png)
*`Zero Stars` challenge solved after forwarding `"rating":0`.*

**Takeaway:** UI controls (like sliders) only restrict the browser. The server has to validate allowed numeric ranges (`1` to `5`) itself.

---

## 4. DOM XSS

**Objective:** Trigger a DOM XSS alert using `<iframe src="javascript:alert(\`xss\`)">`.

1. Open the search bar on the storefront and enter `<iframe src="javascript:alert(\`xss\`)">`, then press Enter.
2. The search query is rendered unsafely into the page (`localhost:3000/#/search?q=...`), executing the `javascript:` URI inside the iframe and popping up an alert box with `xss`.

![DOM XSS alert triggered](DOM-XSS/Evidence/dom-xss-02-alert-triggered.png)
*JavaScript `alert('xss')` triggered from the search bar.*

3. Click **OK** on the alert to see the completion banner.

![DOM XSS solved](DOM-XSS/Evidence/dom-xss-03-solved.png)
*`DOM XSS` challenge solved.*

**Takeaway:** Never insert raw user input into the DOM as HTML. Sanitize untrusted input and avoid bypassing framework XSS protections.

---

## 5. Bonus Payload

**Objective:** Use the SoundCloud `<iframe>` bonus payload in the search bar.

1. Paste the SoundCloud iframe payload into the search bar and press Enter:
   ```html
   <iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true"></iframe>
   ```
2. Submitting it embeds the iframe in the search results and solves **Bonus Payload**.

![Bonus Payload solved](Bonus-Payload/Evidence/bonus-payload-02-solved.png)
*`Bonus Payload` solved via the search bar.*

**Takeaway:** Even without a `javascript:` alert, unsanitized HTML injection lets an attacker embed arbitrary third-party iframes.

---

## 6. Confidential Document

**Objective:** Access a confidential document stored on the server.

1. Open **About Us** from the side menu and find the `terms of use` link under *Corporate History & Policy*.

![About Us page](Confidential-Document/Evidence/confidential-document-03-about-us.png)
*`About Us` page with the `terms of use` link.*

2. Click the link with Burp Suite intercepting traffic. It requests `GET /ftp/legal.md`.

![Burp intercepting legal.md](Confidential-Document/Evidence/confidential-document-04-burp-legal-md.png)
*Intercepted `GET /ftp/legal.md` request.*

3. Change the path to `/ftp/` and send the request. The server returns `200 OK` with an HTML directory listing of `/ftp/`, which includes `acquisitions.md`.

![FTP directory listing](Confidential-Document/Evidence/confidential-document-05-burp-ftp-listing.png)
*`GET /ftp/` returning a directory listing.*

4. Request `GET /ftp/acquisitions.md`. The response returns `# Planned Acquisitions` (`> This document is confidential! Do not distribute!`).

![Reading acquisitions.md](Confidential-Document/Evidence/confidential-document-07-burp-acquisitions-md.png)
*Contents of `/ftp/acquisitions.md` returned in Burp Suite.*

5. Returning to the browser shows the **Confidential Document** completion banner.

![Confidential Document solved](Confidential-Document/Evidence/confidential-document-08-solved.png)
*`Confidential Document` challenge solved.*

**Takeaway:** Disable directory listings and keep internal/confidential files out of publicly served folders.

---

## 7. Missing Encoding

**Objective:** Load the photo of Bjoern's cat in "melee combat-mode" on the Photo Wall.

1. Open **Photo Wall** (`/#/photo-wall`). The first card (`🐱 #zatschi #whoneedsfourlegs`) shows a broken image.

![Broken image on Photo Wall](Missing-Encoding/Evidence/missing-encoding-04-broken-image.png)
*Photo Wall showing the broken cat image.*

2. Inspect the broken image in DevTools (`Elements`). The `src` attribute contains unencoded `#` characters (`assets/public/images/uploads/ᓚᘏᗢ-#zatschi-#whoneedsfourlegs-1572600969477.jpg`), which the browser treats as a URL fragment instead of part of the filename.

![DevTools inspecting broken img src](Missing-Encoding/Evidence/missing-encoding-03-devtools-elements.png)
*Unencoded `#` characters in the `<img>` `src` attribute.*

3. Encode `#` to `%23` (verified in CyberChef).

![CyberChef URL encoding](Missing-Encoding/Evidence/missing-encoding-05-cyberchef-encode.png)
*URL-encoding `#` as `%23` in CyberChef.*

4. Edit the `src` attribute in DevTools to replace both `#` characters with `%23` (`ᓚᘏᗢ-%23zatschi-%23whoneedsfourlegs-1572600969477.jpg`) and press Enter.

![Editing src in DevTools](Missing-Encoding/Evidence/missing-encoding-06-devtools-edit-src.png)
*Replacing `#` with `%23` in the `<img>` `src` attribute.*

5. The browser loads the cat photo and solves **Missing Encoding**.

![Missing Encoding solved](Missing-Encoding/Evidence/missing-encoding-07-solved.png)
*Loaded cat photo and `Missing Encoding` completion banner.*

**Takeaway:** Reserved characters like `#` in filenames must be URL-encoded (`%23`), or better yet, stripped/normalized when files are uploaded.

---

## 8. Outdated Allowlist

**Objective:** Trigger a redirect to one of the old, no-longer-promoted cryptocurrency addresses.

1. Open DevTools (`Sources` panel), inspect `main.js`, and search for `redirect`. It shows `./redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`.

![Searching redirect in main.js](Outdated-Allowlist/Evidence/outdated-allowlist-02-main-js-redirect.png)
*Hardcoded legacy redirect URL found in `main.js`.*

2. Enter the redirect URL into the browser address bar (`http://localhost:3000/redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`) and press Enter.

![Entering redirect URL in address bar](Outdated-Allowlist/Evidence/outdated-allowlist-04-url-bar.png)
*Testing the discovered redirect path in the browser.*

3. The redirect executes and solves **Outdated Allowlist**.

![Outdated Allowlist solved](Outdated-Allowlist/Evidence/outdated-allowlist-05-solved.png)
*`Outdated Allowlist` challenge solved.*

**Takeaway:** Old redirect URLs left in client-side bundles and server allowlists stay reachable even after being removed from the UI.

---

## 9. Privacy Policy

**Objective:** Read the store's privacy policy.

1. While logged in, open **Account -> Privacy & Security -> Privacy Policy**.

![Privacy & Security menu](Privacy-Policy/Evidence/privacy-policy-02-account-menu.png)
*Navigating to `Privacy Policy` under `Account -> Privacy & Security`.*

2. Opening the page solves **Privacy Policy**.

![Privacy Policy solved](Privacy-Policy/Evidence/privacy-policy-03-solved.png)
*`Privacy Policy` challenge solved.*

---

## 10. Exposed Metrics

**Objective:** Find the endpoint serving usage data for monitoring.

1. Open `http://localhost:3000/metrics` in a browser tab. It returns raw Prometheus metrics (HTTP request counts, startup durations, LLM token counters, and CPU stats) without authentication.

![Prometheus /metrics endpoint](Exposed-Metrics/Evidence/exposed-metrics-02-metrics-endpoint.png)
*Unauthenticated Prometheus telemetry exposed at `/metrics`.*

2. Switching back to the Juice Shop tab shows **Exposed Metrics** solved.

![Exposed Metrics solved](Exposed-Metrics/Evidence/exposed-metrics-03-solved.png)
*`Exposed Metrics` challenge solved.*

**Takeaway:** Keep `/metrics` and monitoring endpoints behind authentication or restricted to internal networks.

---

## 11. Web3 Sandbox

**Objective:** Find the accidentally deployed smart-contract code sandbox.

1. Navigate directly to `http://localhost:3000/#/web3-sandbox`. On first load, it asks to install a Web3 wallet like MetaMask.

![Web3 Sandbox MetaMask prompt](Web3-Sandbox/Evidence/web3-sandbox-02-metamask-prompt.png)
*Initial load of `/#/web3-sandbox` showing the MetaMask prompt.*

2. Once the sandbox loads, the Solidity `Web3 Code Sandbox` UI appears and **Web3 Sandbox** is solved.

![Web3 Sandbox solved](Web3-Sandbox/Evidence/web3-sandbox-03-solved.png)
*`Web3 Code Sandbox` loaded with the `Web3 Sandbox` completion banner.*

**Takeaway:** Strip development and sandbox routes from production builds or gate them with server-side access controls.

---

## 12. Mass Dispel

**Objective:** Close multiple "Challenge solved" notifications in one go.

1. When two or more green completion banners are stacked on screen (as seen in the `Web3 Sandbox` screenshot above), hold `Shift` and click the `X` close button on one of them.
2. Both banners close at once and **Mass Dispel** is solved.

![Mass Dispel solved](Mass-Dispel/Evidence/mass-dispel-02-solved.png)
*`Mass Dispel` solved after dismissing multiple notifications together.*
