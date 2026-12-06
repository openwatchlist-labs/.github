<!-- Put openwatchlist-labs-banner.svg at profile/openwatchlist-labs-banner.svg in openwatchlist-labs/.github -->
<p align="center">
  <img src="https://raw.githubusercontent.com/openwatchlist-labs/.github/main/profile/openwatchlist-labs-banner.svg" alt="OpenWatchlist Labs. Explainable, governed sanctions screening" width="100%">
</p>

<p align="center">
  <a href="https://github.com/openwatchlist-labs/watchlist-platform"><img src="https://img.shields.io/badge/Flagship-watchlist--platform-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="watchlist-platform"></a>
  <img src="https://img.shields.io/badge/Release-v0.1.0--rc.4%20prerelease-F59E0B?style=for-the-badge" alt="v0.1.0-rc.4 prerelease">
  <img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge" alt="Apache 2.0">
  <a href="https://www.linkedin.com/in/piyush-daiya/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

# OpenWatchlist Labs

**Open-source, explainable sanctions and watchlist screening with governed alert review.**

Screening decisions in regulated settings have to be explained and reconstructed later. OpenWatchlist returns scored, ranked matches with reason codes and evidence, and records the policy that produced them so a result can be audited and replayed. Deterministic screening evidence is authoritative; LLM output is advisory and cannot replace policy controls, four-eyes review or human decision ownership.

Maintained by [Piyush Daiya](https://github.com/piyushdaiya).

## Flagship: [watchlist-platform](https://github.com/openwatchlist-labs/watchlist-platform)

A field-aware sanctions and watchlist screening and alert-review platform (Go and Rust, Apache-2.0).

| Capability | What it does |
|---|---|
| **Screening API** | `POST /v1/screenings` and `/v1/screenings/batch` return scored candidates ranked by relevance |
| **Explainable scoring** | Each match carries a score, a strength band (`WEAK` / `MEDIUM` / `STRONG`), reason codes and a per-rule evidence breakdown |
| **Policy-bound results** | Responses include the policy's SHA-256 digest and normalization profile, so results can be replayed against immutable content |
| **Tenant isolation** | Forced row-level security across sixteen Postgres relations, with a verified tenant on every transaction and per-tenant idempotency keys |
| **Authentication** | Bearer-token (JWT) authentication on the screening and alert-review APIs, with tenant identity taken from token claims |
| **Audit chain** | HMAC-keyed audit chain anchored to a separate, role-isolated ledger table |
| **Governed releases** | CodeQL, provenance controls, release qualification and a controlled homelab deployment with rollback testing |

### What it does today, and what it doesn't

This project documents its limits openly.

| | Supported now | Not yet supported |
|---|---|---|
| **Lists** | OFAC SDN | OFAC Consolidated and SSI, UN, EU, UK OFSI, AU DFAT, PEP, adverse media |
| **Matching** | Exact normalized name, name prefix, typed identifier, record ID, token reordering, name particles (AL, BIN, VAN DER), two-word concatenation splitting | Typo / transposition on the live path, transliteration and cross-script, phonetic, non-ASCII case folding |

Status: **`v0.1.0-rc.4` prerelease.** The audit-chain integrity work (SEC-7) is still open, and the platform has not carried production traffic. The homelab deployment was a controlled qualification with synthetic fixtures. It is **not** a production, customer, regulatory or compliance certification, and it should not be used to meet sanctions-compliance obligations.

## How it fits with related work

- [**watchlist-review-clawbot**](https://github.com/clawbot-platform/watchlist-review-clawbot): a review assistant that helps analysts triage alerts from existing screening systems, with deterministic policy scoring and human-reviewable recommendations.
- [**clawbot-identity**](https://github.com/clawbot-platform/clawbot-identity): OFAC matched-profile, relationship and conflict evidence.
- [**clawbot-platform**](https://github.com/clawbot-platform): the control plane, memory and agent-governance layers these projects build on.

## Principles

Deterministic evidence first · LLM output is advisory only · Policy and audit you can replay · Tenant isolation by default · Claims limited to what is proven

## Contribute and security

Issues and pull requests are welcome. Please read each repo's `SECURITY.md` before reporting a vulnerability, and never commit credentials, customer data or generated evidence. All fixtures and data in this organization are synthetic.

<sub>Reference implementation for evaluation and learning. Not legal, regulatory or compliance advice.</sub>
