# Confidential Document

- **Difficulty:** 1-Star
- **Category:** Sensitive Data Exposure
- **Status:** Completed

## Objective

Access a confidential document.

## Relevant Security Concept

Sensitive Data Exposure / Directory Listing: exposing an unprotected `/ftp/` directory listing that reveals internal files (`acquisitions.md`) not intended for public distribution.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Web browser, Burp Suite Community Edition `v2026.9` (`Proxy -> Intercept` and `Request`/`Response` viewer).

## Evidence-Based Walkthrough

1. Located the **Confidential Document** challenge on the Score Board under `Sensitive Data Exposure` (1-star).

![Confidential Document Score Board card](Evidence/confidential-document-01-card.png)
*Figure 1: Score Board card for `Confidential Document` (`Sensitive Data Exposure`, 1-star).*

2. Opened the left-side navigation drawer and navigated to **Company -> About Us**.

![Sidebar navigation to About Us](Evidence/confidential-document-02-sidebar-menu.png)
*Figure 2: Opening the sidebar menu to access `Company -> About Us`.*

3. On the **About Us** page, identified the link `Check out our boring terms of use if you are interested in such lame stuff.` under `Corporate History & Policy`.

![About Us terms of use link](Evidence/confidential-document-03-about-us.png)
*Figure 3: `About Us` page displaying the `terms of use` link.*

4. Clicked the link with Burp Suite interception enabled, capturing `GET http://localhost:3000/ftp/legal.md`.

![Burp intercepting GET /ftp/legal.md](Evidence/confidential-document-04-burp-legal-md.png)
*Figure 4: Burp Suite `Proxy -> Intercept` capturing `GET /ftp/legal.md`.*

5. *(Intermediate modification step not captured in a separate screenshot)*: Modify the request path from `/ftp/legal.md` to `/ftp/` (or send to Repeater) to inspect the parent directory.
6. Requesting `GET /ftp/ HTTP/1.1` returned `HTTP/1.1 200 OK` with an HTML directory listing (`<title>listing directory /ftp/</title>`).

![Burp response showing /ftp/ directory listing](Evidence/confidential-document-05-burp-ftp-listing.png)
*Figure 5: Burp Suite Request/Response viewer showing `GET /ftp/` returning `200 OK` with the `/ftp/` directory listing.*

7. Inspecting the `/ftp/` directory listing HTML revealed an entry for `acquisitions.md` (`909` bytes).

![acquisitions.md entry in /ftp/ listing](Evidence/confidential-document-06-acquisitions-entry.png)
*Figure 6: HTML snippet from the `/ftp/` directory listing showing `href="acquisitions.md"`.*

8. *(Intermediate request step not captured in a separate screenshot)*: Request `GET /ftp/acquisitions.md HTTP/1.1` in Burp Suite (or open `http://localhost:3000/ftp/acquisitions.md` in the browser).
9. `GET /ftp/acquisitions.md HTTP/1.1` returned `HTTP/1.1 200 OK` with `# Planned Acquisitions` (`> This document is confidential! Do not distribute!`).

![Burp response for GET /ftp/acquisitions.md](Evidence/confidential-document-07-burp-acquisitions-md.png)
*Figure 7: Burp Suite Request/Response viewer showing `GET /ftp/acquisitions.md` returning the confidential `# Planned Acquisitions` Markdown file.*

10. Returning to the browser showed the green completion banner for **Confidential Document** on the `About Us` page.

![Confidential Document challenge solved](Evidence/confidential-document-08-solved.png)
*Figure 8: Browser displaying the green completion banner `You successfully solved a challenge: Confidential Document (Access a confidential document.)`.*

## Result / Status

- **Completed** — Directly evidenced by retrieving `/ftp/acquisitions.md` (`Evidence/confidential-document-07-burp-acquisitions-md.png`) and the green completion banner (`Evidence/confidential-document-08-solved.png`).

## Key Learning

Publicly linked files (like `/ftp/legal.md`) can reveal directory paths where directory indexing is enabled, exposing confidential documents stored in the same directory.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Disable directory listing on web servers, store confidential documents outside publicly served directories, and enforce authentication/authorization on sensitive file downloads.
