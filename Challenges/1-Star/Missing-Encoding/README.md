# Missing Encoding

- **Difficulty:** 1-Star
- **Category:** Improper Input Validation
- **Status:** Completed

## Objective

Retrieve the photo of Bjoern's cat in "melee combat-mode".

## Relevant Security Concept

Improper URL encoding of special characters (`#`) in file paths: an unencoded `#` is interpreted by the browser as a URL fragment identifier rather than part of the filename, preventing the asset from loading until `#` is percent-encoded as `%23`.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser (with DevTools `Elements` panel), CyberChef.

## Evidence-Based Walkthrough

1. Located the **Missing Encoding** challenge on the Score Board under `Improper Input Validation` (1-star).

![Missing Encoding Score Board card](Evidence/missing-encoding-01-card.png)
*Figure 1: Score Board card for `Missing Encoding` (`Improper Input Validation`, 1-star).*

2. Opened the left-side navigation drawer and clicked **Company -> Photo Wall** (`localhost:3000/#/photo-wall`).

![Sidebar navigation to Photo Wall](Evidence/missing-encoding-02-sidebar-photo-wall.png)
*Figure 2: Navigating to `Company -> Photo Wall`.*

3. Inspected the broken image in Browser DevTools (`Elements` panel), revealing `<img class="image" src="assets/public/images/uploads/ᓚᘏᗢ-#zatschi-#whoneedsfourlegs-1572600969477.jpg" alt="🐱 #zatschi #whoneedsfourlegs">`.

![DevTools Elements inspecting broken img src](Evidence/missing-encoding-03-devtools-elements.png)
*Figure 3: DevTools `Elements` panel showing the unencoded `#` characters in the `<img>` `src` attribute.*

4. On the **Photo Wall** page (`localhost:3000/#/photo-wall`), the top-left card (`🐱 #zatschi #whoneedsfourlegs`) failed to render its image.

![Broken image on Photo Wall](Evidence/missing-encoding-04-broken-image.png)
*Figure 4: `Photo Wall` showing the broken image icon for `🐱 #zatschi #whoneedsfourlegs`.*

5. Used **CyberChef** (`URL Encode` with `Encode all special chars` checked) to encode `#` into `%23`.

![CyberChef URL encoding # to %23](Evidence/missing-encoding-05-cyberchef-encode.png)
*Figure 5: CyberChef converting `#` to `%23`.*

6. Edited the `src` attribute inline in Browser DevTools (`Elements` panel), replacing both `#` characters with `%23` (`assets/public/images/uploads/ᓚᘏᗢ-%23zatschi-%23whoneedsfourlegs-1572600969477.jpg`).

![DevTools inline edit replacing # with %23](Evidence/missing-encoding-06-devtools-edit-src.png)
*Figure 6: Editing the `<img>` `src` attribute in DevTools to use `%23`.*

7. *(Press Enter in DevTools to apply the edited `src` attribute)*: The browser fetched the properly encoded URL, loaded the photo of Bjoern's cat holding a green plush toy, and displayed the green completion banner for **Missing Encoding**.

![Missing Encoding challenge solved](Evidence/missing-encoding-07-solved.png)
*Figure 7: `Photo Wall` displaying the loaded cat photo and the green completion banner `You successfully solved a challenge: Missing Encoding`.*

## Result / Status

- **Completed** — Directly evidenced by the loaded photo and green completion banner in `Evidence/missing-encoding-07-solved.png`.

## Key Learning

Reserved URL characters such as `#` (fragment delimiter) inside filenames must be percent-encoded (`%23`) when referenced in URLs; otherwise, browsers truncate the request path before `#`.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Sanitize or normalize uploaded filenames to remove reserved URL characters, and always URL-encode dynamic path segments when constructing asset URLs.
