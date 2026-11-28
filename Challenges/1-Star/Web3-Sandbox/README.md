# Web3 Sandbox

- **Difficulty:** 1-Star
- **Category:** Broken Access Control
- **Status:** Completed

## Objective

Find an accidentally deployed code sandbox for writing smart contracts on the fly.

## Relevant Security Concept

Broken Access Control / Exposed Development Feature: an unlinked, accidentally deployed Solidity smart-contract sandbox (`/#/web3-sandbox`) accessible without authorization.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **Web3 Sandbox** challenge on the Score Board under `Broken Access Control` (1-star).

![Web3 Sandbox Score Board card](Evidence/web3-sandbox-01-card.png)
*Figure 1: Score Board card for `Web3 Sandbox` (`Broken Access Control`, 1-star).*

2. *(Intermediate navigation step not captured in a separate screenshot)*: Navigate directly in the browser address bar to `http://localhost:3000/#/web3-sandbox`.
3. On initial visit, the page displayed a snackbar notice: `Please install a Web3 wallet like MetaMask to proceed.`

![Web3 Sandbox MetaMask prompt](Evidence/web3-sandbox-02-metamask-prompt.png)
*Figure 2: `localhost:3000/#/web3-sandbox` prompting to install a Web3 wallet like MetaMask.*

4. *(After refreshing/loading the sandbox view)*: The `Web3 Code Sandbox` UI rendered with a Solidity `Contract Editor` (`HelloWorld`), compiler version selector (`0.8.21`), and `Compile Contract` / `Connect your MetaMask` controls, along with the green completion banner for **Web3 Sandbox** (stacked beneath the **Exposed Metrics** banner).

![Web3 Sandbox challenge solved](Evidence/web3-sandbox-03-solved.png)
*Figure 3: `localhost:3000/#/web3-sandbox` showing the `Web3 Code Sandbox` interface and the green completion banner `You successfully solved a challenge: Web3 Sandbox`.*

## Result / Status

- **Completed** — Directly evidenced by the green completion banner in `Evidence/web3-sandbox-03-solved.png`.

## Key Learning

Accidentally deployed development or sandbox routes in production builds remain reachable if not removed at build time or gated behind server-side access controls.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Remove debug/sandbox features from production builds via feature flags or build-time stripping, and enforce strict access controls on any administrative or developer endpoints.
