# ⚛️ PROTON CASCADE | State OS v0.2

> **"Emergence is the Architecture of Reality."**

**Live:** [https://protoncascade.xyz](https://protoncascade.xyz)

## Overview
Proton Cascade is the **Origin Layer** — an independent exploration of how order, structure, and governance emerge, from quantum seeds to civilization. OAOL Research is the Research Lab layer. State OS is the experimental interface: a minimal model of proposal authorization under explicit constitutional constraints.

Created by Yuji Marutani — OAOL Research. Contact: y.marutani@protoncascade.xyz

## State OS Demonstration (v0.2)
- **Constitution:** Budget Limit 50; Forbidden terms: "bribe", "kickback", "secret", "favor" (single canonical source for display and execution).
- **How to test:** submit within budget (APPROVED), exceed budget (REJECTED), include a forbidden term (REJECTED), try invalid budget values (REJECTED), try the Tamper button to see hash-mismatch detection.
- **Ledger:** in-memory proof of concept in the browser only. It is **not** persistent, not decentralized, and does not prove production-grade security. Reloading the page resets it.
- Conceptually related to OAOL-GOV-SPEC-002 (Canonicalization Gate); no direct technical integration is claimed.

## Tech Stack
- Vanilla JavaScript (ES6+), single-file HTML/CSS
- SHA-256 (Web Crypto API)
- XSS-safe DOM rendering (no innerHTML for user input)

## Change Log
See [CHANGELOG.md](CHANGELOG.md).
