# 1-Star Challenges (12 / 13 Hacking Challenges Completed)

My walkthroughs for the 12 1-star challenges I solved in my local OWASP Juice Shop (`v20.3.0`) lab.

---

## 1. Score Board

The Score Board isn't linked anywhere in the normal menu, so you have to find it yourself. I typed `http://localhost:3000/#/score-board` straight into the browser address bar, and the Score Board opened up and marked the challenge solved (`1/27` under 1-star).

![Score Board solved](Score-Board/Evidence/score-board-01-solved.png)

Just hiding a page from the UI doesn't actually protect it — anyone who guesses or finds the route can still open it.

---

## 2. Error Handling

![Error Handling card](Error-Handling/Evidence/error-handling-01-card.png)

To trigger an unhandled error, I went to the **Login** page (`/#/login`), typed a single quote in the email field (`admin'`) with a dummy password (`123123`), and hit **Log in**. The backend threw an ugly `[object Object]` error right on the form, which solved the challenge.

![Error Handling solved](Error-Handling/Evidence/error-handling-02-solved.png)

---

## 3. Zero Stars

![Zero Stars card](Zero-Stars/Evidence/zero-stars-01-card.png)

The feedback slider in the browser only lets you pick between 1 and 5 stars, so you can't send 0 stars from the UI alone.

1. I opened **Customer Feedback** from the side menu (`/#/contact`).

![Customer Feedback menu](Zero-Stars/Evidence/zero-stars-02-menu-navigation.png)

2. Filled in a comment (`zero stars`), picked 2 stars on the slider, solved the CAPTCHA (`43`), and turned **Intercept on** in Burp Suite before clicking **Submit**.

![Feedback form filled](Zero-Stars/Evidence/zero-stars-03-feedback-form.png)

3. Burp caught `POST /api/Feedbacks/` with `"rating":2` in the JSON body.

![Burp intercepting feedback POST](Zero-Stars/Evidence/zero-stars-04-burp-intercept.png)

4. I changed `"rating":2` to `"rating":0` in Burp and forwarded the request. The server accepted it without checking, solving **Zero Stars**.

![Zero Stars solved](Zero-Stars/Evidence/zero-stars-05-solved.png)

---

## 4. DOM XSS

![DOM XSS card](DOM-XSS/Evidence/dom-xss-01-card.png)

In the storefront search bar, I typed `<iframe src="javascript:alert(\`xss\`)">` and pressed Enter. Because the search page renders the query straight into the DOM without sanitizing it, the `javascript:` URI executed and popped up an alert saying `xss`.

![DOM XSS alert triggered](DOM-XSS/Evidence/dom-xss-02-alert-triggered.png)

Clicking **OK** on the alert showed the completion banner.

![DOM XSS solved](DOM-XSS/Evidence/dom-xss-03-solved.png)

---

## 5. Bonus Payload

![Bonus Payload card](Bonus-Payload/Evidence/bonus-payload-01-card.png)

This one uses the same search-bar DOM XSS, just with the SoundCloud iframe payload instead:

```html
<iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true"></iframe>
```

Pasting that into the search bar and hitting Enter embedded the player and solved **Bonus Payload**.

![Bonus Payload solved](Bonus-Payload/Evidence/bonus-payload-02-solved.png)

---

## 6. Confidential Document

![Confidential Document card](Confidential-Document/Evidence/confidential-document-01-card.png)

1. I opened the side menu and went to **Company -> About Us**.

![Sidebar menu About Us](Confidential-Document/Evidence/confidential-document-02-sidebar-menu.png)

2. On the **About Us** page, there is a `terms of use` link under *Corporate History & Policy*.

![About Us terms of use link](Confidential-Document/Evidence/confidential-document-03-about-us.png)

3. Clicking it with Burp intercepting showed it was fetching `GET /ftp/legal.md`.

![Burp intercepting legal.md](Confidential-Document/Evidence/confidential-document-04-burp-legal-md.png)

4. I changed `/ftp/legal.md` to `/ftp/` to see what else was in that folder, and the server returned a full directory listing.

![FTP directory listing](Confidential-Document/Evidence/confidential-document-05-burp-ftp-listing.png)

5. Inside the listing was a file called `acquisitions.md`.

![acquisitions.md in directory listing](Confidential-Document/Evidence/confidential-document-06-acquisitions-entry.png)

6. I requested `GET /ftp/acquisitions.md`, which returned `# Planned Acquisitions` (`> This document is confidential! Do not distribute!`).

![Reading acquisitions.md](Confidential-Document/Evidence/confidential-document-07-burp-acquisitions-md.png)

