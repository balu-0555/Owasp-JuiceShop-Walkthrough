# Exposed Metrics

- **Difficulty:** 1-Star
- **Category:** Observability Failures
- **Status:** Completed

## Objective

Find the endpoint that serves usage data to be scraped by a popular monitoring system.

## Relevant Security Concept

Observability Failures / Information Disclosure: exposing an unauthenticated Prometheus `/metrics` endpoint that reveals internal application telemetry, HTTP request counts, startup task names/durations, LLM token counters, and process CPU metrics.

## Environment & Scope

- **Target:** Authorized local OWASP Juice Shop `v20.3.0` training environment (`http://localhost:3000`).
- **Tools Used:** Chromium/Chrome web browser.

## Evidence-Based Walkthrough

1. Located the **Exposed Metrics** challenge on the Score Board under `Observability Failures` (1-star).

![Exposed Metrics Score Board card](Evidence/exposed-metrics-01-card.png)
*Figure 1: Score Board card for `Exposed Metrics` (`Observability Failures`, 1-star).*

2. *(Intermediate navigation step not captured in a separate screenshot)*: Open a browser tab and navigate directly to `http://localhost:3000/metrics` (the standard Prometheus scraping path).
3. Visiting `localhost:3000/metrics` returned raw Prometheus-format operational telemetry (`juiceshop_llm_*`, `file_uploads_count`, `http_requests_count`, `juiceshop_startup_duration_seconds`, `process_cpu_*`).

![Exposed Prometheus /metrics endpoint](Evidence/exposed-metrics-02-metrics-endpoint.png)
*Figure 2: `localhost:3000/metrics` returning unauthenticated Prometheus metrics.*

4. Returning to the OWASP Juice Shop tab displayed the green completion banner for **Exposed Metrics**.

![Exposed Metrics challenge solved](Evidence/exposed-metrics-03-solved.png)
*Figure 3: Storefront showing the green completion banner `You successfully solved a challenge: Exposed Metrics`.*

## Result / Status

- **Completed** — Directly evidenced by the `/metrics` output (`Evidence/exposed-metrics-02-metrics-endpoint.png`) and green completion banner (`Evidence/exposed-metrics-03-solved.png`).

## Key Learning

Default monitoring endpoints such as `/metrics` (Prometheus) can leak internal architecture, startup routines, and traffic statistics if left publicly accessible without authentication or network isolation.

## Potential Defensive Lesson / Mitigation *(General Best Practice)*

- Restrict `/metrics` endpoints to internal monitoring networks/IPs or require authentication, and never expose operational telemetry on public-facing ports.
