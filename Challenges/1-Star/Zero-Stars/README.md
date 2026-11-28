# Zero Stars

- **Difficulty:** 1-Star
- **Category:** Improper Input Validation
- **Status:** Completed

## Objective

Give a devastating zero-star feedback to the store.

## Relevant Security Concept

Client-side validation bypass: UI controls (such as a rating slider that only allows 1–5 stars) do not prevent a user from intercepting and modifying the underlying HTTP request to send `0`.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Web browser, Burp Suite Community Edition `v2026.9` (`Proxy -> Intercept`).

## Evidence-Based Walkthrough

1. Located the **Zero Stars** challenge on the Score Board under `Improper Input Validation` (1-star).

![Zero Stars Score Board card](Evidence/zero-stars-01-card.png)
*Figure 1: Score Board card for `Zero Stars` (`Improper Input Validation`, 1-star).*

2. Opened the left-side navigation drawer and selected **Customer Feedback** (`localhost:3000/#/contact`).

![Customer Feedback navigation](Evidence/zero-stars-02-menu-navigation.png)
*Figure 2: Navigating to `Contact -> Customer Feedback` in the Juice Shop sidebar.*

3. Filled out the **Customer Feedback** form with comment `zero stars`, set the **Rating** slider to 2 stars, solved the CAPTCHA (`5*10-7` = `43`), and prepared to submit with Burp Suite interception enabled.

![Customer Feedback form filled](Evidence/zero-stars-03-feedback-form.png)
*Figure 3: Customer Feedback form filled out with comment `zero stars`, rating `2`, and CAPTCHA answer `43`.*

4. Intercepted the `POST http://localhost:3000/api/Feedbacks/` request in Burp Suite (`Proxy -> Intercept`). The JSON body shows `{"captchaId":0,"captcha":"43","comment":"zero stars (anonymous)","rating":2}`.

![Burp Suite intercepting POST /api/Feedbacks/](Evidence/zero-stars-04-burp-intercept.png)
*Figure 4: Burp Suite `Proxy -> Intercept` capturing `POST /api/Feedbacks/` with `"rating":2`.*

5. *(Intermediate modification step not captured in a separate screenshot)*: In Burp Suite's intercepted request body, change `"rating":2` to `"rating":0`, then click **Forward** to send the modified request to the server (and turn Intercept off or forward remaining requests).
6. The server accepted the `0`-star rating, triggering the green completion banner for **Zero Stars** on `localhost:3000/#/contact`.

![Zero Stars challenge solved](Evidence/zero-stars-05-solved.png)
*Figure 5: `localhost:3000/#/contact` showing the green completion banner `You successfully solved a challenge: Zero Stars (Give a devastating zero-star feedback to the store.)`.*

## Result / Status

- **Completed** — Directly evidenced by the green completion banner in `Evidence/zero-stars-05-solved.png`.

## Key Learning

Client-side UI restrictions (like slider min/max bounds) can be trivially bypassed using an intercepting proxy such as Burp Suite if the server does not enforce the same validation rules.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Always enforce input validation (including numeric range checks such as `1 <= rating <= 5`) on the server side, treating client-side validation strictly as a UX convenience.
