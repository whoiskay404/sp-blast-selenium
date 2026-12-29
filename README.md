## SP PAGE BUILDER EXPLOIT BY KAY :)

SP Page Builder 3.7.7 LFI + SQLi PoC with Selenium cookie harvesting


• Critical: Unauthenticated SQL Injection (CVE-2026-65766)

• Local File Inclusion

• 403 Bypass 

• Obfuscated Bypass Payloads 

• Bolean Based SQL Detection 

<div align="center">

# SP Page Builder Security Research
### Selenium-Assisted LFI & SQL Injection Assessment PoC

**An offensive-security research project for examining selected vulnerability indicators in Joomla SP Page Builder 3.7.7 environments.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Selenium](https://img.shields.io/badge/Selenium-4.x-43B02A?style=for-the-badge&logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![Requests](https://img.shields.io/badge/HTTP-Requests-2CA5E0?style=for-the-badge)](https://requests.readthedocs.io/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Termux-lightgrey?style=for-the-badge)](https://termux.dev/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

</div>

---

## Overview

**SP Page Builder Security Research** is a Python-based proof of concept (PoC) that combines Selenium browser automation with HTTP request handling to examine selected security weaknesses associated with Joomla SP Page Builder 3.7.7.

The project brings together browser-based session acquisition and subsequent HTTP-based testing. Its current implementation contains test payloads and response checks for:

- Local File Inclusion (LFI) / path-traversal indicators.
- SQL injection indicators, including time-based response behaviour.
- Alternative HTTP header handling when a request receives a `403 Forbidden` response.
- Browser cookie acquisition and reuse in a Requests session.

The project is intended as a **security research and controlled-assessment codebase**. It is not a general-purpose vulnerability scanner, a production-ready assessment framework, or proof that a particular deployment is vulnerable.

> **Important:** The repository currently contains a hardcoded external target URL. Do not execute the script against that host or any other system unless you own it or have explicit, written authorization covering the exact testing activity. Use an isolated lab or an authorized assessment environment.

## Research objectives

The PoC explores a small set of assessment concepts:

| Area | What the implementation examines |
|---|---|
| LFI / path traversal | Whether crafted path values produce response content matching selected file-content indicators. |
| SQL injection | Whether selected input values produce unusual response delays or database-related response strings. |
| Session handling | Whether cookies obtained through a Selenium-controlled browser can be reused by an HTTP client. |
| HTTP response handling | Whether alternative request headers change the response to a request that returned `403`. |
| Android / Termux support | Whether Chromium and ChromeDriver can be located in common Termux installation paths. |

These are **heuristic checks**, not conclusive vulnerability verification. A positive-looking response requires manual validation in an authorized environment.

## How the project works

The main class is `SPPageBuilderExploiter`, implemented in `sp_blast_selenium.py`.

### 1. Browser and driver initialization

The script:

- Searches common executable locations for Chromium.
- Searches common executable locations for ChromeDriver.
- Configures Selenium to launch Chromium in headless mode.
- Initializes a Selenium Chrome WebDriver session.

The binary-discovery logic includes common Termux paths, making Android-based research environments part of the project's intended compatibility scope.

### 2. Browser session and cookie acquisition

The browser opens the configured target URL and waits for the document to reach the `complete` ready state. It then collects the browser cookies.

Those cookies are copied into a `requests.Session` before subsequent HTTP requests are made.

This is a browser-to-HTTP session handoff. It should not be interpreted as a guaranteed Cloudflare bypass or as proof that an anti-bot challenge has been defeated.

### 3. LFI response checks

The LFI routine iterates through the path values defined in `LFI_PAYLOADS`.

It evaluates returned HTTP content for indicators such as:

- PHP configuration-file markers.
- Joomla configuration-related strings.
- Database-password-related text.

A matching response is written to `lfi_result.txt`.

**Operational consideration:** that output may contain sensitive configuration material. Treat it as confidential assessment data, restrict access to it, and do not commit it to source control.

### 4. SQL injection response checks

The SQL injection routine iterates through the values defined in `SQLI_PAYLOADS`.

The current detection logic looks for:

- Response delays exceeding a configured threshold.
- Request timeouts.
- Selected database-related strings in the response body.

The time-based checks are intended to identify behaviour that may be consistent with a SQL injection condition.

A delay or timeout alone does not establish SQL injection. Network congestion, server load, application behaviour, and other factors can produce similar results.

### 5. HTTP 403 response handling

When an LFI request receives a `403` response, the implementation retries using a set of alternative HTTP headers defined in `BYPASS_HEADERS`.

This is included as a research component for examining inconsistent request filtering. A changed response code does not, by itself, demonstrate unauthorized access or a successful security-control bypass.

### 6. Cleanup

The `run()` method coordinates the assessment routines and closes the Selenium browser in a `finally` block.

---

## Repository structure

```text
sp-blast-selenium-main/
│
├── sp_blast_selenium.py   # Main Python PoC implementation
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
├── LICENSE                # MIT License
└── .gitignore             # Ignored files and directories