7. Going back to the browser showed **Confidential Document** solved.

![Confidential Document solved](Confidential-Document/Evidence/confidential-document-08-solved.png)

---

## 7. Missing Encoding

![Missing Encoding card](Missing-Encoding/Evidence/missing-encoding-01-card.png)

1. From the side menu, I opened **Company -> Photo Wall** (`/#/photo-wall`).

![Sidebar Photo Wall](Missing-Encoding/Evidence/missing-encoding-02-sidebar-photo-wall.png)

2. The first photo card (`🐱 #zatschi #whoneedsfourlegs`) was broken and wouldn't load.

![Broken image on Photo Wall](Missing-Encoding/Evidence/missing-encoding-04-broken-image.png)

3. Inspecting it in DevTools (`Elements`) showed why: the image `src` had unencoded `#` characters (`assets/public/images/uploads/ᓚᘏᗢ-#zatschi-#whoneedsfourlegs-1572600969477.jpg`), so the browser treated `#` as a URL fragment instead of part of the filename.

![DevTools inspecting broken img src](Missing-Encoding/Evidence/missing-encoding-03-devtools-elements.png)

4. I used CyberChef to URL-encode `#` into `%23`.

![CyberChef URL encoding](Missing-Encoding/Evidence/missing-encoding-05-cyberchef-encode.png)

5. Then I edited the `src` attribute in DevTools to replace both `#` characters with `%23` and hit Enter.

![Editing src in DevTools](Missing-Encoding/Evidence/missing-encoding-06-devtools-edit-src.png)

6. The cat photo loaded right away and solved **Missing Encoding**.

![Missing Encoding solved](Missing-Encoding/Evidence/missing-encoding-07-solved.png)

---

## 8. Outdated Allowlist

![Outdated Allowlist card](Outdated-Allowlist/Evidence/outdated-allowlist-03-card.png)

1. I opened DevTools (`Sources`), checked `main.js`, and searched for `redirect`. That showed a hardcoded legacy redirect: `./redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`.

![Searching redirect in main.js](Outdated-Allowlist/Evidence/outdated-allowlist-02-main-js-redirect.png)

2. I pasted that redirect path into the browser address bar (`http://localhost:3000/redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`) and hit Enter.

![Entering redirect URL in address bar](Outdated-Allowlist/Evidence/outdated-allowlist-04-url-bar.png)

3. The redirect still worked and solved **Outdated Allowlist**.

![Outdated Allowlist solved](Outdated-Allowlist/Evidence/outdated-allowlist-05-solved.png)

---

## 9. Privacy Policy

![Privacy Policy card](Privacy-Policy/Evidence/privacy-policy-01-card.png)

While logged in, I opened **Account -> Privacy & Security -> Privacy Policy**. Opening the page solved **Privacy Policy**.

![Privacy & Security menu](Privacy-Policy/Evidence/privacy-policy-02-account-menu.png)
![Privacy Policy solved](Privacy-Policy/Evidence/privacy-policy-03-solved.png)

---

## 10. Exposed Metrics

![Exposed Metrics card](Exposed-Metrics/Evidence/exposed-metrics-01-card.png)

I opened `http://localhost:3000/metrics` in a browser tab. It returned raw Prometheus metrics (request counts, startup durations, LLM token counters, CPU stats) with no authentication, which solved **Exposed Metrics**.

![Prometheus /metrics endpoint](Exposed-Metrics/Evidence/exposed-metrics-02-metrics-endpoint.png)
![Exposed Metrics solved](Exposed-Metrics/Evidence/exposed-metrics-03-solved.png)

---

## 11. Web3 Sandbox

![Web3 Sandbox card](Web3-Sandbox/Evidence/web3-sandbox-01-card.png)

I went directly to `http://localhost:3000/#/web3-sandbox`. On the first load it asked for a Web3 wallet like MetaMask, and once the Solidity **Web3 Code Sandbox** loaded, **Web3 Sandbox** was marked solved.

![Web3 Sandbox MetaMask prompt](Web3-Sandbox/Evidence/web3-sandbox-02-metamask-prompt.png)
![Web3 Sandbox solved](Web3-Sandbox/Evidence/web3-sandbox-03-solved.png)

---

## 12. Mass Dispel

![Mass Dispel card](Mass-Dispel/Evidence/mass-dispel-01-card.png)

When two challenge-solved banners were stacked on screen (from `Exposed Metrics` and `Web3 Sandbox` above), I held `Shift` and clicked the `X` close button on one of them. Both closed together and solved **Mass Dispel**.

![Mass Dispel solved](Mass-Dispel/Evidence/mass-dispel-02-solved.png)
